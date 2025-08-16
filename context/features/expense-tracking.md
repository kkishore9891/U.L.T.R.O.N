# ULTRON Expense Tracking Feature

## Overview

The expense tracking feature provides comprehensive financial management through automated receipt processing, intelligent categorization, and detailed analytics. The system uses OCR technology to extract data from receipts and provides insights into spending patterns.

## Receipt Processing Pipeline

### Receipt Upload and OCR

```python
# expense_tracking/receipt_processor.py
from PIL import Image
import pytesseract
from typing import Dict, List, Tuple

class ReceiptProcessor:
    def __init__(self):
        self.ocr_config = {
            'lang': 'swe+eng',  # Swedish and English
            'config': '--psm 6 --oem 3',  # Page segmentation mode for receipts
            'timeout': 30
        }
    
    async def process_receipt(self, file_path: str, user_id: str) -> Dict[str, Any]:
        """Complete receipt processing pipeline"""
        
        # 1. Validate and prepare image
        image = await self.prepare_image(file_path)
        
        # 2. Perform OCR
        ocr_result = await self.perform_ocr(image)
        
        # 3. Parse receipt structure
        parsed_data = await self.parse_receipt_data(ocr_result)
        
        # 4. Extract line items
        line_items = await self.extract_line_items(ocr_result, parsed_data)
        
        # 5. Validate totals
        validated_data = await self.validate_receipt_totals(parsed_data, line_items)
        
        # 6. Store in database
        expense_id = await self.store_expense(user_id, validated_data, file_path)
        
        # 7. Update inventory if grocery receipt
        if validated_data['category'] == 'groceries':
            await self.update_inventory_from_receipt(user_id, line_items)
        
        return {
            'expense_id': expense_id,
            'parsed_data': validated_data,
            'line_items': line_items,
            'confidence': self.calculate_confidence(validated_data)
        }
    
    async def prepare_image(self, file_path: str) -> Image:
        """Prepare image for OCR processing"""
        image = Image.open(file_path)
        
        # Convert to grayscale
        image = image.convert('L')
        
        # Enhance contrast
        from PIL import ImageEnhance
        enhancer = ImageEnhance.Contrast(image)
        image = enhancer.enhance(2.0)
        
        # Resize if too small
        if image.width < 1000:
            scale = 1000 / image.width
            new_size = (int(image.width * scale), int(image.height * scale))
            image = image.resize(new_size, Image.Resampling.LANCZOS)
        
        # Deskew image
        image = await self.deskew_image(image)
        
        return image
    
    async def perform_ocr(self, image: Image) -> Dict[str, Any]:
        """Perform OCR using MCP tool"""
        # Save temporary file
        temp_path = f"/tmp/receipt_{uuid.uuid4()}.png"
        image.save(temp_path)
        
        # Use OCR MCP
        result = await mcp_execute("ocr-mcp", "extract_text", {
            "file_path": temp_path,
            "output_format": "json",
            "language": "swe+eng"
        })
        
        # Clean up
        os.remove(temp_path)
        
        return result
    
    async def parse_receipt_data(self, ocr_result: Dict) -> Dict[str, Any]:
        """Extract structured data from OCR result"""
        text_data = ocr_result['data']
        
        # Initialize parser for Swedish receipts
        parser = SwedishReceiptParser()
        
        # Extract key fields
        parsed = {
            'vendor': await parser.extract_vendor(text_data),
            'date': await parser.extract_date(text_data),
            'time': await parser.extract_time(text_data),
            'total': await parser.extract_total(text_data),
            'vat': await parser.extract_vat(text_data),
            'payment_method': await parser.extract_payment_method(text_data),
            'receipt_number': await parser.extract_receipt_number(text_data),
            'org_number': await parser.extract_org_number(text_data)
        }
        
        # Determine category based on vendor
        parsed['category'] = await self.categorize_vendor(parsed['vendor'])
        
        return parsed
```

### Swedish Receipt Parser

```python
# expense_tracking/swedish_parser.py
import re
from datetime import datetime
from typing import Dict, List, Optional

class SwedishReceiptParser:
    def __init__(self):
        self.vendor_patterns = {
            'Lidl': ['LIDL', 'Lidl Sverige'],
            'ICA': ['ICA', 'ICA MAXI', 'ICA Kvantum'],
            'Coop': ['COOP', 'Coop Forum', 'Coop Konsum'],
            'Systembolaget': ['SYSTEMBOLAGET', 'Systembolaget'],
            'Apoteket': ['APOTEKET', 'Apoteket AB']
        }
        
        self.date_patterns = [
            r'\d{4}-\d{2}-\d{2}',  # YYYY-MM-DD
            r'\d{2}/\d{2}/\d{4}',  # DD/MM/YYYY
            r'\d{2}-\d{2}-\d{4}'   # DD-MM-YYYY
        ]
        
        self.total_patterns = [
            r'TOTALT?:?\s*([0-9]+[,.]?[0-9]*)',
            r'SUMMA:?\s*([0-9]+[,.]?[0-9]*)',
            r'ATT BETALA:?\s*([0-9]+[,.]?[0-9]*)',
            r'TOTAL:?\s*([0-9]+[,.]?[0-9]*)\s*SEK'
        ]
    
    async def extract_vendor(self, text_data: Dict) -> str:
        """Extract vendor name from receipt"""
        # Check first few lines for vendor name
        lines = self.get_text_lines(text_data, limit=5)
        
        for line in lines:
            upper_line = line.upper()
            for vendor, patterns in self.vendor_patterns.items():
                if any(pattern in upper_line for pattern in patterns):
                    return vendor
        
        # Fallback: use first non-empty line
        return lines[0] if lines else "Unknown Vendor"
    
    async def extract_date(self, text_data: Dict) -> Optional[str]:
        """Extract date from receipt"""
        text = self.get_full_text(text_data)
        
        for pattern in self.date_patterns:
            match = re.search(pattern, text)
            if match:
                date_str = match.group(0)
                # Normalize to YYYY-MM-DD
                return self.normalize_date(date_str)
        
        return None
    
    async def extract_total(self, text_data: Dict) -> Optional[float]:
        """Extract total amount from receipt"""
        text = self.get_full_text(text_data)
        
        for pattern in self.total_patterns:
            match = re.search(pattern, text, re.IGNORECASE)
            if match:
                amount_str = match.group(1)
                # Convert Swedish decimal format
                amount_str = amount_str.replace(',', '.')
                try:
                    return float(amount_str)
                except ValueError:
                    continue
        
        return None
    
    async def extract_line_items(self, text_data: Dict) -> List[Dict]:
        """Extract individual line items from receipt"""
        lines = self.get_text_lines(text_data)
        items = []
        
        # Patterns for line items
        item_patterns = [
            # Standard format: ITEM NAME    QUANTITY x PRICE    TOTAL
            r'^(.+?)\s+(\d+[,.]?\d*)\s*[xX*]\s*(\d+[,.]?\d*)\s+(\d+[,.]?\d*)$',
            # Alternative: ITEM NAME    PRICE
            r'^(.+?)\s+(\d+[,.]?\d*)$'
        ]
        
        for line in lines:
            for pattern in item_patterns:
                match = re.match(pattern, line.strip())
                if match:
                    if len(match.groups()) == 4:
                        # Full format with quantity
                        items.append({
                            'name': match.group(1).strip(),
                            'quantity': float(match.group(2).replace(',', '.')),
                            'unit_price': float(match.group(3).replace(',', '.')),
                            'total': float(match.group(4).replace(',', '.'))
                        })
                    elif len(match.groups()) == 2:
                        # Simple format
                        items.append({
                            'name': match.group(1).strip(),
                            'quantity': 1,
                            'unit_price': float(match.group(2).replace(',', '.')),
                            'total': float(match.group(2).replace(',', '.'))
                        })
                    break
        
        return items
    
    def get_text_lines(self, text_data: Dict, limit: Optional[int] = None) -> List[str]:
        """Extract text lines from OCR data"""
        lines = []
        current_line = []
        last_line_num = 0
        
        for i, line_num in enumerate(text_data.get('line_num', [])):
            if line_num != last_line_num and current_line:
                lines.append(' '.join(current_line))
                current_line = []
                if limit and len(lines) >= limit:
                    break
            
            text = text_data.get('text', [])[i]
            if text and text.strip():
                current_line.append(text)
            
            last_line_num = line_num
        
        if current_line:
            lines.append(' '.join(current_line))
        
        return lines
```

### Expense Categorization

```python
# expense_tracking/categorizer.py
class ExpenseCategorizer:
    def __init__(self):
        self.vendor_categories = {
            'groceries': ['Lidl', 'ICA', 'Coop', 'Willys', 'Hemköp'],
            'pharmacy': ['Apoteket', 'Apotek'],
            'alcohol': ['Systembolaget'],
            'restaurants': ['MAX', 'McDonald', 'Restaurang', 'Café', 'Konditori'],
            'transport': ['SL', 'SJ', 'Västtrafik', 'Bensin', 'Circle K', 'OKQ8'],
            'utilities': ['Ellevio', 'Fortum', 'Telia', 'Tele2', 'Bredbandsbolaget'],
            'shopping': ['H&M', 'IKEA', 'Clas Ohlson', 'Stadium', 'Elgiganten'],
            'entertainment': ['SF Bio', 'Filmstaden', 'Spotify', 'Netflix'],
            'healthcare': ['Vårdcentral', 'Folktandvården', 'Praktikertjänst']
        }
        
        self.item_categories = {
            'food': ['mjölk', 'bröd', 'ägg', 'kött', 'fisk', 'frukt', 'grönsaker'],
            'household': ['tvättmedel', 'diskmedel', 'toalettpapper', 'städ'],
            'personal_care': ['shampoo', 'tvål', 'tandkräm', 'deodorant'],
            'beverages': ['kaffe', 'te', 'juice', 'läsk', 'vatten']
        }
    
    async def categorize_expense(
        self,
        vendor: str,
        items: List[Dict],
        amount: float
    ) -> Dict[str, Any]:
        """Categorize expense based on vendor and items"""
        
        # Primary categorization by vendor
        primary_category = self.categorize_by_vendor(vendor)
        
        # Sub-categorization by items (for groceries)
        sub_categories = {}
        if primary_category == 'groceries' and items:
            sub_categories = self.categorize_grocery_items(items)
        
        # Detect recurring expenses
        is_recurring = await self.detect_recurring_expense(vendor, amount)
        
        return {
            'primary_category': primary_category,
            'sub_categories': sub_categories,
            'is_recurring': is_recurring,
            'confidence': self.calculate_confidence(vendor, items)
        }
    
    def categorize_by_vendor(self, vendor: str) -> str:
        """Categorize based on vendor name"""
        vendor_lower = vendor.lower()
        
        for category, vendors in self.vendor_categories.items():
            if any(v.lower() in vendor_lower for v in vendors):
                return category
        
        return 'other'
    
    def categorize_grocery_items(self, items: List[Dict]) -> Dict[str, float]:
        """Categorize grocery items by type"""
        category_totals = defaultdict(float)
        
        for item in items:
            item_name_lower = item['name'].lower()
            categorized = False
            
            for category, keywords in self.item_categories.items():
                if any(keyword in item_name_lower for keyword in keywords):
                    category_totals[category] += item['total']
                    categorized = True
                    break
            
            if not categorized:
                category_totals['other'] += item['total']
        
        # Convert to percentages
        total = sum(category_totals.values())
        if total > 0:
            return {cat: (amount / total * 100) for cat, amount in category_totals.items()}
        
        return {}
    
    async def detect_recurring_expense(self, vendor: str, amount: float) -> bool:
        """Detect if this is likely a recurring expense"""
        # Check historical data for similar expenses
        similar_expenses = await query_database(
            """
            SELECT COUNT(*) as count, 
                   AVG(amount) as avg_amount,
                   STDDEV(amount) as stddev_amount
            FROM expenses
            WHERE vendor = $1
              AND date > CURRENT_DATE - INTERVAL '90 days'
              AND ABS(amount - $2) < 10
            """,
            [vendor, amount]
        )
        
        if similar_expenses and similar_expenses[0]['count'] >= 2:
            # Low standard deviation suggests recurring
            if similar_expenses[0]['stddev_amount'] < 5:
                return True
        
        return False
```

### Expense Analytics

```python
# expense_tracking/analytics.py
from datetime import datetime, timedelta
import pandas as pd
import numpy as np

class ExpenseAnalytics:
    def __init__(self, user_id: str):
        self.user_id = user_id
    
    async def generate_monthly_report(self, year: int, month: int) -> Dict[str, Any]:
        """Generate comprehensive monthly expense report"""
        
        # Fetch all expenses for the month
        expenses = await self.fetch_monthly_expenses(year, month)
        
        # Calculate totals by category
        category_breakdown = self.calculate_category_breakdown(expenses)
        
        # Compare with previous month
        previous_comparison = await self.compare_with_previous_month(year, month)
        
        # Identify unusual expenses
        anomalies = await self.detect_expense_anomalies(expenses)
        
        # Calculate daily average
        daily_stats = self.calculate_daily_statistics(expenses)
        
        # Merchant analysis
        merchant_analysis = self.analyze_merchants(expenses)
        
        # Budget tracking
        budget_status = await self.check_budget_status(year, month, category_breakdown)
        
        return {
            'period': f"{year}-{month:02d}",
            'total_expenses': sum(e['amount'] for e in expenses),
            'transaction_count': len(expenses),
            'category_breakdown': category_breakdown,
            'daily_statistics': daily_stats,
            'merchant_analysis': merchant_analysis,
            'comparison': previous_comparison,
            'anomalies': anomalies,
            'budget_status': budget_status,
            'insights': await self.generate_insights(expenses, category_breakdown)
        }
    
    def calculate_category_breakdown(self, expenses: List[Dict]) -> Dict[str, Dict]:
        """Calculate spending by category"""
        category_data = defaultdict(lambda: {'amount': 0, 'count': 0, 'items': []})
        
        for expense in expenses:
            category = expense['category']
            category_data[category]['amount'] += expense['amount']
            category_data[category]['count'] += 1
            category_data[category]['items'].append({
                'date': expense['date'],
                'vendor': expense['vendor'],
                'amount': expense['amount']
            })
        
        # Calculate percentages
        total = sum(data['amount'] for data in category_data.values())
        
        for category, data in category_data.items():
            data['percentage'] = (data['amount'] / total * 100) if total > 0 else 0
            data['average'] = data['amount'] / data['count'] if data['count'] > 0 else 0
        
        return dict(category_data)
    
    async def detect_expense_anomalies(self, expenses: List[Dict]) -> List[Dict]:
        """Detect unusual expenses using statistical methods"""
        anomalies = []
        
        # Group by category
        category_expenses = defaultdict(list)
        for expense in expenses:
            category_expenses[expense['category']].append(expense['amount'])
        
        # Detect outliers per category
        for category, amounts in category_expenses.items():
            if len(amounts) < 3:
                continue
            
            # Calculate statistics
            mean = np.mean(amounts)
            std = np.std(amounts)
            
            # Find outliers (2 standard deviations)
            for expense in expenses:
                if expense['category'] == category:
                    z_score = abs((expense['amount'] - mean) / std) if std > 0 else 0
                    
                    if z_score > 2:
                        anomalies.append({
                            'expense_id': expense['id'],
                            'date': expense['date'],
                            'vendor': expense['vendor'],
                            'amount': expense['amount'],
                            'category': category,
                            'z_score': z_score,
                            'reason': f"Amount is {z_score:.1f} standard deviations from category average"
                        })
        
        return anomalies
    
    def calculate_daily_statistics(self, expenses: List[Dict]) -> Dict[str, Any]:
        """Calculate daily spending statistics"""
        daily_totals = defaultdict(float)
        
        for expense in expenses:
            date = expense['date']
            daily_totals[date] += expense['amount']
        
        if not daily_totals:
            return {}
        
        amounts = list(daily_totals.values())
        
        return {
            'average_daily': np.mean(amounts),
            'median_daily': np.median(amounts),
            'max_daily': max(amounts),
            'min_daily': min(amounts),
            'std_dev': np.std(amounts),
            'spending_days': len(daily_totals),
            'highest_day': max(daily_totals.items(), key=lambda x: x[1]),
            'lowest_day': min(daily_totals.items(), key=lambda x: x[1])
        }
    
    async def generate_insights(
        self,
        expenses: List[Dict],
        category_breakdown: Dict
    ) -> List[str]:
        """Generate actionable insights from expense data"""
        insights = []
        
        # Category insights
        if 'groceries' in category_breakdown:
            grocery_data = category_breakdown['groceries']
            if grocery_data['percentage'] > 40:
                insights.append(
                    f"Groceries account for {grocery_data['percentage']:.1f}% of your expenses. "
                    "Consider meal planning to optimize this spending."
                )
        
        # Recurring expense insights
        recurring_count = sum(1 for e in expenses if e.get('is_recurring'))
        if recurring_count > 5:
            insights.append(
                f"You have {recurring_count} recurring expenses. "
                "Review subscriptions to ensure you're using all services."
            )
        
        # Weekend vs weekday spending
        weekend_spending = sum(
            e['amount'] for e in expenses 
            if datetime.strptime(e['date'], '%Y-%m-%d').weekday() >= 5
        )
        weekday_spending = sum(
            e['amount'] for e in expenses 
            if datetime.strptime(e['date'], '%Y-%m-%d').weekday() < 5
        )
        
        if weekend_spending > weekday_spending * 0.5:
            insights.append(
                "Your weekend spending is significant. "
                "Consider setting a weekend budget to control discretionary spending."
            )
        
        return insights
```

### Budget Management

```python
# expense_tracking/budget_manager.py
class BudgetManager:
    def __init__(self, user_id: str):
        self.user_id = user_id
    
    async def set_budget(self, budgets: Dict[str, float], period: str = 'monthly'):
        """Set spending budgets by category"""
        budget_data = {
            'user_id': self.user_id,
            'period': period,
            'budgets': budgets,
            'created_at': datetime.utcnow()
        }
        
        await execute_query(
            """
            INSERT INTO user_budgets (user_id, period, budgets_json, active)
            VALUES ($1, $2, $3, true)
            ON CONFLICT (user_id, period) WHERE active = true
            DO UPDATE SET budgets_json = $3, updated_at = CURRENT_TIMESTAMP
            """,
            [self.user_id, period, json.dumps(budgets)]
        )
    
    async def check_budget_status(self, date: datetime) -> Dict[str, Any]:
        """Check current budget status"""
        # Get active budget
        budget_result = await query_database(
            """
            SELECT budgets_json 
            FROM user_budgets 
            WHERE user_id = $1 AND active = true AND period = 'monthly'
            """,
            [self.user_id]
        )
        
        if not budget_result:
            return {'has_budget': False}
        
        budgets = json.loads(budget_result[0]['budgets_json'])
        
        # Get current month's expenses
        start_date = date.replace(day=1)
        expenses = await query_database(
            """
            SELECT category, SUM(amount) as total
            FROM expenses
            WHERE user_id = $1 AND date >= $2 AND date < $3
            GROUP BY category
            """,
            [self.user_id, start_date, start_date + timedelta(days=32)]
        )
        
        # Calculate status
        status = {}
        for expense in expenses:
            category = expense['category']
            spent = expense['total']
            budget = budgets.get(category, 0)
            
            if budget > 0:
                percentage = (spent / budget) * 100
                status[category] = {
                    'budget': budget,
                    'spent': spent,
                    'remaining': budget - spent,
                    'percentage': percentage,
                    'status': self.get_budget_status(percentage)
                }
        
        # Add categories with budget but no expenses
        for category, budget in budgets.items():
            if category not in status:
                status[category] = {
                    'budget': budget,
                    'spent': 0,
                    'remaining': budget,
                    'percentage': 0,
                    'status': 'on_track'
                }
        
        return {
            'has_budget': True,
            'period': f"{date.year}-{date.month:02d}",
            'categories': status,
            'total_budget': sum(budgets.values()),
            'total_spent': sum(e['total'] for e in expenses),
            'alerts': self.generate_budget_alerts(status)
        }
    
    def get_budget_status(self, percentage: float) -> str:
        """Determine budget status based on percentage used"""
        if percentage >= 100:
            return 'exceeded'
        elif percentage >= 90:
            return 'critical'
        elif percentage >= 75:
            return 'warning'
        else:
            return 'on_track'
    
    def generate_budget_alerts(self, status: Dict) -> List[Dict]:
        """Generate alerts for budget issues"""
        alerts = []
        
        for category, data in status.items():
            if data['status'] == 'exceeded':
                alerts.append({
                    'type': 'budget_exceeded',
                    'category': category,
                    'message': f"{category} budget exceeded by {abs(data['remaining']):.2f} SEK",
                    'severity': 'high'
                })
            elif data['status'] == 'critical':
                alerts.append({
                    'type': 'budget_critical',
                    'category': category,
                    'message': f"Only {data['remaining']:.2f} SEK left in {category} budget",
                    'severity': 'medium'
                })
        
        return alerts
```

### Receipt Storage and Retrieval

```python
# expense_tracking/receipt_storage.py
import hashlib
from pathlib import Path

class ReceiptStorage:
    def __init__(self):
        self.base_path = Path("/data/receipts")
        self.base_path.mkdir(parents=True, exist_ok=True)
    
    async def store_receipt(
        self,
        user_id: str,
        file_data: bytes,
        original_filename: str,
        expense_id: str
    ) -> Dict[str, str]:
        """Store receipt file with proper organization"""
        
        # Calculate file hash
        file_hash = hashlib.sha256(file_data).hexdigest()
        
        # Check for duplicates
        existing = await query_database(
            "SELECT id FROM documents WHERE hash_sha256 = $1",
            [file_hash]
        )
        
        if existing:
            return {'status': 'duplicate', 'document_id': existing[0]['id']}
        
        # Create user directory structure
        date = datetime.now()
        user_path = self.base_path / user_id / str(date.year) / f"{date.month:02d}"
        user_path.mkdir(parents=True, exist_ok=True)
        
        # Generate filename
        extension = Path(original_filename).suffix
        stored_filename = f"{expense_id}_{file_hash[:8]}{extension}"
        file_path = user_path / stored_filename
        
        # Store encrypted file
        encrypted_data = await self.encrypt_file(file_data, user_id)
        
        with open(file_path, 'wb') as f:
            f.write(encrypted_data)
        
        # Store metadata in database
        document_id = await execute_query(
            """
            INSERT INTO documents (
                user_id, type, path, original_filename,
                file_size_bytes, mime_type, hash_sha256
            ) VALUES ($1, $2, $3, $4, $5, $6, $7)
            RETURNING id
            """,
            [
                user_id, 'receipt', str(file_path),
                original_filename, len(file_data),
                self.get_mime_type(extension), file_hash
            ]
        )
        
        # Link to expense
        await execute_query(
            "UPDATE expenses SET receipt_path = $1 WHERE id = $2",
            [str(file_path), expense_id]
        )
        
        return {
            'status': 'stored',
            'document_id': document_id,
            'path': str(file_path),
            'hash': file_hash
        }
    
    async def retrieve_receipt(self, expense_id: str, user_id: str) -> bytes:
        """Retrieve and decrypt receipt file"""
        result = await query_database(
            """
            SELECT d.path, d.hash_sha256
            FROM documents d
            JOIN expenses e ON e.receipt_path = d.path
            WHERE e.id = $1 AND e.user_id = $2
            """,
            [expense_id, user_id]
        )
        
        if not result:
            raise ValueError("Receipt not found")
        
        file_path = result[0]['path']
        
        # Read encrypted file
        with open(file_path, 'rb') as f:
            encrypted_data = f.read()
        
        # Decrypt
        decrypted_data = await self.decrypt_file(encrypted_data, user_id)
        
        # Verify hash
        if hashlib.sha256(decrypted_data).hexdigest() != result[0]['hash_sha256']:
            raise ValueError("Receipt integrity check failed")
        
        return decrypted_data
```

## Integration with Other Features

### Inventory Updates from Grocery Receipts

```python
# expense_tracking/inventory_integration.py
class InventoryIntegration:
    async def update_inventory_from_receipt(
        self,
        user_id: str,
        receipt_items: List[Dict],
        purchase_date: str
    ):
        """Update inventory based on grocery receipt items"""
        
        # Map receipt items to inventory categories
        categorized_items = await self.categorize_receipt_items(receipt_items)
        
        for item in categorized_items:
            # Check if item exists in inventory
            existing = await query_database(
                """
                SELECT id, quantity, unit 
                FROM inventory 
                WHERE user_id = $1 AND LOWER(item_name) = LOWER($2)
                """,
                [user_id, item['name']]
            )
            
            if existing:
                # Update quantity
                await execute_query(
                    """
                    UPDATE inventory 
                    SET quantity = quantity + $1,
                        purchase_date = $2,
                        updated_at = CURRENT_TIMESTAMP
                    WHERE id = $3
                    """,
                    [item['quantity'], purchase_date, existing[0]['id']]
                )
            else:
                # Add new item
                await execute_query(
                    """
                    INSERT INTO inventory (
                        user_id, item_name, quantity, unit,
                        category, purchase_date, purchase_price
                    ) VALUES ($1, $2, $3, $4, $5, $6, $7)
                    """,
                    [
                        user_id, item['name'], item['quantity'],
                        item['unit'], item['category'],
                        purchase_date, item['price']
                    ]
                )
```

### Expense Notifications

```python
# expense_tracking/notifications.py
class ExpenseNotifications:
    async def setup_notifications(self, user_id: str):
        """Setup expense-related notifications"""
        
        # Budget alerts
        await self.schedule_budget_check(user_id)
        
        # Weekly spending summary
        await self.schedule_weekly_summary(user_id)
        
        # Receipt reminders
        await self.setup_receipt_reminders(user_id)
    
    async def send_budget_alert(self, user_id: str, alert: Dict):
        """Send budget alert notification"""
        notification = {
            'user_id': user_id,
            'type': 'budget_alert',
            'title': f"Budget Alert: {alert['category']}",
            'message': alert['message'],
            'priority': alert['severity'],
            'action_url': f"/expenses/budget/{alert['category']}"
        }
        
        await send_push_notification(notification)
```
# ULTRON Inventory Management Feature

## Overview

The inventory management feature tracks both food and non-food items, monitors expiry dates, provides low-stock alerts, and integrates with meal planning and shopping lists. It uses intelligent categorization and predictive analytics to minimize waste and optimize purchasing.

## Food Inventory Management

### Inventory Tracking System

```python
# inventory_management/food_tracker.py
from datetime import datetime, date, timedelta
from typing import Dict, List, Optional, Tuple
import numpy as np

class FoodInventoryTracker:
    def __init__(self, user_id: str):
        self.user_id = user_id
        self.categories = {
            'dairy': ['milk', 'cheese', 'yogurt', 'butter', 'cream'],
            'meat': ['chicken', 'beef', 'pork', 'fish', 'lamb'],
            'vegetables': ['tomato', 'onion', 'potato', 'carrot', 'pepper'],
            'fruits': ['apple', 'banana', 'orange', 'berries', 'grapes'],
            'grains': ['rice', 'pasta', 'bread', 'flour', 'oats'],
            'pantry': ['oil', 'spices', 'sugar', 'salt', 'canned'],
            'frozen': ['frozen vegetables', 'ice cream', 'frozen meals'],
            'beverages': ['juice', 'soda', 'water', 'tea', 'coffee']
        }
    
    async def add_item(
        self,
        item_name: str,
        quantity: float,
        unit: str,
        expiry_date: Optional[date] = None,
        category: Optional[str] = None,
        barcode: Optional[str] = None,
        purchase_price: Optional[float] = None,
        location: str = 'pantry',
        context: Optional[Dict] = None
    ) -> str:
        """Add item to food inventory"""
        
        # Auto-categorize if not provided
        if not category:
            category = self.categorize_item(item_name)
        
        # Estimate expiry date if not provided
        if not expiry_date:
            expiry_date = self.estimate_expiry_date(item_name, category)
        
        # Check for existing item
        existing = await self.find_existing_item(item_name, location)
        
        if existing:
            # Update quantity
            return await self.update_quantity(
                existing['id'],
                existing['quantity'] + quantity,
                merge_context=context
            )
        else:
            # Create new item
            item_id = str(uuid.uuid4())
            
            await execute_query(
                """
                INSERT INTO inventory (
                    id, user_id, item_name, quantity, unit,
                    expiry_date, category, barcode, purchase_date,
                    purchase_price, location, context_json
                ) VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12)
                """,
                [
                    item_id, self.user_id, item_name, quantity, unit,
                    expiry_date, category, barcode, date.today(),
                    purchase_price, location, json.dumps(context or {})
                ]
            )
            
            # Set up expiry notifications
            if expiry_date:
                await self.schedule_expiry_notifications(item_id, item_name, expiry_date)
            
            return item_id
    
    def categorize_item(self, item_name: str) -> str:
        """Auto-categorize food item based on name"""
        item_lower = item_name.lower()
        
        for category, keywords in self.categories.items():
            if any(keyword in item_lower for keyword in keywords):
                return category
        
        # Use ML model for complex categorization
        return self.ml_categorize(item_name)
    
    def estimate_expiry_date(self, item_name: str, category: str) -> date:
        """Estimate expiry date based on item type"""
        
        # Default shelf life in days
        shelf_life = {
            'dairy': 7,
            'meat': 3,
            'vegetables': 7,
            'fruits': 5,
            'grains': 180,
            'pantry': 365,
            'frozen': 90,
            'beverages': 30
        }
        
        # Specific item overrides
        specific_items = {
            'milk': 7,
            'bread': 5,
            'eggs': 21,
            'cheese': 30,
            'yogurt': 14,
            'fresh herbs': 3,
            'lettuce': 5,
            'tomatoes': 7,
            'bananas': 5,
            'apples': 30
        }
        
        # Check specific items first
        for item, days in specific_items.items():
            if item in item_name.lower():
                return date.today() + timedelta(days=days)
        
        # Use category default
        days = shelf_life.get(category, 30)
        return date.today() + timedelta(days=days)
    
    async def update_quantity(
        self,
        item_id: str,
        new_quantity: float,
        merge_context: Optional[Dict] = None
    ) -> str:
        """Update item quantity with history tracking"""
        
        # Get current item data
        current = await query_database(
            "SELECT quantity, context_json FROM inventory WHERE id = $1",
            [item_id]
        )
        
        if not current:
            raise ValueError("Item not found")
        
        # Merge context if provided
        context = json.loads(current[0]['context_json'])
        if merge_context:
            context.update(merge_context)
        
        # Track quantity change
        quantity_change = new_quantity - current[0]['quantity']
        
        # Update item
        await execute_query(
            """
            UPDATE inventory
            SET quantity = $1,
                context_json = $2,
                updated_at = CURRENT_TIMESTAMP
            WHERE id = $3
            """,
            [new_quantity, json.dumps(context), item_id]
        )
        
        # Log quantity change
        await self.log_quantity_change(item_id, quantity_change, 'manual_update')
        
        # Check if low stock
        if new_quantity > 0:
            await self.check_low_stock(item_id, new_quantity)
        
        return item_id
```

### Expiry Date Management

```python
# inventory_management/expiry_manager.py
from datetime import datetime, date, timedelta

class ExpiryDateManager:
    def __init__(self, user_id: str):
        self.user_id = user_id
        self.notification_thresholds = [1, 3, 7]  # Days before expiry
    
    async def check_expiring_items(self) -> Dict[str, List[Dict]]:
        """Check for items expiring soon"""
        
        expiring_items = {
            'expired': [],
            'today': [],
            'next_3_days': [],
            'next_week': []
        }
        
        # Query items by expiry status
        items = await query_database(
            """
            SELECT id, item_name, quantity, unit, expiry_date,
                   category, location, purchase_price,
                   EXTRACT(day FROM expiry_date - CURRENT_DATE) as days_until_expiry
            FROM inventory
            WHERE user_id = $1 
              AND quantity > 0
              AND expiry_date IS NOT NULL
            ORDER BY expiry_date
            """,
            [self.user_id]
        )
        
        for item in items:
            days_left = item['days_until_expiry']
            item_dict = dict(item)
            
            if days_left < 0:
                expiring_items['expired'].append(item_dict)
            elif days_left == 0:
                expiring_items['today'].append(item_dict)
            elif days_left <= 3:
                expiring_items['next_3_days'].append(item_dict)
            elif days_left <= 7:
                expiring_items['next_week'].append(item_dict)
        
        return expiring_items
    
    async def schedule_expiry_notifications(
        self,
        item_id: str,
        item_name: str,
        expiry_date: date
    ):
        """Schedule notifications for expiring items"""
        
        for days_before in self.notification_thresholds:
            notification_date = expiry_date - timedelta(days=days_before)
            
            if notification_date >= date.today():
                await schedule_notification({
                    'user_id': self.user_id,
                    'type': 'expiry_warning',
                    'scheduled_date': notification_date,
                    'data': {
                        'item_id': item_id,
                        'item_name': item_name,
                        'expiry_date': expiry_date.isoformat(),
                        'days_before': days_before
                    }
                })
    
    async def suggest_recipes_for_expiring(
        self,
        expiring_items: List[Dict]
    ) -> List[Dict]:
        """Suggest recipes to use expiring items"""
        
        # Get item names
        item_names = [item['item_name'] for item in expiring_items]
        
        # Query recipes containing these items
        recipes = await query_database(
            """
            SELECT DISTINCT r.*, 
                   array_agg(DISTINCT ei.item_name) as matching_items,
                   COUNT(DISTINCT ei.id) as match_count
            FROM recipes r
            JOIN recipe_ingredients ri ON r.id = ri.recipe_id
            JOIN ingredients i ON ri.ingredient_id = i.id
            JOIN inventory ei ON LOWER(ei.item_name) LIKE '%' || LOWER(i.name) || '%'
            WHERE ei.user_id = $1 
              AND ei.id = ANY($2)
            GROUP BY r.id
            ORDER BY match_count DESC, r.times_cooked DESC
            LIMIT 10
            """,
            [self.user_id, [item['id'] for item in expiring_items]]
        )
        
        # Score recipes by expiry urgency
        scored_recipes = []
        for recipe in recipes:
            urgency_score = self.calculate_urgency_score(
                recipe['matching_items'],
                expiring_items
            )
            
            scored_recipes.append({
                'recipe': dict(recipe),
                'urgency_score': urgency_score,
                'matching_items': recipe['matching_items'],
                'saves_value': sum(
                    item['purchase_price'] or 0 
                    for item in expiring_items 
                    if item['item_name'] in recipe['matching_items']
                )
            })
        
        return sorted(scored_recipes, key=lambda x: x['urgency_score'], reverse=True)
    
    def calculate_urgency_score(
        self,
        matching_items: List[str],
        expiring_items: List[Dict]
    ) -> float:
        """Calculate urgency score for recipe based on expiry dates"""
        
        score = 0
        for item in expiring_items:
            if item['item_name'] in matching_items:
                days_left = item['days_until_expiry']
                
                if days_left <= 0:
                    score += 100  # Expired
                elif days_left == 1:
                    score += 50   # Tomorrow
                elif days_left <= 3:
                    score += 25   # Next 3 days
                elif days_left <= 7:
                    score += 10   # Next week
                
                # Add value weight
                if item.get('purchase_price'):
                    score += item['purchase_price'] / 10
        
        return score
```

### Smart Stock Management

```python
# inventory_management/stock_manager.py
import numpy as np
from sklearn.linear_model import LinearRegression
from datetime import datetime, timedelta

class SmartStockManager:
    def __init__(self, user_id: str):
        self.user_id = user_id
        self.consumption_model = LinearRegression()
    
    async def analyze_consumption_patterns(
        self,
        item_name: str,
        days: int = 90
    ) -> Dict[str, Any]:
        """Analyze consumption patterns for an item"""
        
        # Get historical data
        history = await query_database(
            """
            SELECT date, quantity_change, change_type
            FROM inventory_history
            WHERE user_id = $1 
              AND item_name = $2
              AND date > CURRENT_DATE - INTERVAL '%s days'
            ORDER BY date
            """,
            [self.user_id, item_name, days]
        )
        
        if len(history) < 5:
            return {'insufficient_data': True}
        
        # Calculate daily consumption
        consumption_data = self.calculate_daily_consumption(history)
        
        # Fit prediction model
        X = np.array(range(len(consumption_data))).reshape(-1, 1)
        y = np.array(consumption_data)
        
        self.consumption_model.fit(X, y)
        
        # Calculate statistics
        avg_daily_consumption = np.mean(consumption_data)
        consumption_trend = self.consumption_model.coef_[0]
        
        # Predict future consumption
        future_days = 30
        future_X = np.array(range(len(consumption_data), len(consumption_data) + future_days)).reshape(-1, 1)
        predicted_consumption = self.consumption_model.predict(future_X)
        
        return {
            'average_daily_consumption': float(avg_daily_consumption),
            'consumption_trend': float(consumption_trend),
            'predicted_30_day_consumption': float(np.sum(predicted_consumption)),
            'recommended_reorder_quantity': self.calculate_reorder_quantity(
                avg_daily_consumption,
                predicted_consumption
            ),
            'consumption_pattern': self.identify_consumption_pattern(consumption_data)
        }
    
    async def generate_shopping_suggestions(self) -> List[Dict]:
        """Generate intelligent shopping suggestions"""
        
        suggestions = []
        
        # Get all tracked items
        items = await query_database(
            """
            SELECT DISTINCT item_name, category, 
                   AVG(quantity) as avg_quantity,
                   MIN(quantity) as min_quantity
            FROM inventory
            WHERE user_id = $1
            GROUP BY item_name, category
            """,
            [self.user_id]
        )
        
        for item in items:
            # Analyze consumption
            analysis = await self.analyze_consumption_patterns(item['item_name'])
            
            if analysis.get('insufficient_data'):
                continue
            
            # Check current stock
            current_stock = await self.get_current_stock(item['item_name'])
            
            # Calculate days until stockout
            if analysis['average_daily_consumption'] > 0:
                days_until_stockout = current_stock / analysis['average_daily_consumption']
            else:
                days_until_stockout = float('inf')
            
            # Generate suggestion if low stock
            if days_until_stockout < 7:
                suggestions.append({
                    'item_name': item['item_name'],
                    'category': item['category'],
                    'current_stock': current_stock,
                    'days_until_stockout': days_until_stockout,
                    'recommended_quantity': analysis['recommended_reorder_quantity'],
                    'priority': self.calculate_priority(days_until_stockout, item['category']),
                    'usual_consumption': analysis['average_daily_consumption'],
                    'reason': self.generate_suggestion_reason(
                        item['item_name'],
                        days_until_stockout,
                        analysis
                    )
                })
        
        # Sort by priority
        suggestions.sort(key=lambda x: x['priority'], reverse=True)
        
        return suggestions
    
    def calculate_reorder_quantity(
        self,
        avg_consumption: float,
        predicted_consumption: np.ndarray
    ) -> float:
        """Calculate optimal reorder quantity"""
        
        # Basic EOQ-inspired calculation
        # Assume 2-week supply as optimal
        optimal_days = 14
        
        # Add buffer for variability
        std_dev = np.std(predicted_consumption[:optimal_days])
        buffer = std_dev * 1.5
        
        reorder_quantity = (avg_consumption * optimal_days) + buffer
        
        # Round to practical quantities
        if reorder_quantity < 1:
            return 1
        elif reorder_quantity < 5:
            return round(reorder_quantity, 1)
        else:
            return round(reorder_quantity)
    
    async def check_low_stock(self, item_id: str, current_quantity: float):
        """Check if item is low on stock and send alerts"""
        
        # Get item details
        item = await query_database(
            "SELECT item_name, category, unit FROM inventory WHERE id = $1",
            [item_id]
        )
        
        if not item:
            return
        
        item_data = item[0]
        
        # Get consumption analysis
        analysis = await self.analyze_consumption_patterns(item_data['item_name'])
        
        if analysis.get('insufficient_data'):
            # Use simple threshold
            threshold = self.get_category_threshold(item_data['category'])
        else:
            # Dynamic threshold based on consumption
            threshold = analysis['average_daily_consumption'] * 7  # 1 week supply
        
        if current_quantity <= threshold:
            await self.send_low_stock_alert(item_data, current_quantity, threshold)
```

### Non-Food Inventory

```python
# inventory_management/non_food_tracker.py
class NonFoodInventoryTracker:
    def __init__(self, user_id: str):
        self.user_id = user_id
        self.categories = [
            'electronics',
            'appliances', 
            'furniture',
            'tools',
            'cleaning',
            'personal_care',
            'office_supplies',
            'hobby',
            'seasonal',
            'other'
        ]
    
    async def add_non_food_item(
        self,
        item_name: str,
        category: str,
        purchase_date: Optional[date] = None,
        purchase_price: Optional[float] = None,
        warranty_info: Optional[Dict] = None,
        serial_number: Optional[str] = None,
        model_number: Optional[str] = None,
        manufacturer: Optional[str] = None,
        location: Optional[str] = None,
        quantity: int = 1,
        image_path: Optional[str] = None,
        context: Optional[Dict] = None
    ) -> str:
        """Add non-food item to inventory"""
        
        item_id = str(uuid.uuid4())
        
        # Process warranty information
        if warranty_info:
            warranty_info = self.process_warranty_info(warranty_info, purchase_date)
        
        await execute_query(
            """
            INSERT INTO non_food_inventory (
                id, user_id, item_name, category, purchase_date,
                purchase_price, warranty_info, serial_number,
                model_number, manufacturer, location, quantity,
                image_path, context_json
            ) VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14)
            """,
            [
                item_id, self.user_id, item_name, category,
                purchase_date or date.today(), purchase_price,
                json.dumps(warranty_info or {}), serial_number,
                model_number, manufacturer, location, quantity,
                image_path, json.dumps(context or {})
            ]
        )
        
        # Schedule warranty expiration reminder
        if warranty_info and warranty_info.get('end_date'):
            await self.schedule_warranty_reminder(item_id, item_name, warranty_info['end_date'])
        
        # Calculate and store depreciation schedule
        if purchase_price and category in ['electronics', 'appliances']:
            await self.calculate_depreciation(item_id, purchase_price, category)
        
        return item_id
    
    def process_warranty_info(
        self,
        warranty_info: Dict,
        purchase_date: Optional[date]
    ) -> Dict:
        """Process and standardize warranty information"""
        
        processed = warranty_info.copy()
        
        # Set start date if not provided
        if 'start_date' not in processed:
            processed['start_date'] = (purchase_date or date.today()).isoformat()
        
        # Calculate end date if duration provided
        if 'duration_months' in processed and 'end_date' not in processed:
            start = datetime.strptime(processed['start_date'], '%Y-%m-%d').date()
            end = start + timedelta(days=processed['duration_months'] * 30)
            processed['end_date'] = end.isoformat()
        
        # Set warranty type
        if 'type' not in processed:
            processed['type'] = 'manufacturer'
        
        return processed
    
    async def search_items(
        self,
        query: Optional[str] = None,
        category: Optional[str] = None,
        location: Optional[str] = None,
        has_warranty: Optional[bool] = None
    ) -> List[Dict]:
        """Search non-food inventory with filters"""
        
        conditions = ["user_id = $1"]
        params = [self.user_id]
        param_count = 1
        
        if query:
            param_count += 1
            conditions.append(f"""
                (LOWER(item_name) LIKE LOWER($%s) 
                 OR LOWER(manufacturer) LIKE LOWER($%s)
                 OR LOWER(model_number) LIKE LOWER($%s))
            """ % (param_count, param_count, param_count))
            params.append(f"%{query}%")
        
        if category:
            param_count += 1
            conditions.append(f"category = ${param_count}")
            params.append(category)
        
        if location:
            param_count += 1
            conditions.append(f"location = ${param_count}")
            params.append(location)
        
        if has_warranty is not None:
            if has_warranty:
                conditions.append("warranty_info->>'end_date' > CURRENT_DATE::text")
            else:
                conditions.append("warranty_info->>'end_date' <= CURRENT_DATE::text")
        
        query_sql = f"""
            SELECT *, 
                   CASE 
                     WHEN warranty_info->>'end_date' > CURRENT_DATE::text 
                     THEN true 
                     ELSE false 
                   END as warranty_active
            FROM non_food_inventory
            WHERE {' AND '.join(conditions)}
            ORDER BY purchase_date DESC
        """
        
        return await query_database(query_sql, params)
    
    async def get_warranty_expiring_soon(self, days: int = 30) -> List[Dict]:
        """Get items with warranties expiring soon"""
        
        items = await query_database(
            """
            SELECT id, item_name, warranty_info, purchase_date, purchase_price
            FROM non_food_inventory
            WHERE user_id = $1
              AND warranty_info->>'end_date' IS NOT NULL
              AND warranty_info->>'end_date'::date > CURRENT_DATE
              AND warranty_info->>'end_date'::date <= CURRENT_DATE + INTERVAL '%s days'
            ORDER BY warranty_info->>'end_date'
            """,
            [self.user_id, days]
        )
        
        return [{
            **dict(item),
            'days_until_expiry': (
                datetime.strptime(item['warranty_info']['end_date'], '%Y-%m-%d').date() - 
                date.today()
            ).days
        } for item in items]
    
    async def calculate_total_value(self) -> Dict[str, float]:
        """Calculate total value of non-food inventory"""
        
        values = await query_database(
            """
            SELECT 
                category,
                SUM(purchase_price * quantity) as category_value,
                COUNT(*) as item_count
            FROM non_food_inventory
            WHERE user_id = $1 AND purchase_price IS NOT NULL
            GROUP BY category
            """,
            [self.user_id]
        )
        
        total_value = sum(v['category_value'] for v in values)
        
        return {
            'total_value': total_value,
            'by_category': {
                v['category']: {
                    'value': v['category_value'],
                    'count': v['item_count'],
                    'percentage': (v['category_value'] / total_value * 100) if total_value > 0 else 0
                }
                for v in values
            }
        }
```

### Inventory Analytics

```python
# inventory_management/analytics.py
class InventoryAnalytics:
    def __init__(self, user_id: str):
        self.user_id = user_id
    
    async def generate_waste_report(
        self,
        start_date: date,
        end_date: date
    ) -> Dict[str, Any]:
        """Generate food waste analysis report"""
        
        # Get expired items in period
        wasted_items = await query_database(
            """
            SELECT 
                item_name, category, quantity, unit,
                purchase_price, expiry_date,
                EXTRACT(day FROM expiry_date - purchase_date) as shelf_life_days
            FROM inventory_history
            WHERE user_id = $1
              AND change_type = 'expired'
              AND date BETWEEN $2 AND $3
            """,
            [self.user_id, start_date, end_date]
        )
        
        # Calculate waste metrics
        total_waste_value = sum(
            (item['purchase_price'] or 0) * item['quantity'] 
            for item in wasted_items
        )
        
        # Group by category
        category_waste = defaultdict(lambda: {'count': 0, 'value': 0, 'items': []})
        
        for item in wasted_items:
            cat = item['category']
            category_waste[cat]['count'] += 1
            category_waste[cat]['value'] += (item['purchase_price'] or 0) * item['quantity']
            category_waste[cat]['items'].append(item['item_name'])
        
        # Identify patterns
        waste_patterns = await self.identify_waste_patterns(wasted_items)
        
        # Generate recommendations
        recommendations = self.generate_waste_reduction_recommendations(
            waste_patterns,
            category_waste
        )
        
        return {
            'period': f"{start_date} to {end_date}",
            'total_items_wasted': len(wasted_items),
            'total_waste_value': total_waste_value,
            'category_breakdown': dict(category_waste),
            'most_wasted_items': self.get_most_wasted_items(wasted_items),
            'waste_patterns': waste_patterns,
            'recommendations': recommendations,
            'environmental_impact': self.calculate_environmental_impact(wasted_items)
        }
    
    async def identify_waste_patterns(self, wasted_items: List[Dict]) -> Dict[str, Any]:
        """Identify patterns in food waste"""
        
        patterns = {
            'over_purchasing': [],
            'forgotten_items': [],
            'poor_meal_planning': [],
            'storage_issues': []
        }
        
        for item in wasted_items:
            # Over-purchasing: large quantities wasted
            if item['quantity'] > self.get_typical_quantity(item['item_name']):
                patterns['over_purchasing'].append(item['item_name'])
            
            # Forgotten items: long shelf life but still expired
            if item['shelf_life_days'] > 30:
                patterns['forgotten_items'].append(item['item_name'])
            
            # Check if item was in any meal plans
            meal_plan_check = await query_database(
                """
                SELECT COUNT(*) as count
                FROM meal_plans
                WHERE user_id = $1
                  AND planned_meals_json::text LIKE '%' || $2 || '%'
                  AND week_start > $3 - INTERVAL '30 days'
                """,
                [self.user_id, item['item_name'], item['expiry_date']]
            )
            
            if meal_plan_check[0]['count'] == 0:
                patterns['poor_meal_planning'].append(item['item_name'])
        
        return patterns
    
    def generate_waste_reduction_recommendations(
        self,
        patterns: Dict,
        category_waste: Dict
    ) -> List[str]:
        """Generate actionable waste reduction recommendations"""
        
        recommendations = []
        
        # Over-purchasing recommendations
        if len(patterns['over_purchasing']) > 3:
            recommendations.append(
                f"Consider buying smaller quantities of: {', '.join(patterns['over_purchasing'][:3])}. "
                "These items are frequently wasted due to over-purchasing."
            )
        
        # Forgotten items recommendations
        if patterns['forgotten_items']:
            recommendations.append(
                "Set up 'use-by' reminders for pantry items. "
                f"Items like {patterns['forgotten_items'][0]} have long shelf lives but are being forgotten."
            )
        
        # Category-specific recommendations
        highest_waste_category = max(
            category_waste.items(),
            key=lambda x: x[1]['value'],
            default=(None, None)
        )
        
        if highest_waste_category[0]:
            recommendations.append(
                f"{highest_waste_category[0].title()} items account for the highest waste value. "
                "Focus meal planning on using these items before they expire."
            )
        
        # Meal planning recommendations
        if len(patterns['poor_meal_planning']) > 5:
            recommendations.append(
                "Improve meal planning to include more purchased items. "
                "Many items expire without being included in any meal plans."
            )
        
        return recommendations
    
    async def optimize_shopping_list(
        self,
        proposed_items: List[Dict]
    ) -> Dict[str, Any]:
        """Optimize shopping list based on inventory and consumption"""
        
        optimized_list = []
        warnings = []
        savings = 0
        
        for item in proposed_items:
            # Check current stock
            current_stock = await self.get_current_stock(item['name'])
            
            # Get consumption rate
            consumption_analysis = await self.analyze_consumption_patterns(item['name'])
            
            if consumption_analysis.get('insufficient_data'):
                # No optimization possible
                optimized_list.append(item)
                continue
            
            # Calculate optimal quantity
            days_supply = current_stock / consumption_analysis['average_daily_consumption'] if consumption_analysis['average_daily_consumption'] > 0 else float('inf')
            
            if days_supply > 14:
                # Sufficient stock
                warnings.append(f"You have {days_supply:.0f} days supply of {item['name']}")
                savings += item.get('price', 0)
            elif days_supply > 7:
                # Reduce quantity
                reduced_quantity = item['quantity'] * 0.5
                optimized_list.append({
                    **item,
                    'quantity': reduced_quantity,
                    'note': f"Reduced quantity - you have {days_supply:.0f} days supply"
                })
                savings += item.get('price', 0) * 0.5
            else:
                # Keep as is or increase
                if days_supply < 3:
                    increased_quantity = item['quantity'] * 1.5
                    optimized_list.append({
                        **item,
                        'quantity': increased_quantity,
                        'note': f"Increased quantity - only {days_supply:.0f} days supply remaining"
                    })
                else:
                    optimized_list.append(item)
        
        return {
            'optimized_list': optimized_list,
            'warnings': warnings,
            'potential_savings': savings,
            'removed_items': len(proposed_items) - len(optimized_list)
        }
```

## Integration Points

### Receipt Processing Integration

```python
# inventory_management/receipt_integration.py
class ReceiptInventoryIntegration:
    async def update_from_receipt(
        self,
        user_id: str,
        receipt_items: List[Dict],
        store: str,
        purchase_date: date
    ):
        """Update inventory from processed receipt"""
        
        for item in receipt_items:
            # Parse item details
            parsed = await self.parse_receipt_item(item['name'])
            
            # Add to inventory
            await add_item(
                item_name=parsed['name'],
                quantity=parsed['quantity'],
                unit=parsed['unit'],
                category=parsed['category'],
                purchase_price=item['price'],
                context={
                    'store': store,
                    'receipt_line': item['name'],
                    'batch_id': f"{store}_{purchase_date}"
                }
            )
```

### Meal Planning Integration

```python
# inventory_management/meal_integration.py
class MealPlanningInventoryIntegration:
    async def check_ingredients_availability(
        self,
        user_id: str,
        meal_plan: Dict
    ) -> Dict[str, Any]:
        """Check if ingredients are available for meal plan"""
        
        missing_items = []
        low_stock_items = []
        
        for day, meals in meal_plan['planned_meals_json'].items():
            for meal_type, meal in meals.items():
                if meal and meal.get('recipe_id'):
                    recipe = await get_recipe(meal['recipe_id'])
                    
                    for ingredient in recipe['ingredients_json']:
                        available = await check_ingredient_stock(
                            user_id,
                            ingredient['name'],
                            ingredient['quantity'] * meal.get('servings', 1)
                        )
                        
                        if available['status'] == 'missing':
                            missing_items.append({
                                'ingredient': ingredient['name'],
                                'needed': ingredient['quantity'],
                                'unit': ingredient['unit'],
                                'for_meal': f"{day} {meal_type}: {meal['recipe_name']}"
                            })
                        elif available['status'] == 'low':
                            low_stock_items.append({
                                'ingredient': ingredient['name'],
                                'available': available['quantity'],
                                'needed': ingredient['quantity'],
                                'unit': ingredient['unit']
                            })
        
        return {
            'can_execute': len(missing_items) == 0,
            'missing_items': missing_items,
            'low_stock_items': low_stock_items
        }
```
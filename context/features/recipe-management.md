# ULTRON Recipe Management Feature

## Overview

The recipe management feature provides a comprehensive system for storing, discovering, and managing recipes. It includes automated recipe import from websites, nutritional analysis, scaling calculations, and intelligent recipe recommendations based on available ingredients and user preferences.

## Recipe Database Management

### Recipe Storage and Structure

```python
# recipe_management/recipe_manager.py
from typing import Dict, List, Optional, Tuple
import re
from fractions import Fraction

class RecipeManager:
    def __init__(self, user_id: str):
        self.user_id = user_id
        self.supported_sites = [
            'hebbarskitchen.com',
            'indianhealthyrecipes.com',
            'vegrecipesofindia.com',
            'cookwithmanali.com'
        ]
    
    async def add_recipe(
        self,
        name: str,
        cuisine: Optional[str] = None,
        ingredients: List[Dict] = None,
        instructions: List[Dict] = None,
        prep_time_minutes: Optional[int] = None,
        cook_time_minutes: Optional[int] = None,
        servings: int = 4,
        difficulty: str = 'medium',
        tags: Optional[List[str]] = None,
        source_url: Optional[str] = None,
        image_url: Optional[str] = None,
        nutrition_info: Optional[Dict] = None,
        description: Optional[str] = None
    ) -> str:
        """Add a new recipe to the database"""
        
        # Generate recipe ID
        recipe_id = str(uuid.uuid4())
        
        # Process ingredients for searchability
        processed_ingredients = await self.process_ingredients(ingredients or [])
        
        # Calculate nutrition if not provided
        if not nutrition_info and processed_ingredients:
            nutrition_info = await self.calculate_nutrition(processed_ingredients, servings)
        
        # Auto-generate tags if not provided
        if not tags:
            tags = await self.generate_tags(name, ingredients, cuisine)
        
        # Store recipe
        await execute_query(
            """
            INSERT INTO recipes (
                id, name, cuisine, ingredients_json, instructions_json,
                prep_time_minutes, cook_time_minutes, servings_per_recipe,
                difficulty, tags, source_url, image_url,
                nutrition_json, calories_per_serving, description
            ) VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13, $14, $15)
            """,
            [
                recipe_id, name, cuisine,
                json.dumps(processed_ingredients),
                json.dumps(instructions or []),
                prep_time_minutes, cook_time_minutes, servings,
                difficulty, tags, source_url, image_url,
                json.dumps(nutrition_info or {}),
                nutrition_info.get('calories') if nutrition_info else None,
                description
            ]
        )
        
        # Create ingredient associations for search
        await self.create_ingredient_associations(recipe_id, processed_ingredients)
        
        # Add to user's recipe collection
        await self.add_to_user_collection(recipe_id)
        
        return recipe_id
    
    async def process_ingredients(self, ingredients: List[Dict]) -> List[Dict]:
        """Process and standardize ingredients"""
        
        processed = []
        
        for ingredient in ingredients:
            # Parse ingredient text if needed
            if isinstance(ingredient, str):
                parsed = await self.parse_ingredient_text(ingredient)
            else:
                parsed = ingredient
            
            # Standardize units
            if 'unit' in parsed:
                parsed['unit'] = self.standardize_unit(parsed['unit'])
            
            # Extract base ingredient name
            parsed['base_name'] = self.extract_base_ingredient(parsed['name'])
            
            # Categorize ingredient
            parsed['category'] = await self.categorize_ingredient(parsed['base_name'])
            
            # Check for substitutes
            parsed['substitutes'] = await self.get_common_substitutes(parsed['base_name'])
            
            processed.append(parsed)
        
        return processed
    
    async def parse_ingredient_text(self, text: str) -> Dict:
        """Parse free-text ingredient into structured format"""
        
        # Common patterns
        patterns = [
            # "2 cups flour"
            r'^(\d+(?:\.\d+)?|\d+/\d+)\s+(\w+)\s+(.+)$',
            # "1-2 tbsp oil"
            r'^(\d+-\d+)\s+(\w+)\s+(.+)$',
            # "flour - 2 cups"
            r'^(.+?)\s*-\s*(\d+(?:\.\d+)?)\s+(\w+)$',
            # "salt to taste"
            r'^(.+?)\s+(to taste|as needed|optional)$'
        ]
        
        for pattern in patterns:
            match = re.match(pattern, text.lower().strip())
            if match:
                groups = match.groups()
                
                if len(groups) == 3 and groups[0][0].isdigit():
                    # Quantity, unit, ingredient
                    return {
                        'quantity': self.parse_quantity(groups[0]),
                        'unit': groups[1],
                        'name': groups[2],
                        'original_text': text
                    }
                elif len(groups) == 3:
                    # Ingredient, quantity, unit
                    return {
                        'name': groups[0],
                        'quantity': self.parse_quantity(groups[1]),
                        'unit': groups[2],
                        'original_text': text
                    }
                elif len(groups) == 2:
                    # Ingredient, special instruction
                    return {
                        'name': groups[0],
                        'quantity': 0,
                        'unit': groups[1],
                        'optional': 'optional' in groups[1],
                        'original_text': text
                    }
        
        # Fallback: treat as ingredient name only
        return {
            'name': text,
            'quantity': 0,
            'unit': 'item',
            'original_text': text
        }
    
    def parse_quantity(self, quantity_str: str) -> float:
        """Parse quantity string to float"""
        
        # Handle ranges (take average)
        if '-' in quantity_str:
            parts = quantity_str.split('-')
            return (float(Fraction(parts[0])) + float(Fraction(parts[1]))) / 2
        
        # Handle fractions
        try:
            return float(Fraction(quantity_str))
        except:
            return 0.0
    
    def standardize_unit(self, unit: str) -> str:
        """Standardize measurement units"""
        
        unit_map = {
            'tsp': 'teaspoon',
            'tbsp': 'tablespoon',
            'c': 'cup',
            'oz': 'ounce',
            'lb': 'pound',
            'g': 'gram',
            'kg': 'kilogram',
            'ml': 'milliliter',
            'l': 'liter',
            'pinch': 'pinch',
            'dash': 'dash',
            'clove': 'clove',
            'piece': 'piece',
            'item': 'item'
        }
        
        unit_lower = unit.lower().strip()
        
        # Remove trailing 's' for plurals
        if unit_lower.endswith('s') and unit_lower[:-1] in unit_map.values():
            unit_lower = unit_lower[:-1]
        
        return unit_map.get(unit_lower, unit_lower)
```

### Recipe Import and Scraping

```python
# recipe_management/recipe_scraper.py
from bs4 import BeautifulSoup
import json

class RecipeScraper:
    def __init__(self):
        self.site_configs = {
            'hebbarskitchen.com': {
                'name': 'h1.entry-title',
                'ingredients': 'div.wprm-recipe-ingredient',
                'instructions': 'div.wprm-recipe-instruction',
                'prep_time': 'span.wprm-recipe-prep_time-minutes',
                'cook_time': 'span.wprm-recipe-cook_time-minutes',
                'servings': 'span.wprm-recipe-servings',
                'image': 'div.wprm-recipe-image img',
                'nutrition': 'div.wprm-nutrition-label'
            }
        }
    
    async def import_from_url(self, url: str) -> Dict:
        """Import recipe from supported website"""
        
        # Determine site
        domain = self.extract_domain(url)
        
        if domain not in self.site_configs:
            # Try generic recipe schema
            return await self.import_generic_recipe(url)
        
        # Fetch page content using MCP
        page_result = await mcp_execute("playwright-mcp", "browse_page", {
            "url": url,
            "wait_for": self.site_configs[domain]['name']
        })
        
        # Parse content
        soup = BeautifulSoup(page_result['content'], 'html.parser')
        config = self.site_configs[domain]
        
        # Extract recipe data
        recipe_data = {
            'name': self.extract_text(soup, config['name']),
            'source_url': url,
            'ingredients': self.extract_ingredients(soup, config['ingredients']),
            'instructions': self.extract_instructions(soup, config['instructions']),
            'prep_time_minutes': self.extract_number(soup, config['prep_time']),
            'cook_time_minutes': self.extract_number(soup, config['cook_time']),
            'servings': self.extract_number(soup, config['servings']) or 4,
            'image_url': self.extract_image(soup, config['image']),
            'nutrition_info': self.extract_nutrition(soup, config['nutrition'])
        }
        
        # Extract cuisine from URL or content
        recipe_data['cuisine'] = await self.detect_cuisine(recipe_data['name'], url)
        
        # Generate tags
        recipe_data['tags'] = await self.extract_tags(soup, recipe_data['name'])
        
        return recipe_data
    
    async def import_generic_recipe(self, url: str) -> Dict:
        """Import recipe using generic schema.org markup"""
        
        page_result = await mcp_execute("playwright-mcp", "browse_page", {"url": url})
        soup = BeautifulSoup(page_result['content'], 'html.parser')
        
        # Look for JSON-LD recipe schema
        recipe_schema = None
        for script in soup.find_all('script', type='application/ld+json'):
            try:
                data = json.loads(script.string)
                if isinstance(data, dict) and data.get('@type') == 'Recipe':
                    recipe_schema = data
                    break
                elif isinstance(data, list):
                    for item in data:
                        if item.get('@type') == 'Recipe':
                            recipe_schema = item
                            break
            except:
                continue
        
        if not recipe_schema:
            raise ValueError("No recipe schema found on page")
        
        # Parse schema.org data
        return {
            'name': recipe_schema.get('name'),
            'source_url': url,
            'description': recipe_schema.get('description'),
            'ingredients': self.parse_schema_ingredients(recipe_schema.get('recipeIngredient', [])),
            'instructions': self.parse_schema_instructions(recipe_schema.get('recipeInstructions', [])),
            'prep_time_minutes': self.parse_duration(recipe_schema.get('prepTime')),
            'cook_time_minutes': self.parse_duration(recipe_schema.get('cookTime')),
            'servings': recipe_schema.get('recipeYield'),
            'cuisine': recipe_schema.get('recipeCuisine'),
            'image_url': self.get_schema_image(recipe_schema),
            'nutrition_info': self.parse_schema_nutrition(recipe_schema.get('nutrition'))
        }
    
    def parse_schema_ingredients(self, ingredients: List) -> List[Dict]:
        """Parse ingredients from schema.org format"""
        
        parsed = []
        for ingredient in ingredients:
            if isinstance(ingredient, str):
                parsed.append({'original_text': ingredient})
            else:
                parsed.append(ingredient)
        
        return parsed
    
    def parse_schema_instructions(self, instructions: List) -> List[Dict]:
        """Parse instructions from schema.org format"""
        
        parsed = []
        for i, instruction in enumerate(instructions):
            if isinstance(instruction, str):
                parsed.append({
                    'step': i + 1,
                    'text': instruction
                })
            elif isinstance(instruction, dict):
                parsed.append({
                    'step': i + 1,
                    'text': instruction.get('text') or instruction.get('name'),
                    'image': instruction.get('image')
                })
        
        return parsed
    
    def parse_duration(self, duration_str: Optional[str]) -> Optional[int]:
        """Parse ISO 8601 duration to minutes"""
        
        if not duration_str:
            return None
        
        # Parse PT15M format
        import re
        match = re.match(r'PT(?:(\d+)H)?(?:(\d+)M)?', duration_str)
        if match:
            hours = int(match.group(1) or 0)
            minutes = int(match.group(2) or 0)
            return hours * 60 + minutes
        
        return None
```

### Recipe Search and Discovery

```python
# recipe_management/recipe_search.py
from typing import Dict, List, Optional, Tuple
import numpy as np
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.metrics.pairwise import cosine_similarity

class RecipeSearchEngine:
    def __init__(self, user_id: str):
        self.user_id = user_id
        self.tfidf_vectorizer = TfidfVectorizer(max_features=1000)
    
    async def search_recipes(
        self,
        query: Optional[str] = None,
        ingredients: Optional[List[str]] = None,
        cuisine: Optional[str] = None,
        max_time: Optional[int] = None,
        difficulty: Optional[str] = None,
        tags: Optional[List[str]] = None,
        exclude_ingredients: Optional[List[str]] = None,
        dietary_restrictions: Optional[List[str]] = None,
        limit: int = 20
    ) -> List[Dict]:
        """Advanced recipe search with multiple filters"""
        
        # Build base query
        conditions = []
        params = []
        param_count = 0
        
        # Text search
        if query:
            param_count += 1
            conditions.append(f"""
                (LOWER(r.name) LIKE LOWER($%s) 
                 OR LOWER(r.description) LIKE LOWER($%s)
                 OR EXISTS (
                     SELECT 1 FROM UNNEST(r.tags) AS tag 
                     WHERE LOWER(tag) LIKE LOWER($%s)
                 ))
            """ % (param_count, param_count, param_count))
            params.append(f"%{query}%")
        
        # Ingredient search
        if ingredients:
            ingredient_conditions = []
            for ingredient in ingredients:
                param_count += 1
                ingredient_conditions.append(
                    f"r.ingredients_json::text ILIKE $%s" % param_count
                )
                params.append(f"%{ingredient}%")
            
            conditions.append(f"({' OR '.join(ingredient_conditions)})")
        
        # Other filters
        if cuisine:
            param_count += 1
            conditions.append(f"r.cuisine = ${param_count}")
            params.append(cuisine)
        
        if max_time:
            param_count += 1
            conditions.append(f"(r.prep_time_minutes + r.cook_time_minutes) <= ${param_count}")
            params.append(max_time)
        
        if difficulty:
            param_count += 1
            conditions.append(f"r.difficulty = ${param_count}")
            params.append(difficulty)
        
        # Exclude ingredients
        if exclude_ingredients:
            for excluded in exclude_ingredients:
                param_count += 1
                conditions.append(f"r.ingredients_json::text NOT ILIKE ${param_count}")
                params.append(f"%{excluded}%")
        
        # Build and execute query
        where_clause = " AND ".join(conditions) if conditions else "TRUE"
        
        query_sql = f"""
            SELECT r.*, 
                   ur.rating as user_rating,
                   ur.times_made as user_times_made,
                   ur.is_favorite as user_favorite
            FROM recipes r
            LEFT JOIN user_recipes ur ON r.id = ur.recipe_id AND ur.user_id = ${param_count + 1}
            WHERE {where_clause}
            ORDER BY 
                ur.is_favorite DESC NULLS LAST,
                ur.rating DESC NULLS LAST,
                r.times_cooked DESC
            LIMIT ${param_count + 2}
        """
        
        params.extend([self.user_id, limit])
        
        results = await query_database(query_sql, params)
        
        # Apply dietary restriction filtering
        if dietary_restrictions:
            results = await self.filter_by_dietary_restrictions(results, dietary_restrictions)
        
        # Score and rank results
        scored_results = await self.score_search_results(
            results, query, ingredients, tags
        )
        
        return scored_results
    
    async def find_recipes_by_available_ingredients(
        self,
        max_missing: int = 3,
        use_expiring_first: bool = True
    ) -> List[Dict]:
        """Find recipes that can be made with available ingredients"""
        
        # Get current inventory
        inventory = await query_database(
            """
            SELECT item_name, quantity, unit, expiry_date,
                   EXTRACT(day FROM expiry_date - CURRENT_DATE) as days_until_expiry
            FROM inventory
            WHERE user_id = $1 AND quantity > 0
            ORDER BY expiry_date
            """,
            [self.user_id]
        )
        
        # Get all recipes
        all_recipes = await query_database(
            """
            SELECT r.*, array_agg(i.name) as ingredient_names
            FROM recipes r
            LEFT JOIN recipe_ingredients ri ON r.id = ri.recipe_id
            LEFT JOIN ingredients i ON ri.ingredient_id = i.id
            GROUP BY r.id
            """
        )
        
        # Score recipes by ingredient availability
        scored_recipes = []
        
        for recipe in all_recipes:
            ingredients = json.loads(recipe['ingredients_json'])
            
            # Check ingredient availability
            available_count = 0
            missing_ingredients = []
            expiring_ingredients = []
            total_ingredients = len(ingredients)
            
            for ingredient in ingredients:
                found = False
                
                for inv_item in inventory:
                    if self.ingredient_matches(ingredient['name'], inv_item['item_name']):
                        available_count += 1
                        found = True
                        
                        # Track expiring ingredients
                        if use_expiring_first and inv_item['days_until_expiry'] <= 7:
                            expiring_ingredients.append({
                                'name': inv_item['item_name'],
                                'days_left': inv_item['days_until_expiry']
                            })
                        break
                
                if not found and not ingredient.get('optional', False):
                    missing_ingredients.append(ingredient['name'])
            
            # Calculate scores
            missing_count = len(missing_ingredients)
            
            if missing_count <= max_missing:
                availability_score = available_count / total_ingredients if total_ingredients > 0 else 0
                expiry_score = len(expiring_ingredients) * 0.2  # Bonus for using expiring items
                
                scored_recipes.append({
                    'recipe': dict(recipe),
                    'availability_score': availability_score,
                    'expiry_score': expiry_score,
                    'total_score': availability_score + expiry_score,
                    'missing_ingredients': missing_ingredients,
                    'expiring_ingredients': expiring_ingredients,
                    'missing_count': missing_count
                })
        
        # Sort by score
        scored_recipes.sort(key=lambda x: x['total_score'], reverse=True)
        
        return scored_recipes[:20]
    
    def ingredient_matches(self, recipe_ingredient: str, inventory_item: str) -> bool:
        """Check if inventory item matches recipe ingredient"""
        
        recipe_lower = recipe_ingredient.lower()
        inventory_lower = inventory_item.lower()
        
        # Exact match
        if recipe_lower == inventory_lower:
            return True
        
        # Partial match
        if recipe_lower in inventory_lower or inventory_lower in recipe_lower:
            return True
        
        # Common variations
        variations = {
            'tomato': ['tomatoes', 'tomato'],
            'onion': ['onions', 'onion'],
            'pepper': ['peppers', 'bell pepper', 'capsicum'],
            'chili': ['chilli', 'chile', 'green chili'],
            'yogurt': ['yoghurt', 'curd', 'dahi']
        }
        
        for base, variants in variations.items():
            if recipe_lower in variants and inventory_lower in variants:
                return True
        
        return False
```

### Recipe Scaling and Conversion

```python
# recipe_management/recipe_scaling.py
from fractions import Fraction
from typing import Dict, List, Tuple

class RecipeScaler:
    def __init__(self):
        self.volume_conversions = {
            'teaspoon': 1,
            'tablespoon': 3,  # 3 teaspoons
            'cup': 48,        # 48 teaspoons
            'pint': 96,       # 2 cups
            'quart': 192,     # 4 cups
            'gallon': 768,    # 16 cups
            'milliliter': 0.202884,  # ~1/5 teaspoon
            'liter': 202.884  # ~42 teaspoons
        }
        
        self.weight_conversions = {
            'gram': 1,
            'kilogram': 1000,
            'ounce': 28.35,
            'pound': 453.592
        }
    
    async def scale_recipe(
        self,
        recipe_id: str,
        target_servings: int = None,
        scale_factor: float = None
    ) -> Dict:
        """Scale recipe ingredients for different serving sizes"""
        
        # Get recipe
        recipe = await query_database(
            "SELECT * FROM recipes WHERE id = $1",
            [recipe_id]
        )
        
        if not recipe:
            raise ValueError("Recipe not found")
        
        recipe_data = recipe[0]
        original_servings = recipe_data['servings_per_recipe']
        
        # Calculate scale factor
        if target_servings:
            scale_factor = target_servings / original_servings
        elif not scale_factor:
            raise ValueError("Either target_servings or scale_factor must be provided")
        
        # Scale ingredients
        original_ingredients = json.loads(recipe_data['ingredients_json'])
        scaled_ingredients = []
        
        for ingredient in original_ingredients:
            scaled = ingredient.copy()
            
            if 'quantity' in scaled and scaled['quantity'] > 0:
                # Scale quantity
                original_qty = scaled['quantity']
                scaled_qty = original_qty * scale_factor
                
                # Format nicely
                scaled['quantity'] = self.format_quantity(scaled_qty, scaled.get('unit', ''))
                scaled['display_quantity'] = self.format_display_quantity(
                    scaled_qty,
                    scaled.get('unit', '')
                )
            
            scaled_ingredients.append(scaled)
        
        # Scale cooking times (slightly)
        time_scale = 1 + (scale_factor - 1) * 0.1  # 10% adjustment per doubling
        
        return {
            'original_servings': original_servings,
            'target_servings': int(original_servings * scale_factor),
            'scale_factor': scale_factor,
            'scaled_ingredients': scaled_ingredients,
            'adjusted_cook_time': int(recipe_data['cook_time_minutes'] * time_scale) if recipe_data['cook_time_minutes'] else None,
            'notes': self.generate_scaling_notes(scale_factor)
        }
    
    def format_quantity(self, quantity: float, unit: str) -> float:
        """Format quantity to appropriate precision"""
        
        # For small quantities, use fractions
        if quantity < 1 and unit in ['cup', 'tablespoon', 'teaspoon']:
            return float(Fraction(quantity).limit_denominator(8))
        
        # For counts, round to nearest 0.5
        if unit in ['item', 'piece', 'clove']:
            return round(quantity * 2) / 2
        
        # Otherwise, round to 2 decimal places
        return round(quantity, 2)
    
    def format_display_quantity(self, quantity: float, unit: str) -> str:
        """Format quantity for display with fractions"""
        
        if quantity < 1 and unit in ['cup', 'tablespoon', 'teaspoon']:
            frac = Fraction(quantity).limit_denominator(8)
            return str(frac)
        
        # Handle mixed numbers
        if quantity > 1 and quantity != int(quantity):
            whole = int(quantity)
            fraction = quantity - whole
            
            if fraction > 0.1:
                frac = Fraction(fraction).limit_denominator(8)
                return f"{whole} {frac}"
        
        # Clean whole numbers
        if quantity == int(quantity):
            return str(int(quantity))
        
        return f"{quantity:.1f}"
    
    def generate_scaling_notes(self, scale_factor: float) -> List[str]:
        """Generate helpful notes for scaled recipes"""
        
        notes = []
        
        if scale_factor > 2:
            notes.append("For large batches, cooking time may need to be increased slightly")
            notes.append("Consider cooking in multiple batches for even results")
        
        if scale_factor < 0.5:
            notes.append("Cooking time may be shorter for smaller portions")
            notes.append("Watch carefully to avoid overcooking")
        
        if scale_factor != int(scale_factor):
            notes.append("Some measurements have been rounded for practicality")
        
        return notes
    
    async def convert_units(
        self,
        quantity: float,
        from_unit: str,
        to_unit: str
    ) -> Tuple[float, str]:
        """Convert between measurement units"""
        
        from_unit = self.standardize_unit(from_unit)
        to_unit = self.standardize_unit(to_unit)
        
        # Same unit
        if from_unit == to_unit:
            return quantity, to_unit
        
        # Volume conversions
        if from_unit in self.volume_conversions and to_unit in self.volume_conversions:
            # Convert to teaspoons first
            teaspoons = quantity * self.volume_conversions[from_unit]
            # Then to target unit
            result = teaspoons / self.volume_conversions[to_unit]
            return round(result, 2), to_unit
        
        # Weight conversions
        if from_unit in self.weight_conversions and to_unit in self.weight_conversions:
            # Convert to grams first
            grams = quantity * self.weight_conversions[from_unit]
            # Then to target unit
            result = grams / self.weight_conversions[to_unit]
            return round(result, 2), to_unit
        
        # Cannot convert between volume and weight without density
        raise ValueError(f"Cannot convert between {from_unit} and {to_unit}")
```

### Nutritional Analysis

```python
# recipe_management/nutrition_analyzer.py
class RecipeNutritionAnalyzer:
    def __init__(self):
        # Basic nutrition database (per 100g)
        self.nutrition_db = {
            'paneer': {'calories': 265, 'protein': 18.3, 'carbs': 1.2, 'fat': 20.8},
            'rice': {'calories': 130, 'protein': 2.7, 'carbs': 28.2, 'fat': 0.3},
            'tomato': {'calories': 18, 'protein': 0.9, 'carbs': 3.9, 'fat': 0.2},
            'onion': {'calories': 40, 'protein': 1.1, 'carbs': 9.3, 'fat': 0.1},
            'oil': {'calories': 884, 'protein': 0, 'carbs': 0, 'fat': 100},
            'milk': {'calories': 42, 'protein': 3.4, 'carbs': 5, 'fat': 1},
            'flour': {'calories': 364, 'protein': 10.3, 'carbs': 76.3, 'fat': 1}
        }
    
    async def calculate_recipe_nutrition(
        self,
        ingredients: List[Dict],
        servings: int = 1
    ) -> Dict[str, float]:
        """Calculate nutritional information for recipe"""
        
        total_nutrition = {
            'calories': 0,
            'protein': 0,
            'carbs': 0,
            'fat': 0,
            'fiber': 0,
            'sugar': 0,
            'sodium': 0
        }
        
        for ingredient in ingredients:
            # Get nutrition data
            nutrition = await self.get_ingredient_nutrition(
                ingredient['name'],
                ingredient['quantity'],
                ingredient['unit']
            )
            
            # Add to totals
            for nutrient, value in nutrition.items():
                total_nutrition[nutrient] += value
        
        # Calculate per serving
        per_serving = {
            nutrient: round(value / servings, 1)
            for nutrient, value in total_nutrition.items()
        }
        
        # Add calculated values
        per_serving['calories_from_fat'] = round(per_serving['fat'] * 9, 1)
        per_serving['calories_from_protein'] = round(per_serving['protein'] * 4, 1)
        per_serving['calories_from_carbs'] = round(per_serving['carbs'] * 4, 1)
        
        return per_serving
    
    async def get_ingredient_nutrition(
        self,
        ingredient_name: str,
        quantity: float,
        unit: str
    ) -> Dict[str, float]:
        """Get nutritional data for specific ingredient amount"""
        
        # Extract base ingredient
        base_ingredient = self.extract_base_ingredient(ingredient_name)
        
        # Check local database
        if base_ingredient in self.nutrition_db:
            base_nutrition = self.nutrition_db[base_ingredient]
        else:
            # Try to fetch from external API or use estimates
            base_nutrition = await self.fetch_nutrition_data(base_ingredient)
        
        # Convert quantity to grams
        grams = await self.convert_to_grams(quantity, unit, base_ingredient)
        
        # Calculate nutrition for actual quantity
        factor = grams / 100  # Nutrition data is per 100g
        
        return {
            nutrient: value * factor
            for nutrient, value in base_nutrition.items()
        }
    
    async def analyze_recipe_healthiness(self, recipe_id: str) -> Dict:
        """Analyze how healthy a recipe is"""
        
        recipe = await get_recipe(recipe_id)
        nutrition = json.loads(recipe['nutrition_json'])
        
        # Calculate health scores
        scores = {
            'calorie_density': self.calculate_calorie_density_score(nutrition),
            'macronutrient_balance': self.calculate_macro_balance_score(nutrition),
            'sodium_level': self.calculate_sodium_score(nutrition),
            'fiber_content': self.calculate_fiber_score(nutrition),
            'sugar_content': self.calculate_sugar_score(nutrition)
        }
        
        # Overall health score
        overall_score = sum(scores.values()) / len(scores)
        
        # Generate recommendations
        recommendations = self.generate_health_recommendations(scores, nutrition)
        
        return {
            'overall_score': round(overall_score, 1),
            'scores': scores,
            'recommendations': recommendations,
            'health_rating': self.get_health_rating(overall_score)
        }
```

### Recipe Collections and Meal Planning

```python
# recipe_management/collections.py
class RecipeCollections:
    def __init__(self, user_id: str):
        self.user_id = user_id
    
    async def create_collection(
        self,
        name: str,
        description: Optional[str] = None,
        tags: Optional[List[str]] = None
    ) -> str:
        """Create a new recipe collection"""
        
        collection_id = str(uuid.uuid4())
        
        await execute_query(
            """
            INSERT INTO recipe_collections (id, user_id, name, description, tags)
            VALUES ($1, $2, $3, $4, $5)
            """,
            [collection_id, self.user_id, name, description, tags]
        )
        
        return collection_id
    
    async def generate_weekly_menu(
        self,
        preferences: Dict,
        budget: Optional[float] = None,
        use_inventory: bool = True
    ) -> Dict:
        """Generate a balanced weekly menu"""
        
        # Get user dietary preferences
        dietary_restrictions = preferences.get('dietary_restrictions', [])
        preferred_cuisines = preferences.get('cuisines', [])
        
        # Initialize weekly menu
        weekly_menu = {}
        used_recipes = set()
        
        for day in ['monday', 'tuesday', 'wednesday', 'thursday', 'friday', 'saturday', 'sunday']:
            daily_meals = {}
            
            for meal_type in ['breakfast', 'lunch', 'dinner']:
                # Get meal-specific preferences
                meal_prefs = self.get_meal_preferences(meal_type, day, preferences)
                
                # Find suitable recipe
                recipe = await self.select_recipe_for_meal(
                    meal_type=meal_type,
                    excluded_recipes=used_recipes,
                    dietary_restrictions=dietary_restrictions,
                    cuisine_preferences=preferred_cuisines,
                    meal_preferences=meal_prefs,
                    use_inventory=use_inventory
                )
                
                if recipe:
                    daily_meals[meal_type] = {
                        'recipe_id': recipe['id'],
                        'recipe_name': recipe['name'],
                        'prep_time': recipe['prep_time_minutes'],
                        'nutrition': recipe['nutrition_json']
                    }
                    used_recipes.add(recipe['id'])
            
            weekly_menu[day] = daily_meals
        
        # Calculate weekly statistics
        stats = await self.calculate_menu_statistics(weekly_menu)
        
        # Optimize for budget if specified
        if budget:
            weekly_menu = await self.optimize_menu_for_budget(weekly_menu, budget)
        
        return {
            'menu': weekly_menu,
            'statistics': stats,
            'estimated_cost': await self.estimate_menu_cost(weekly_menu),
            'shopping_list': await self.generate_menu_shopping_list(weekly_menu)
        }
```

## Recipe Sharing and Rating

```python
# recipe_management/sharing.py
class RecipeSharing:
    async def rate_recipe(
        self,
        user_id: str,
        recipe_id: str,
        rating: int,
        notes: Optional[str] = None
    ):
        """Rate a recipe after cooking"""
        
        await execute_query(
            """
            INSERT INTO user_recipes (user_id, recipe_id, rating, notes, last_made)
            VALUES ($1, $2, $3, $4, CURRENT_DATE)
            ON CONFLICT (user_id, recipe_id) 
            DO UPDATE SET 
                rating = $3,
                notes = $4,
                last_made = CURRENT_DATE,
                times_made = user_recipes.times_made + 1
            """,
            [user_id, recipe_id, rating, notes]
        )
        
        # Update recipe statistics
        await execute_query(
            """
            UPDATE recipes 
            SET times_cooked = times_cooked + 1,
                last_cooked = CURRENT_DATE
            WHERE id = $1
            """,
            [recipe_id]
        )
    
    async def share_recipe_modifications(
        self,
        user_id: str,
        recipe_id: str,
        modifications: Dict
    ):
        """Share recipe modifications with the system"""
        
        await execute_query(
            """
            UPDATE user_recipes 
            SET modifications_json = $1
            WHERE user_id = $2 AND recipe_id = $3
            """,
            [json.dumps(modifications), user_id, recipe_id]
        )
```
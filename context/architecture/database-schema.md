# ULTRON Database Schema

## Overview
ULTRON uses PostgreSQL 15+ as the primary data store with JSONB columns for flexibility and row-level security for multi-tenant isolation. The schema is designed for extensibility while maintaining referential integrity.

## Database Configuration

### Connection Details
```
Host: localhost
Port: 5432
Database: ultron
Connection String: postgresql://ultron_user:password@localhost:5432/ultron
```

### Performance Settings
```sql
-- postgresql.conf optimizations
shared_buffers = 4GB
effective_cache_size = 12GB
maintenance_work_mem = 1GB
checkpoint_completion_target = 0.9
wal_buffers = 16MB
default_statistics_target = 100
random_page_cost = 1.1
effective_io_concurrency = 200
work_mem = 10MB
min_wal_size = 1GB
max_wal_size = 4GB
```

## Core Tables

### users
Primary user account table with authentication and preferences.

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(20) NOT NULL DEFAULT 'user' CHECK (role IN ('user', 'admin')),
    preferences_json JSONB DEFAULT '{}',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    last_login TIMESTAMP WITH TIME ZONE,
    is_active BOOLEAN DEFAULT true,
    mfa_secret VARCHAR(255),
    device_fingerprints JSONB DEFAULT '[]'
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_users_active ON users(is_active) WHERE is_active = true;
```

**preferences_json structure:**
```json
{
    "timezone": "Europe/Stockholm",
    "language": "en",
    "theme": "dark",
    "notifications": {
        "meal_planning": true,
        "expense_alerts": true,
        "calendar_reminders": true,
        "inventory_expiry": true
    },
    "dietary_restrictions": ["vegetarian"],
    "meal_preferences": {
        "breakfast_time": "08:00",
        "lunch_time": "12:30",
        "dinner_time": "18:30",
        "cuisines": ["indian", "italian", "mexican"]
    }
}
```

### inventory
Food inventory tracking with expiry dates and meal planning context.

```sql
CREATE TABLE inventory (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    item_name VARCHAR(255) NOT NULL,
    quantity DECIMAL(10,2) NOT NULL,
    unit VARCHAR(20) NOT NULL,
    expiry_date DATE,
    category VARCHAR(50) NOT NULL,
    context_json JSONB DEFAULT '{}',
    description TEXT,
    barcode VARCHAR(50),
    purchase_date DATE DEFAULT CURRENT_DATE,
    purchase_price DECIMAL(10,2),
    location VARCHAR(100) DEFAULT 'pantry',
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT positive_quantity CHECK (quantity >= 0)
);

CREATE INDEX idx_inventory_user ON inventory(user_id);
CREATE INDEX idx_inventory_expiry ON inventory(expiry_date) WHERE expiry_date IS NOT NULL;
CREATE INDEX idx_inventory_category ON inventory(user_id, category);
CREATE INDEX idx_inventory_name ON inventory(user_id, lower(item_name));
```

**context_json structure:**
```json
{
    "planned_recipes": ["65f3a", "82b1c"],
    "purchase_reason": "weekly_meal_plan",
    "discount_percentage": 25,
    "store": "Lidl",
    "batch_id": "2024-01-15-shopping",
    "notes": "Buy extra for meal prep"
}
```

### non_food_inventory
Non-food items tracking for household management.

```sql
CREATE TABLE non_food_inventory (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    item_name VARCHAR(255) NOT NULL,
    category VARCHAR(50) NOT NULL,
    purchase_date DATE DEFAULT CURRENT_DATE,
    warranty_info JSONB DEFAULT '{}',
    context_json JSONB DEFAULT '{}',
    description TEXT,
    location VARCHAR(100),
    serial_number VARCHAR(100),
    model_number VARCHAR(100),
    manufacturer VARCHAR(100),
    purchase_price DECIMAL(10,2),
    current_value DECIMAL(10,2),
    quantity INTEGER DEFAULT 1,
    image_path VARCHAR(500),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_non_food_user ON non_food_inventory(user_id);
CREATE INDEX idx_non_food_category ON non_food_inventory(user_id, category);
CREATE INDEX idx_non_food_warranty ON non_food_inventory(user_id, (warranty_info->>'end_date'));
```

**warranty_info structure:**
```json
{
    "start_date": "2024-01-15",
    "end_date": "2025-01-15",
    "type": "manufacturer",
    "coverage": "full replacement",
    "contact": "support@company.com",
    "registration_number": "WR123456"
}
```

### recipes
Recipe database with nutrition information and cooking history.

**Design Note**: We use a hybrid approach:
- **JSON columns** (`ingredients_json`, `instructions_json`) for flexible, denormalized recipe data that's easy to work with
- **Normalized tables** (`recipe_ingredients`, `ingredients`) for efficient searching and ingredient management
- This allows both quick recipe retrieval and powerful ingredient-based queries

```sql
CREATE TABLE recipes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    cuisine VARCHAR(50),
    ingredients_json JSONB NOT NULL,
    instructions_json JSONB NOT NULL,
    nutrition_json JSONB DEFAULT '{}',
    calories_per_serving INTEGER,
    servings_per_recipe INTEGER DEFAULT 4,
    prep_time_minutes INTEGER,
    cook_time_minutes INTEGER,
    total_time_minutes INTEGER GENERATED ALWAYS AS (prep_time_minutes + cook_time_minutes) STORED,
    difficulty VARCHAR(20) CHECK (difficulty IN ('easy', 'medium', 'hard')),
    tags TEXT[],
    source_url VARCHAR(500),
    image_url VARCHAR(500),
    last_cooked DATE,
    times_cooked INTEGER DEFAULT 0,
    description TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_recipes_name ON recipes(lower(name));
CREATE INDEX idx_recipes_cuisine ON recipes(cuisine);
CREATE INDEX idx_recipes_tags ON recipes USING gin(tags);
CREATE INDEX idx_recipes_calories ON recipes(calories_per_serving);
```

**ingredients_json structure:**
```json
[
    {
        "name": "paneer",
        "quantity": 200,
        "unit": "grams",
        "category": "dairy",
        "optional": false,
        "substitutes": ["tofu", "halloumi"]
    },
    {
        "name": "tomatoes",
        "quantity": 3,
        "unit": "medium",
        "category": "vegetable",
        "optional": false,
        "preparation": "finely chopped"
    }
]
```

**instructions_json structure:**
```json
[
    {
        "step": 1,
        "instruction": "Heat oil in a pan",
        "time_minutes": 2,
        "tips": "Use medium heat to avoid burning"
    },
    {
        "step": 2,
        "instruction": "Add cumin seeds and let them splutter",
        "time_minutes": 1,
        "temperature": "medium"
    }
]
```

### meal_plans
Weekly meal planning with planned vs executed tracking.

```sql
CREATE TABLE meal_plans (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    week_start DATE NOT NULL,
    planned_meals_json JSONB NOT NULL DEFAULT '{}',
    executed_meals_json JSONB DEFAULT '{}',
    status VARCHAR(20) DEFAULT 'planned' CHECK (status IN ('planned', 'in_progress', 'completed')),
    notes TEXT,
    grocery_list_generated BOOLEAN DEFAULT false,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(user_id, week_start)
);

CREATE INDEX idx_meal_plans_user_week ON meal_plans(user_id, week_start);
CREATE INDEX idx_meal_plans_status ON meal_plans(status) WHERE status != 'completed';
```

**planned_meals_json & executed_meals_json structure:**
```json
{
    "monday": {
        "breakfast": {
            "type": "fruits",
            "items": ["apple", "banana"],
            "calories": 150
        },
        "lunch": {
            "recipe_id": "uuid-here",
            "recipe_name": "Paneer Burjee",
            "servings": 1,
            "calories": 450,
            "prep_batch": "sunday_meal_prep"
        },
        "dinner": {
            "recipe_id": "uuid-here",
            "recipe_name": "Pasta Marinara",
            "servings": 1,
            "calories": 520
        },
        "total_calories": 1120
    },
    "tuesday": { ... }
}
```

### expenses
Expense tracking with receipt storage and categorization.

```sql
CREATE TABLE expenses (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    amount DECIMAL(10,2) NOT NULL,
    category VARCHAR(50) NOT NULL,
    vendor VARCHAR(255),
    date DATE NOT NULL DEFAULT CURRENT_DATE,
    receipt_path VARCHAR(500),
    items_json JSONB DEFAULT '[]',
    description TEXT,
    payment_method VARCHAR(50),
    is_recurring BOOLEAN DEFAULT false,
    recurring_frequency VARCHAR(20),
    tags TEXT[],
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT positive_amount CHECK (amount > 0)
);

CREATE INDEX idx_expenses_user_date ON expenses(user_id, date DESC);
CREATE INDEX idx_expenses_category ON expenses(user_id, category);
CREATE INDEX idx_expenses_vendor ON expenses(user_id, lower(vendor));
CREATE INDEX idx_expenses_recurring ON expenses(user_id, is_recurring) WHERE is_recurring = true;
```

**items_json structure:**
```json
[
    {
        "name": "Milk 1L",
        "quantity": 2,
        "unit_price": 12.50,
        "total_price": 25.00,
        "category": "dairy",
        "discount": 5.00
    },
    {
        "name": "Bread",
        "quantity": 1,
        "unit_price": 18.90,
        "total_price": 18.90,
        "category": "bakery"
    }
]
```

### calendar_events
Private calendar implementation with reminders and rescheduling.

```sql
CREATE TABLE calendar_events (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    title VARCHAR(255) NOT NULL,
    date_start DATE NOT NULL,
    time_start TIME,
    date_end DATE,
    time_end TIME,
    type VARCHAR(50) NOT NULL,
    completed BOOLEAN DEFAULT false,
    skipped BOOLEAN DEFAULT false,
    skip_reason TEXT,
    rescheduled_to TIMESTAMP WITH TIME ZONE,
    notes TEXT,
    reminder_minutes INTEGER[],
    location VARCHAR(255),
    recurrence_rule VARCHAR(255),
    recurrence_end DATE,
    parent_event_id UUID REFERENCES calendar_events(id),
    metadata_json JSONB DEFAULT '{}',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT valid_dates CHECK (date_end IS NULL OR date_end >= date_start)
);

CREATE INDEX idx_calendar_user_date ON calendar_events(user_id, date_start);
CREATE INDEX idx_calendar_type ON calendar_events(user_id, type);
CREATE INDEX idx_calendar_completed ON calendar_events(user_id, completed) WHERE completed = false;
CREATE INDEX idx_calendar_reminder ON calendar_events(date_start, time_start) WHERE reminder_minutes IS NOT NULL;
```

### documents
Document storage metadata for receipts, PDFs, and images.

```sql
CREATE TABLE documents (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    type VARCHAR(50) NOT NULL,
    path VARCHAR(500) NOT NULL,
    original_filename VARCHAR(255),
    file_size_bytes BIGINT,
    mime_type VARCHAR(100),
    metadata_json JSONB DEFAULT '{}',
    ocr_text TEXT,
    ocr_processed BOOLEAN DEFAULT false,
    hash_sha256 VARCHAR(64),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_documents_user_type ON documents(user_id, type);
CREATE INDEX idx_documents_hash ON documents(hash_sha256);
CREATE INDEX idx_documents_ocr ON documents(user_id, ocr_processed) WHERE ocr_processed = false;
```

### conversations
Chat history with embeddings for context retrieval.

```sql
CREATE TABLE conversations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    session_id UUID NOT NULL,
    messages_json JSONB NOT NULL,
    embeddings VECTOR(768)[],
    tokens_used INTEGER,
    model_name VARCHAR(50),
    summary TEXT,
    topics TEXT[],
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_conversations_user_session ON conversations(user_id, session_id);
CREATE INDEX idx_conversations_created ON conversations(user_id, created_at DESC);
CREATE INDEX idx_conversations_topics ON conversations USING gin(topics);
-- Requires pgvector extension for embeddings
CREATE INDEX idx_conversations_embeddings ON conversations USING ivfflat (embeddings vector_cosine_ops);
```

**messages_json structure:**
```json
[
    {
        "role": "user",
        "content": "Plan meals for next week",
        "timestamp": "2024-01-15T10:30:00Z"
    },
    {
        "role": "assistant",
        "content": "I'll help you plan meals for next week...",
        "timestamp": "2024-01-15T10:30:05Z",
        "tools_used": ["meal_planner", "recipe_search"]
    }
]
```

### secure_credentials
Encrypted credential storage for external services.

```sql
CREATE TABLE secure_credentials (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    service_name VARCHAR(100) NOT NULL,
    encrypted_data TEXT NOT NULL,
    salt VARCHAR(32) NOT NULL,
    iv VARCHAR(32) NOT NULL,
    auth_tag VARCHAR(32) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    last_used TIMESTAMP WITH TIME ZONE,
    expires_at TIMESTAMP WITH TIME ZONE,
    metadata_json JSONB DEFAULT '{}',
    UNIQUE(user_id, service_name)
);

CREATE INDEX idx_credentials_user_service ON secure_credentials(user_id, service_name);
CREATE INDEX idx_credentials_expires ON secure_credentials(expires_at) WHERE expires_at IS NOT NULL;
```

## Linking Tables

### user_recipes
User-specific recipe ratings and notes.

```sql
CREATE TABLE user_recipes (
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    recipe_id UUID NOT NULL REFERENCES recipes(id) ON DELETE CASCADE,
    rating INTEGER CHECK (rating >= 1 AND rating <= 5),
    last_made DATE,
    times_made INTEGER DEFAULT 0,
    notes TEXT,
    is_favorite BOOLEAN DEFAULT false,
    modifications_json JSONB DEFAULT '{}',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (user_id, recipe_id)
);

CREATE INDEX idx_user_recipes_rating ON user_recipes(user_id, rating DESC);
CREATE INDEX idx_user_recipes_favorite ON user_recipes(user_id, is_favorite) WHERE is_favorite = true;
```

### recipe_ingredients
Normalized ingredient list for recipe search.

```sql
CREATE TABLE ingredients (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(100) UNIQUE NOT NULL,
    category VARCHAR(50),
    common_unit VARCHAR(20),
    calories_per_100g INTEGER,
    protein_per_100g DECIMAL(5,2),
    carbs_per_100g DECIMAL(5,2),
    fat_per_100g DECIMAL(5,2)
);

CREATE TABLE recipe_ingredients (
    recipe_id UUID NOT NULL REFERENCES recipes(id) ON DELETE CASCADE,
    ingredient_id UUID NOT NULL REFERENCES ingredients(id),
    quantity DECIMAL(10,2) NOT NULL,
    unit VARCHAR(20) NOT NULL,
    notes TEXT,
    is_optional BOOLEAN DEFAULT false,
    PRIMARY KEY (recipe_id, ingredient_id)
);

CREATE INDEX idx_recipe_ingredients_ingredient ON recipe_ingredients(ingredient_id);
```

## Views and Functions

### Active User Sessions View
```sql
CREATE VIEW active_sessions AS
SELECT 
    u.id,
    u.username,
    u.last_login,
    COUNT(DISTINCT c.session_id) as active_sessions,
    MAX(c.created_at) as last_activity
FROM users u
LEFT JOIN conversations c ON u.id = c.user_id
    AND c.created_at > CURRENT_TIMESTAMP - INTERVAL '24 hours'
GROUP BY u.id, u.username, u.last_login;
```

### Weekly Calorie Summary Function
```sql
CREATE OR REPLACE FUNCTION get_weekly_calories(
    p_user_id UUID,
    p_week_start DATE
) RETURNS TABLE (
    day_of_week TEXT,
    planned_calories INTEGER,
    executed_calories INTEGER,
    difference INTEGER
) AS $$
BEGIN
    RETURN QUERY
    WITH week_days AS (
        SELECT generate_series(p_week_start, p_week_start + INTERVAL '6 days', '1 day'::interval)::date as day
    )
    SELECT 
        to_char(wd.day, 'Day') as day_of_week,
        COALESCE(
            (mp.planned_meals_json->to_char(wd.day, 'day')->>'total_calories')::INTEGER,
            0
        ) as planned_calories,
        COALESCE(
            (mp.executed_meals_json->to_char(wd.day, 'day')->>'total_calories')::INTEGER,
            0
        ) as executed_calories,
        COALESCE(
            (mp.executed_meals_json->to_char(wd.day, 'day')->>'total_calories')::INTEGER,
            0
        ) - COALESCE(
            (mp.planned_meals_json->to_char(wd.day, 'day')->>'total_calories')::INTEGER,
            0
        ) as difference
    FROM week_days wd
    LEFT JOIN meal_plans mp ON mp.user_id = p_user_id 
        AND mp.week_start = p_week_start;
END;
$$ LANGUAGE plpgsql;
```

## Security Configuration

### Row Level Security
```sql
-- Enable RLS on all tables
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
ALTER TABLE inventory ENABLE ROW LEVEL SECURITY;
-- ... (enable for all tables)

-- User can only see their own data
CREATE POLICY users_own_data ON users
    FOR ALL TO ultron_app
    USING (id = current_setting('app.current_user_id')::UUID);

CREATE POLICY inventory_own_data ON inventory
    FOR ALL TO ultron_app
    USING (user_id = current_setting('app.current_user_id')::UUID);
```

### Audit Triggers
```sql
CREATE TABLE audit_log (
    id BIGSERIAL PRIMARY KEY,
    table_name VARCHAR(50) NOT NULL,
    operation VARCHAR(10) NOT NULL,
    user_id UUID,
    changed_data JSONB,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

CREATE OR REPLACE FUNCTION audit_trigger_function()
RETURNS trigger AS $$
BEGIN
    INSERT INTO audit_log (table_name, operation, user_id, changed_data)
    VALUES (
        TG_TABLE_NAME,
        TG_OP,
        current_setting('app.current_user_id', true)::UUID,
        to_jsonb(NEW)
    );
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Apply to sensitive tables
CREATE TRIGGER audit_expenses 
    AFTER INSERT OR UPDATE OR DELETE ON expenses
    FOR EACH ROW EXECUTE FUNCTION audit_trigger_function();
```

## Backup and Maintenance

### Backup Script
```bash
#!/bin/bash
# Daily backup at 3:30 AM via cron

BACKUP_DIR="/backups/postgres"
DATE=$(date +%Y%m%d_%H%M%S)
DB_NAME="ultron"

# Full backup with compression
pg_dump -Fc -d $DB_NAME > "$BACKUP_DIR/ultron_$DATE.dump"

# Keep only last 30 days
find $BACKUP_DIR -name "ultron_*.dump" -mtime +30 -delete

# Encrypt backup
gpg --encrypt --recipient ultron@example.com "$BACKUP_DIR/ultron_$DATE.dump"
rm "$BACKUP_DIR/ultron_$DATE.dump"
```

### Maintenance Tasks
```sql
-- Weekly VACUUM and ANALYZE
VACUUM ANALYZE users, inventory, recipes, meal_plans, expenses, calendar_events;

-- Monthly REINDEX
REINDEX DATABASE ultron;

-- Quarterly full VACUUM
VACUUM FULL;
```
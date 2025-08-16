# ULTRON Calendar Sync Feature

## Overview

The calendar sync feature provides a privacy-focused calendar management system that operates entirely locally without dependency on external calendar services like Google Calendar. It includes intelligent scheduling, conflict detection, reminder management, and integration with other ULTRON features.

## Calendar Event Management

### Event Creation and Scheduling

```python
# calendar_sync/event_manager.py
from datetime import datetime, timedelta
from typing import Dict, List, Optional
import pytz

class CalendarEventManager:
    def __init__(self, user_id: str):
        self.user_id = user_id
        self.timezone = pytz.timezone('Europe/Stockholm')
    
    async def create_event(
        self,
        title: str,
        date_start: str,
        time_start: Optional[str] = None,
        date_end: Optional[str] = None,
        time_end: Optional[str] = None,
        event_type: str = 'general',
        recurrence_rule: Optional[str] = None,
        reminder_minutes: Optional[List[int]] = None,
        location: Optional[str] = None,
        notes: Optional[str] = None,
        metadata: Optional[Dict] = None
    ) -> str:
        """Create a new calendar event with conflict checking"""
        
        # Validate and parse dates
        start_datetime = self.parse_datetime(date_start, time_start)
        end_datetime = self.parse_datetime(date_end or date_start, time_end) if time_end else None
        
        # Check for conflicts
        conflicts = await self.check_conflicts(start_datetime, end_datetime)
        if conflicts:
            raise ValueError(f"Event conflicts with: {conflicts[0]['title']}")
        
        # Generate event ID
        event_id = str(uuid.uuid4())
        
        # Default reminders based on event type
        if reminder_minutes is None:
            reminder_minutes = self.get_default_reminders(event_type)
        
        # Create event
        await execute_query(
            """
            INSERT INTO calendar_events (
                id, user_id, title, date_start, time_start,
                date_end, time_end, type, recurrence_rule,
                reminder_minutes, location, notes, metadata_json
            ) VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13)
            """,
            [
                event_id, self.user_id, title, date_start, time_start,
                date_end, time_end, event_type, recurrence_rule,
                reminder_minutes, location, notes, json.dumps(metadata or {})
            ]
        )
        
        # Schedule reminders
        if reminder_minutes:
            await self.schedule_reminders(event_id, start_datetime, reminder_minutes)
        
        # Handle recurring events
        if recurrence_rule:
            await self.create_recurring_instances(event_id, recurrence_rule)
        
        return event_id
    
    async def check_conflicts(
        self,
        start: datetime,
        end: Optional[datetime] = None
    ) -> List[Dict]:
        """Check for scheduling conflicts"""
        
        # If no end time, assume 1 hour duration
        if not end:
            end = start + timedelta(hours=1)
        
        # Query for overlapping events
        conflicts = await query_database(
            """
            SELECT id, title, date_start, time_start, date_end, time_end
            FROM calendar_events
            WHERE user_id = $1
              AND completed = false
              AND skipped = false
              AND (
                -- Event starts during our period
                (date_start = $2 AND time_start >= $3 AND 
                 date_start = $4 AND time_start < $5)
                OR
                -- Event ends during our period
                (date_end = $2 AND time_end > $3 AND 
                 date_end = $4 AND time_end <= $5)
                OR
                -- Event spans our entire period
                (date_start < $2 OR (date_start = $2 AND time_start <= $3))
                AND
                (date_end > $4 OR (date_end = $4 AND time_end >= $5))
              )
            """,
            [
                self.user_id,
                start.date(), start.time(),
                end.date(), end.time()
            ]
        )
        
        return conflicts
    
    def get_default_reminders(self, event_type: str) -> List[int]:
        """Get default reminder times based on event type"""
        defaults = {
            'meal': [30],  # 30 minutes before
            'shopping': [60],  # 1 hour before
            'appointment': [60, 1440],  # 1 hour and 1 day before
            'laundry': [15],  # 15 minutes before
            'exercise': [30],  # 30 minutes before
            'work': [15, 60],  # 15 minutes and 1 hour before
            'general': [15]  # 15 minutes before
        }
        return defaults.get(event_type, [15])
```

### Recurring Events

```python
# calendar_sync/recurrence.py
from dateutil.rrule import rrule, rrulestr
from datetime import datetime, date

class RecurrenceManager:
    def __init__(self):
        self.max_occurrences = 365  # Limit future occurrences
    
    async def create_recurring_instances(
        self,
        parent_event_id: str,
        recurrence_rule: str,
        user_id: str
    ):
        """Create recurring event instances based on RRULE"""
        
        # Get parent event details
        parent = await self.get_event(parent_event_id)
        
        # Parse recurrence rule
        start_date = datetime.combine(
            parent['date_start'],
            parent['time_start'] or datetime.min.time()
        )
        
        try:
            rule = rrulestr(recurrence_rule, dtstart=start_date)
        except Exception as e:
            raise ValueError(f"Invalid recurrence rule: {e}")
        
        # Generate occurrences (skip first as it's the parent)
        occurrences = list(rule)[1:self.max_occurrences + 1]
        
        # Create child events
        for occurrence in occurrences:
            await self.create_child_event(parent, occurrence, parent_event_id)
    
    async def create_child_event(
        self,
        parent: Dict,
        occurrence: datetime,
        parent_id: str
    ):
        """Create a child event from recurring parent"""
        
        # Calculate duration if end time exists
        duration = None
        if parent['time_end']:
            parent_start = datetime.combine(parent['date_start'], parent['time_start'])
            parent_end = datetime.combine(parent['date_end'] or parent['date_start'], parent['time_end'])
            duration = parent_end - parent_start
        
        # Create child event
        child_id = str(uuid.uuid4())
        
        await execute_query(
            """
            INSERT INTO calendar_events (
                id, user_id, title, date_start, time_start,
                date_end, time_end, type, parent_event_id,
                reminder_minutes, location, notes, metadata_json
            ) VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13)
            """,
            [
                child_id,
                parent['user_id'],
                parent['title'],
                occurrence.date(),
                occurrence.time() if parent['time_start'] else None,
                (occurrence + duration).date() if duration else occurrence.date(),
                (occurrence + duration).time() if duration else parent['time_end'],
                parent['type'],
                parent_id,
                parent['reminder_minutes'],
                parent['location'],
                parent['notes'],
                parent['metadata_json']
            ]
        )
    
    def parse_friendly_recurrence(self, text: str) -> str:
        """Convert friendly recurrence text to RRULE"""
        
        patterns = {
            'daily': 'FREQ=DAILY',
            'weekly': 'FREQ=WEEKLY',
            'monthly': 'FREQ=MONTHLY',
            'weekdays': 'FREQ=DAILY;BYDAY=MO,TU,WE,TH,FR',
            'weekends': 'FREQ=DAILY;BYDAY=SA,SU',
            'every monday': 'FREQ=WEEKLY;BYDAY=MO',
            'every tuesday': 'FREQ=WEEKLY;BYDAY=TU',
            'every wednesday': 'FREQ=WEEKLY;BYDAY=WE',
            'every thursday': 'FREQ=WEEKLY;BYDAY=TH',
            'every friday': 'FREQ=WEEKLY;BYDAY=FR',
            'every saturday': 'FREQ=WEEKLY;BYDAY=SA',
            'every sunday': 'FREQ=WEEKLY;BYDAY=SU',
            'biweekly': 'FREQ=WEEKLY;INTERVAL=2',
            'first monday': 'FREQ=MONTHLY;BYDAY=1MO',
            'last friday': 'FREQ=MONTHLY;BYDAY=-1FR'
        }
        
        text_lower = text.lower().strip()
        
        # Direct pattern match
        if text_lower in patterns:
            return patterns[text_lower]
        
        # Parse complex patterns
        if 'every' in text_lower and 'days' in text_lower:
            # "every 3 days"
            import re
            match = re.search(r'every (\d+) days', text_lower)
            if match:
                interval = match.group(1)
                return f'FREQ=DAILY;INTERVAL={interval}'
        
        # Default to weekly if unclear
        return 'FREQ=WEEKLY'
```

### Reminder System

```python
# calendar_sync/reminders.py
from apscheduler.schedulers.asyncio import AsyncIOScheduler
from datetime import datetime, timedelta

class ReminderSystem:
    def __init__(self):
        self.scheduler = AsyncIOScheduler()
        self.scheduler.start()
    
    async def schedule_reminders(
        self,
        event_id: str,
        event_datetime: datetime,
        reminder_minutes: List[int]
    ):
        """Schedule reminders for an event"""
        
        for minutes in reminder_minutes:
            reminder_time = event_datetime - timedelta(minutes=minutes)
            
            # Only schedule if in the future
            if reminder_time > datetime.now():
                job_id = f"reminder_{event_id}_{minutes}"
                
                self.scheduler.add_job(
                    self.send_reminder,
                    'date',
                    run_date=reminder_time,
                    args=[event_id, minutes],
                    id=job_id,
                    replace_existing=True
                )
    
    async def send_reminder(self, event_id: str, minutes_before: int):
        """Send event reminder notification"""
        
        # Get event details
        event = await query_database(
            """
            SELECT user_id, title, date_start, time_start, location, type
            FROM calendar_events
            WHERE id = $1 AND completed = false AND skipped = false
            """,
            [event_id]
        )
        
        if not event:
            return
        
        event_data = event[0]
        
        # Format reminder message
        time_str = event_data['time_start'].strftime('%H:%M') if event_data['time_start'] else 'All day'
        location_str = f" at {event_data['location']}" if event_data['location'] else ""
        
        if minutes_before < 60:
            time_text = f"{minutes_before} minutes"
        elif minutes_before < 1440:
            time_text = f"{minutes_before // 60} hour{'s' if minutes_before > 60 else ''}"
        else:
            time_text = f"{minutes_before // 1440} day{'s' if minutes_before > 1440 else ''}"
        
        # Send notification
        await send_push_notification({
            'user_id': event_data['user_id'],
            'type': 'calendar_reminder',
            'title': f"Reminder: {event_data['title']}",
            'message': f"Starting in {time_text} at {time_str}{location_str}",
            'priority': 'high' if minutes_before <= 30 else 'normal',
            'action_url': f"/calendar/event/{event_id}",
            'metadata': {
                'event_id': event_id,
                'event_type': event_data['type']
            }
        })
        
        # Log reminder sent
        await execute_query(
            """
            INSERT INTO notification_log (user_id, type, event_id, sent_at)
            VALUES ($1, 'calendar_reminder', $2, CURRENT_TIMESTAMP)
            """,
            [event_data['user_id'], event_id]
        )
    
    async def reschedule_event_reminders(self, event_id: str):
        """Reschedule reminders when event is modified"""
        
        # Cancel existing reminders
        existing_jobs = [
            job for job in self.scheduler.get_jobs()
            if job.id.startswith(f"reminder_{event_id}_")
        ]
        
        for job in existing_jobs:
            job.remove()
        
        # Get updated event details
        event = await query_database(
            """
            SELECT date_start, time_start, reminder_minutes
            FROM calendar_events
            WHERE id = $1
            """,
            [event_id]
        )
        
        if event and event[0]['reminder_minutes']:
            event_datetime = datetime.combine(
                event[0]['date_start'],
                event[0]['time_start'] or datetime.min.time()
            )
            
            await self.schedule_reminders(
                event_id,
                event_datetime,
                event[0]['reminder_minutes']
            )
```

### Calendar Views and Queries

```python
# calendar_sync/calendar_views.py
from datetime import datetime, date, timedelta
from typing import Dict, List, Optional

class CalendarViews:
    def __init__(self, user_id: str):
        self.user_id = user_id
    
    async def get_day_view(self, target_date: date) -> Dict[str, Any]:
        """Get all events for a specific day"""
        
        events = await query_database(
            """
            SELECT 
                id, title, time_start, time_end, type,
                completed, skipped, location, notes,
                reminder_minutes, parent_event_id
            FROM calendar_events
            WHERE user_id = $1 AND date_start = $2
            ORDER BY time_start NULLS FIRST, title
            """,
            [self.user_id, target_date]
        )
        
        # Group by time
        all_day_events = []
        timed_events = []
        
        for event in events:
            event_dict = dict(event)
            event_dict['status'] = self.get_event_status(event)
            
            if event['time_start']:
                timed_events.append(event_dict)
            else:
                all_day_events.append(event_dict)
        
        # Add time slots for better visualization
        time_slots = self.generate_time_slots(timed_events)
        
        return {
            'date': target_date.isoformat(),
            'all_day_events': all_day_events,
            'timed_events': timed_events,
            'time_slots': time_slots,
            'statistics': {
                'total_events': len(events),
                'completed': sum(1 for e in events if e['completed']),
                'skipped': sum(1 for e in events if e['skipped']),
                'pending': sum(1 for e in events if not e['completed'] and not e['skipped'])
            }
        }
    
    async def get_week_view(
        self,
        week_start: Optional[date] = None
    ) -> Dict[str, Any]:
        """Get calendar view for a week"""
        
        if not week_start:
            # Default to current week (Monday start)
            today = date.today()
            week_start = today - timedelta(days=today.weekday())
        
        week_end = week_start + timedelta(days=6)
        
        # Get all events for the week
        events = await query_database(
            """
            SELECT 
                id, title, date_start, time_start, time_end,
                type, completed, skipped, location
            FROM calendar_events
            WHERE user_id = $1 
              AND date_start >= $2 
              AND date_start <= $3
            ORDER BY date_start, time_start NULLS FIRST
            """,
            [self.user_id, week_start, week_end]
        )
        
        # Organize by day
        week_data = {}
        for i in range(7):
            current_date = week_start + timedelta(days=i)
            week_data[current_date.strftime('%A').lower()] = {
                'date': current_date,
                'events': []
            }
        
        # Populate events
        for event in events:
            day_name = event['date_start'].strftime('%A').lower()
            week_data[day_name]['events'].append(dict(event))
        
        # Add meal plan integration
        meal_plan = await self.get_week_meal_events(week_start)
        
        return {
            'week_start': week_start,
            'week_end': week_end,
            'days': week_data,
            'meal_plan': meal_plan,
            'summary': self.calculate_week_summary(events)
        }
    
    async def get_month_view(
        self,
        year: int,
        month: int
    ) -> Dict[str, Any]:
        """Get calendar view for a month"""
        
        # Calculate month boundaries
        month_start = date(year, month, 1)
        if month == 12:
            month_end = date(year + 1, 1, 1) - timedelta(days=1)
        else:
            month_end = date(year, month + 1, 1) - timedelta(days=1)
        
        # Get all events for the month
        events = await query_database(
            """
            SELECT 
                date_start, COUNT(*) as event_count,
                SUM(CASE WHEN completed THEN 1 ELSE 0 END) as completed_count,
                array_agg(
                    json_build_object(
                        'id', id,
                        'title', title,
                        'type', type,
                        'time', time_start
                    ) ORDER BY time_start NULLS FIRST
                ) as events
            FROM calendar_events
            WHERE user_id = $1 
              AND date_start >= $2 
              AND date_start <= $3
            GROUP BY date_start
            """,
            [self.user_id, month_start, month_end]
        )
        
        # Create calendar grid
        calendar_grid = self.create_month_grid(year, month, events)
        
        return {
            'year': year,
            'month': month,
            'month_name': month_start.strftime('%B'),
            'calendar_grid': calendar_grid,
            'statistics': self.calculate_month_statistics(events)
        }
    
    def create_month_grid(
        self,
        year: int,
        month: int,
        events: List[Dict]
    ) -> List[List[Dict]]:
        """Create month calendar grid"""
        
        import calendar
        
        # Get month calendar
        cal = calendar.monthcalendar(year, month)
        
        # Create event lookup
        event_lookup = {
            event['date_start']: event
            for event in events
        }
        
        # Build grid
        grid = []
        for week in cal:
            week_data = []
            for day in week:
                if day == 0:
                    week_data.append({'day': None, 'events': []})
                else:
                    day_date = date(year, month, day)
                    day_events = event_lookup.get(day_date, {})
                    
                    week_data.append({
                        'day': day,
                        'date': day_date,
                        'event_count': day_events.get('event_count', 0),
                        'completed_count': day_events.get('completed_count', 0),
                        'events': day_events.get('events', [])[:3],  # Show max 3
                        'has_more': day_events.get('event_count', 0) > 3
                    })
            
            grid.append(week_data)
        
        return grid
```

### Smart Scheduling

```python
# calendar_sync/smart_scheduler.py
class SmartScheduler:
    def __init__(self, user_id: str):
        self.user_id = user_id
    
    async def suggest_time_slot(
        self,
        duration_minutes: int,
        preferred_times: List[str] = None,
        date_range: Tuple[date, date] = None,
        event_type: str = 'general'
    ) -> List[Dict[str, Any]]:
        """Suggest available time slots for an event"""
        
        # Default date range: next 7 days
        if not date_range:
            start_date = date.today()
            end_date = start_date + timedelta(days=7)
        else:
            start_date, end_date = date_range
        
        # Get user preferences
        user_prefs = await self.get_user_scheduling_preferences()
        
        # Get existing events
        existing_events = await self.get_events_in_range(start_date, end_date)
        
        # Generate potential slots
        suggestions = []
        current_date = start_date
        
        while current_date <= end_date:
            # Skip weekends if not preferred
            if current_date.weekday() >= 5 and not user_prefs.get('include_weekends', True):
                current_date += timedelta(days=1)
                continue
            
            # Find available slots for this day
            day_slots = await self.find_day_slots(
                current_date,
                duration_minutes,
                existing_events,
                preferred_times or user_prefs.get('preferred_times', []),
                event_type
            )
            
            suggestions.extend(day_slots)
            current_date += timedelta(days=1)
        
        # Score and sort suggestions
        scored_suggestions = self.score_suggestions(suggestions, user_prefs, event_type)
        
        return scored_suggestions[:10]  # Return top 10 suggestions
    
    async def find_day_slots(
        self,
        target_date: date,
        duration_minutes: int,
        existing_events: List[Dict],
        preferred_times: List[str],
        event_type: str
    ) -> List[Dict]:
        """Find available time slots in a day"""
        
        # Get day's events
        day_events = [
            e for e in existing_events
            if e['date_start'] == target_date and e['time_start'] is not None
        ]
        
        # Sort by start time
        day_events.sort(key=lambda x: x['time_start'])
        
        # Define working hours based on event type
        work_hours = self.get_working_hours(event_type, target_date)
        
        available_slots = []
        current_time = work_hours['start']
        
        for event in day_events:
            event_start = datetime.combine(target_date, event['time_start'])
            
            # Check if there's a gap before this event
            gap_minutes = (event_start - current_time).total_seconds() / 60
            
            if gap_minutes >= duration_minutes:
                available_slots.append({
                    'date': target_date,
                    'start_time': current_time.time(),
                    'end_time': (current_time + timedelta(minutes=duration_minutes)).time(),
                    'duration_minutes': duration_minutes,
                    'conflict_free': True
                })
            
            # Move current time to after this event
            event_end = datetime.combine(
                event['date_end'] or target_date,
                event['time_end'] or (event_start + timedelta(hours=1)).time()
            )
            current_time = max(current_time, event_end)
        
        # Check remaining time until end of work hours
        remaining_minutes = (work_hours['end'] - current_time).total_seconds() / 60
        if remaining_minutes >= duration_minutes:
            available_slots.append({
                'date': target_date,
                'start_time': current_time.time(),
                'end_time': (current_time + timedelta(minutes=duration_minutes)).time(),
                'duration_minutes': duration_minutes,
                'conflict_free': True
            })
        
        return available_slots
    
    def score_suggestions(
        self,
        suggestions: List[Dict],
        user_prefs: Dict,
        event_type: str
    ) -> List[Dict]:
        """Score and rank time slot suggestions"""
        
        for suggestion in suggestions:
            score = 100  # Base score
            
            # Preferred time bonus
            start_hour = suggestion['start_time'].hour
            if event_type == 'meal':
                meal_times = {
                    'breakfast': (7, 9),
                    'lunch': (11, 13),
                    'dinner': (17, 19)
                }
                for meal, (start, end) in meal_times.items():
                    if start <= start_hour < end:
                        score += 20
                        suggestion['meal_type'] = meal
            
            # Weekday preference
            if suggestion['date'].weekday() < 5:
                score += 10
            
            # Near future bonus (sooner is better)
            days_ahead = (suggestion['date'] - date.today()).days
            score -= days_ahead * 2
            
            # Morning preference for productivity
            if event_type in ['work', 'exercise'] and start_hour < 12:
                score += 15
            
            # Evening penalty for high-energy tasks
            if event_type in ['work', 'exercise'] and start_hour > 18:
                score -= 10
            
            suggestion['score'] = score
            suggestion['score_reasons'] = self.explain_score(suggestion, score)
        
        # Sort by score
        suggestions.sort(key=lambda x: x['score'], reverse=True)
        
        return suggestions
```

### Event Completion Tracking

```python
# calendar_sync/completion_tracker.py
class EventCompletionTracker:
    def __init__(self, user_id: str):
        self.user_id = user_id
    
    async def mark_completed(
        self,
        event_id: str,
        notes: Optional[str] = None
    ):
        """Mark an event as completed"""
        
        # Update event status
        await execute_query(
            """
            UPDATE calendar_events
            SET completed = true,
                updated_at = CURRENT_TIMESTAMP,
                notes = COALESCE($2, notes)
            WHERE id = $1 AND user_id = $3
            """,
            [event_id, notes, self.user_id]
        )
        
        # Track completion for recurring events
        event = await self.get_event(event_id)
        if event['parent_event_id']:
            await self.update_recurring_statistics(event['parent_event_id'])
        
        # Update related features
        await self.update_related_features(event, 'completed')
    
    async def mark_skipped(
        self,
        event_id: str,
        reason: str,
        reschedule_to: Optional[datetime] = None
    ):
        """Mark an event as skipped with reason"""
        
        # Update event status
        await execute_query(
            """
            UPDATE calendar_events
            SET skipped = true,
                skip_reason = $2,
                rescheduled_to = $3,
                updated_at = CURRENT_TIMESTAMP
            WHERE id = $1 AND user_id = $4
            """,
            [event_id, reason, reschedule_to, self.user_id]
        )
        
        # Create rescheduled event if requested
        if reschedule_to:
            event = await self.get_event(event_id)
            await self.create_rescheduled_event(event, reschedule_to)
        
        # Track skip patterns
        await self.analyze_skip_patterns(event_id, reason)
    
    async def update_related_features(self, event: Dict, status: str):
        """Update related features based on event completion"""
        
        if event['type'] == 'meal':
            # Update meal plan execution
            meal_metadata = json.loads(event.get('metadata_json', '{}'))
            if meal_metadata.get('meal_plan_id'):
                await self.update_meal_execution(
                    meal_metadata['meal_plan_id'],
                    event['date_start'],
                    meal_metadata.get('meal_type'),
                    status
                )
        
        elif event['type'] == 'shopping':
            # Mark shopping list as completed
            if status == 'completed':
                await self.mark_shopping_completed(event['date_start'])
        
        elif event['type'] == 'exercise':
            # Track fitness goals
            await self.update_fitness_tracking(event, status)
    
    async def analyze_skip_patterns(self, event_id: str, reason: str):
        """Analyze patterns in skipped events"""
        
        # Get event details
        event = await self.get_event(event_id)
        
        # Track skip reasons by event type
        await execute_query(
            """
            INSERT INTO event_skip_analytics (
                user_id, event_type, skip_reason, event_time, 
                day_of_week, recorded_at
            ) VALUES ($1, $2, $3, $4, $5, CURRENT_TIMESTAMP)
            """,
            [
                self.user_id,
                event['type'],
                reason,
                event['time_start'],
                event['date_start'].weekday()
            ]
        )
        
        # Check for patterns
        skip_pattern = await query_database(
            """
            SELECT COUNT(*) as skip_count,
                   array_agg(DISTINCT skip_reason) as reasons
            FROM event_skip_analytics
            WHERE user_id = $1
              AND event_type = $2
              AND recorded_at > CURRENT_TIMESTAMP - INTERVAL '30 days'
            """,
            [self.user_id, event['type']]
        )
        
        # Generate insights if pattern detected
        if skip_pattern[0]['skip_count'] >= 3:
            await self.generate_scheduling_insight(
                event['type'],
                skip_pattern[0]['reasons']
            )
```

## Integration Features

### Meal Planning Integration

```python
# calendar_sync/meal_integration.py
class MealPlanningCalendarIntegration:
    async def create_meal_events(self, meal_plan: Dict):
        """Create calendar events for planned meals"""
        
        user_prefs = await self.get_user_meal_preferences()
        
        for day, meals in meal_plan['planned_meals_json'].items():
            date = self.get_date_for_day(meal_plan['week_start'], day)
            
            for meal_type, meal_data in meals.items():
                if meal_data and meal_data.get('recipe_id'):
                    # Create meal preparation event
                    prep_time = self.get_meal_prep_time(meal_type, user_prefs)
                    
                    await create_event(
                        title=f"Prepare {meal_data['recipe_name']}",
                        date_start=date,
                        time_start=prep_time,
                        duration_minutes=meal_data.get('prep_time', 30),
                        event_type='meal',
                        reminder_minutes=[30],
                        metadata={
                            'meal_plan_id': meal_plan['id'],
                            'meal_type': meal_type,
                            'recipe_id': meal_data['recipe_id'],
                            'servings': meal_data.get('servings', 1)
                        }
                    )
```

### Laundry Booking Automation

```python
# calendar_sync/laundry_automation.py
class LaundryBookingAutomation:
    async def check_and_book_laundry(self, user_id: str):
        """Automatically check and book laundry slots"""
        
        # Get user laundry preferences
        prefs = await self.get_laundry_preferences(user_id)
        
        # Check calendar for free slots
        free_slots = await self.find_free_laundry_slots(
            user_id,
            prefs['preferred_days'],
            prefs['preferred_times']
        )
        
        if free_slots:
            # Use Playwright MCP to book
            booking_result = await mcp_execute(
                "playwright-mcp",
                "book_laundry_slot",
                {
                    "url": "https://laundry-booking.com",
                    "slot": free_slots[0],
                    "credentials": await self.get_laundry_credentials(user_id)
                }
            )
            
            if booking_result['success']:
                # Create calendar event
                await create_event(
                    title="Laundry Time",
                    date_start=free_slots[0]['date'],
                    time_start=free_slots[0]['start_time'],
                    time_end=free_slots[0]['end_time'],
                    event_type='laundry',
                    location=prefs['laundry_room'],
                    reminder_minutes=[15, 180],  # 15 min and 3 hours
                    metadata={
                        'booking_id': booking_result['booking_id'],
                        'machine_number': booking_result['machine']
                    }
                )
```
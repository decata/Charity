# Calendar Agenda API Documentation

This document provides comprehensive documentation for the custom `calendar_agenda` package used in the Fitness App.

## Table of Contents
- [Overview](#overview)
- [CalendarAgenda Widget](#calendaragenda-widget)
- [CalendarAgendaController](#calendaragendacontroller)
- [Type Definitions](#type-definitions)
- [Usage Examples](#usage-examples)

---

## Overview

The `calendar_agenda` package provides a highly customizable calendar widget with horizontal scrolling, event support, and full calendar view capabilities. It's designed specifically for scheduling and date selection interfaces.

**Package Location**: `dev_lib/calendar_agenda/`

### Key Features
- Horizontal scrolling calendar view
- Event indicators and highlighting
- Customizable colors and styling
- Full calendar mode support
- Localization support
- AppBar integration capability

---

## CalendarAgenda Widget

**File**: `dev_lib/calendar_agenda/lib/src/calendar.dart`

A stateful widget that implements a horizontal scrolling calendar with extensive customization options.

### Constructor

```dart
CalendarAgenda({
  Key? key,
  required this.initialDate,
  required this.firstDate,
  required this.lastDate,
  required this.onDateSelected,
  this.backgroundColor,
  this.selectedDayLogo,
  this.controller,
  this.selectedDateColor = Colors.black,
  this.dateColor = Colors.white,
  this.calendarBackground = Colors.white,
  this.calendarEventSelectedColor = Colors.white,
  this.calendarEventColor = Colors.blue,
  this.dayBGColor,
  this.calendarLogo,
  this.locale = 'en',
  this.padding,
  this.leading,
  this.training,
  this.dayNumberFontSize = 22,
  this.dayNameFontSize = 12,
  this.titleSpaceBetween = 10,
  this.appbar = false,
  this.events,
  this.fullCalendar = true,
  this.leftMargin = 0,
  this.fullCalendarScroll = FullCalendarScroll.vertical,
  this.fullCalendarDay = WeekDay.short,
  this.weekDay = WeekDay.short,
  this.selectedDayPosition = SelectedDayPosition.left,
})
```

### Properties

#### Required Properties

| Property | Type | Description |
|----------|------|-------------|
| `initialDate` | `DateTime` | The initially selected date |
| `firstDate` | `DateTime` | The earliest selectable date |
| `lastDate` | `DateTime` | The latest selectable date |
| `onDateSelected` | `Function` | Callback when a date is selected |

#### Optional Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `controller` | `CalendarAgendaController?` | `null` | Controller for programmatic navigation |
| `backgroundColor` | `Color?` | `null` | Background color of the calendar |
| `selectedDateColor` | `Color?` | `Colors.black` | Color of selected date text |
| `dateColor` | `Color?` | `Colors.white` | Color of unselected date text |
| `calendarBackground` | `Color?` | `Colors.white` | Background color of calendar container |
| `calendarEventSelectedColor` | `Color?` | `Colors.white` | Color of event indicator when selected |
| `calendarEventColor` | `Color?` | `Colors.blue` | Color of event indicator |
| `dayBGColor` | `Color?` | `null` | Background color of day cells |
| `selectedDayPosition` | `SelectedDayPosition` | `SelectedDayPosition.left` | Position of selected day indicator |
| `fullCalendarScroll` | `FullCalendarScroll` | `FullCalendarScroll.vertical` | Scroll direction for full calendar |
| `calendarLogo` | `Widget?` | `null` | Custom logo widget |
| `selectedDayLogo` | `Widget?` | `null` | Logo for selected day |
| `dayNumberFontSize` | `double` | `22` | Font size for day numbers |
| `dayNameFontSize` | `double` | `12` | Font size for day names |
| `titleSpaceBetween` | `double` | `10` | Spacing between title elements |
| `locale` | `String?` | `'en'` | Locale for date formatting |
| `fullCalendar` | `bool?` | `true` | Whether to show full calendar |
| `fullCalendarDay` | `WeekDay` | `WeekDay.short` | Day name format in full calendar |
| `weekDay` | `WeekDay` | `WeekDay.short` | Day name format in horizontal view |
| `appbar` | `bool` | `false` | Whether to use as AppBar |
| `leftMargin` | `double` | `0` | Left margin for calendar |
| `padding` | `double?` | `null` | Internal padding |
| `leading` | `Widget?` | `null` | Leading widget |
| `training` | `Widget?` | `null` | Trailing widget |
| `events` | `List<DateTime>?` | `null` | List of dates with events |

### Methods

#### `preferredSize`
```dart
Size get preferredSize => Size.fromHeight(250.0);
```
Returns the preferred size when used as an AppBar.

---

## CalendarAgendaController

**File**: `dev_lib/calendar_agenda/lib/src/controller.dart`

A controller class for programmatically managing the calendar state.

### Constructor
```dart
CalendarAgendaController()
```

### Methods

#### `goToDay(DateTime date)`
```dart
void goToDay(DateTime date)
```

**Parameters**:
- `date` (DateTime): The date to navigate to

**Description**: Programmatically navigates the calendar to the specified date.

**Example**:
```dart
final controller = CalendarAgendaController();
controller.goToDay(DateTime(2023, 12, 25));
```

#### `dispose()`
```dart
void dispose()
```

**Description**: Cleans up the controller and releases resources. Should be called when the controller is no longer needed.

---

## Type Definitions

**File**: `dev_lib/calendar_agenda/lib/src/typedata.dart`

### WeekDay Enum
```dart
enum WeekDay { short, long }
```

**Values**:
- `short`: Display abbreviated day names (Mon, Tue, Wed, etc.)
- `long`: Display full day names (Monday, Tuesday, Wednesday, etc.)

### SelectedDayPosition Enum
```dart
enum SelectedDayPosition { left, right, center }
```

**Values**:
- `left`: Position selected day indicator on the left
- `right`: Position selected day indicator on the right  
- `center`: Position selected day indicator in the center

### FullCalendarScroll Enum
```dart
enum FullCalendarScroll { horizontal, vertical }
```

**Values**:
- `horizontal`: Enable horizontal scrolling in full calendar mode
- `vertical`: Enable vertical scrolling in full calendar mode

---

## Usage Examples

### Basic Calendar Implementation
```dart
import 'package:calendar_agenda/calendar_agenda.dart';

class MyCalendarScreen extends StatefulWidget {
  @override
  _MyCalendarScreenState createState() => _MyCalendarScreenState();
}

class _MyCalendarScreenState extends State<MyCalendarScreen> {
  DateTime _selectedDate = DateTime.now();

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Column(
        children: [
          CalendarAgenda(
            initialDate: DateTime.now(),
            firstDate: DateTime.now().subtract(Duration(days: 365)),
            lastDate: DateTime.now().add(Duration(days: 365)),
            onDateSelected: (date) {
              setState(() {
                _selectedDate = date;
              });
            },
            selectedDateColor: Colors.white,
            dateColor: Colors.black,
            calendarBackground: Colors.blue.shade100,
          ),
          // Rest of your content
        ],
      ),
    );
  }
}
```

### Calendar with Controller
```dart
class ControlledCalendarScreen extends StatefulWidget {
  @override
  _ControlledCalendarScreenState createState() => _ControlledCalendarScreenState();
}

class _ControlledCalendarScreenState extends State<ControlledCalendarScreen> {
  final CalendarAgendaController _controller = CalendarAgendaController();
  DateTime _selectedDate = DateTime.now();

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Controlled Calendar'),
        actions: [
          IconButton(
            icon: Icon(Icons.today),
            onPressed: () {
              _controller.goToDay(DateTime.now());
            },
          ),
        ],
      ),
      body: Column(
        children: [
          CalendarAgenda(
            controller: _controller,
            initialDate: DateTime.now(),
            firstDate: DateTime(2020),
            lastDate: DateTime(2030),
            onDateSelected: (date) {
              setState(() {
                _selectedDate = date;
              });
            },
          ),
          ElevatedButton(
            onPressed: () {
              // Navigate to a specific date
              _controller.goToDay(DateTime(2023, 12, 25));
            },
            child: Text('Go to Christmas'),
          ),
        ],
      ),
    );
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }
}
```

### Calendar with Events
```dart
class EventCalendarScreen extends StatefulWidget {
  @override
  _EventCalendarScreenState createState() => _EventCalendarScreenState();
}

class _EventCalendarScreenState extends State<EventCalendarScreen> {
  final List<DateTime> _eventDates = [
    DateTime.now().add(Duration(days: 1)),
    DateTime.now().add(Duration(days: 3)),
    DateTime.now().add(Duration(days: 7)),
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: CalendarAgenda(
        initialDate: DateTime.now(),
        firstDate: DateTime.now().subtract(Duration(days: 30)),
        lastDate: DateTime.now().add(Duration(days: 90)),
        events: _eventDates,
        calendarEventColor: Colors.red,
        calendarEventSelectedColor: Colors.white,
        onDateSelected: (date) {
          // Handle date selection
          print('Selected date: $date');
          
          // Check if selected date has events
          if (_eventDates.any((eventDate) => 
              eventDate.year == date.year &&
              eventDate.month == date.month &&
              eventDate.day == date.day)) {
            print('This date has events!');
          }
        },
      ),
    );
  }
}
```

### Customized Calendar Styling
```dart
class StyledCalendarScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: CalendarAgenda(
        initialDate: DateTime.now(),
        firstDate: DateTime(2023),
        lastDate: DateTime(2024),
        onDateSelected: (date) {
          print('Selected: $date');
        },
        // Custom styling
        backgroundColor: Colors.deepPurple,
        selectedDateColor: Colors.white,
        dateColor: Colors.grey.shade600,
        calendarBackground: Colors.deepPurple.shade50,
        dayBGColor: Colors.transparent,
        
        // Custom fonts
        dayNumberFontSize: 18,
        dayNameFontSize: 10,
        
        // Layout options
        selectedDayPosition: SelectedDayPosition.center,
        weekDay: WeekDay.short,
        leftMargin: 20,
        
        // Full calendar options
        fullCalendar: true,
        fullCalendarScroll: FullCalendarScroll.vertical,
        fullCalendarDay: WeekDay.long,
        
        // Localization
        locale: 'en',
      ),
    );
  }
}
```

### Calendar as AppBar
```dart
class CalendarAppBarScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: PreferredSize(
        preferredSize: Size.fromHeight(250),
        child: CalendarAgenda(
          appbar: true,
          initialDate: DateTime.now(),
          firstDate: DateTime.now().subtract(Duration(days: 365)),
          lastDate: DateTime.now().add(Duration(days: 365)),
          onDateSelected: (date) {
            print('Selected date from AppBar: $date');
          },
          backgroundColor: Theme.of(context).primaryColor,
          selectedDateColor: Colors.white,
        ),
      ),
      body: Center(
        child: Text('Content below calendar AppBar'),
      ),
    );
  }
}
```

---

## Best Practices

### 1. Date Range Validation
Always ensure your date ranges are logical:

```dart
final now = DateTime.now();
CalendarAgenda(
  initialDate: now,
  firstDate: now.subtract(Duration(days: 365)), // 1 year ago
  lastDate: now.add(Duration(days: 365)),       // 1 year ahead
  // ...
)
```

### 2. Controller Management
Always dispose of controllers:

```dart
class MyWidget extends StatefulWidget {
  final CalendarAgendaController _controller = CalendarAgendaController();
  
  @override
  void dispose() {
    _controller.dispose(); // Important!
    super.dispose();
  }
}
```

### 3. Event Handling
Format events consistently:

```dart
final events = workoutDates.map((date) => 
    DateTime(date.year, date.month, date.day)
).toList();
```

### 4. Responsive Design
Consider screen size for calendar dimensions:

```dart
CalendarAgenda(
  leftMargin: MediaQuery.of(context).size.width * 0.1,
  dayNumberFontSize: MediaQuery.of(context).size.width > 600 ? 24 : 18,
  // ...
)
```

### 5. Localization
Set appropriate locale for your app:

```dart
CalendarAgenda(
  locale: Localizations.localeOf(context).languageCode,
  // ...
)
```
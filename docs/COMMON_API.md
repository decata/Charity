# Common Utilities API Documentation

This document provides comprehensive documentation for the common utilities, extensions, and color system used throughout the Fitness App.

## Table of Contents
- [Color System (TColor)](#color-system-tcolor)
- [Date/Time Utilities](#datetime-utilities)
- [DateTime Extensions](#datetime-extensions)

---

## Color System (TColor)

**File**: `lib/common/colo_extension.dart`

The `TColor` class provides a centralized color system for the entire application, featuring beautiful gradient colors and consistent theming.

### Primary Colors

#### `primaryColor1`
```dart
static Color get primaryColor1 => Color.fromRGBO(146, 163, 253, 1);
```
- **Type**: `Color`
- **Description**: Primary blue color (#92A3FD)
- **Usage**: Main theme color, buttons, highlights

#### `primaryColor2`
```dart
static Color get primaryColor2 => Color.fromRGBO(157, 206, 255, 1);
```
- **Type**: `Color`
- **Description**: Lighter blue color (#9DCEFF)
- **Usage**: Gradient complement to primaryColor1

### Secondary Colors

#### `secondaryColor1`
```dart
static Color get secondaryColor1 => Color.fromRGBO(197, 139, 242, 1);
```
- **Type**: `Color`
- **Description**: Purple color (#C58BF2)
- **Usage**: Secondary theme color, accents

#### `secondaryColor2`
```dart
static Color get secondaryColor2 => Color.fromRGBO(238, 164, 206, 1);
```
- **Type**: `Color`
- **Description**: Pink color (#EEA4CE)
- **Usage**: Gradient complement to secondaryColor1

### Gradient Collections

#### `primaryG`
```dart
static List<Color> get primaryG => [primaryColor2, primaryColor1];
```
- **Type**: `List<Color>`
- **Description**: Primary gradient colors (light to dark blue)
- **Usage**: Button backgrounds, progress bars, main UI elements

**Example Usage**:
```dart
Container(
  decoration: BoxDecoration(
    gradient: LinearGradient(colors: TColor.primaryG),
  ),
  child: Text('Gradient Background'),
)
```

#### `secondaryG`
```dart
static List<Color> get secondaryG => [secondaryColor2, secondaryColor1];
```
- **Type**: `List<Color>`
- **Description**: Secondary gradient colors (pink to purple)
- **Usage**: Alternative buttons, accents, secondary UI elements

### Neutral Colors

#### `black`
```dart
static Color get black => const Color(0xff1D1617);
```
- **Type**: `Color`
- **Description**: Dark gray-black (#1D1617)
- **Usage**: Text, icons, dark UI elements

#### `gray`
```dart
static Color get gray => const Color(0xff786F72);
```
- **Type**: `Color`
- **Description**: Medium gray (#786F72)
- **Usage**: Secondary text, placeholders, disabled elements

#### `white`
```dart
static Color get white => Colors.white;
```
- **Type**: `Color`
- **Description**: Pure white
- **Usage**: Backgrounds, text on dark surfaces

#### `lightGray`
```dart
static Color get lightGray => const Color(0xffF7F8F8);
```
- **Type**: `Color`
- **Description**: Very light gray (#F7F8F8)
- **Usage**: Input field backgrounds, subtle backgrounds

---

## Date/Time Utilities

**File**: `lib/common/common.dart`

Comprehensive utilities for handling date and time operations throughout the application.

### Time Formatting

#### `getTime(int value, {String formatStr = "hh:mm a"})`
```dart
String getTime(int value, {String formatStr = "hh:mm a"})
```

**Parameters**:
- `value` (int): Time value in minutes since midnight
- `formatStr` (String, optional): Format string for output (default: "hh:mm a")

**Returns**: `String` - Formatted time string

**Description**: Converts minutes since midnight to formatted time string.

**Example Usage**:
```dart
// Convert 540 minutes (9:00 AM) to formatted time
String morningTime = getTime(540); // Returns "09:00 AM"
String militaryTime = getTime(540, formatStr: "HH:mm"); // Returns "09:00"
```

### Date String Conversion

#### `getStringDateToOtherFormate(String dateStr, {String inputFormatStr, String outFormatStr})`
```dart
String getStringDateToOtherFormate(String dateStr,
    {String inputFormatStr = "dd/MM/yyyy hh:mm aa",
    String outFormatStr = "hh:mm a"})
```

**Parameters**:
- `dateStr` (String): Input date string
- `inputFormatStr` (String, optional): Input format pattern
- `outFormatStr` (String, optional): Output format pattern

**Returns**: `String` - Reformatted date string

**Example Usage**:
```dart
String formatted = getStringDateToOtherFormate(
  "25/12/2023 14:30 PM",
  inputFormatStr: "dd/MM/yyyy HH:mm aa",
  outFormatStr: "MMM dd, yyyy"
); // Returns "Dec 25, 2023"
```

### String to Date Parsing

#### `stringToDate(String dateStr, {String formatStr = "hh:mm a"})`
```dart
DateTime stringToDate(String dateStr, {String formatStr = "hh:mm a"})
```

**Parameters**:
- `dateStr` (String): Date string to parse
- `formatStr` (String, optional): Format pattern for parsing

**Returns**: `DateTime` - Parsed DateTime object

**Example Usage**:
```dart
DateTime date = stringToDate("09:30 AM", formatStr: "hh:mm a");
DateTime fullDate = stringToDate("25/12/2023", formatStr: "dd/MM/yyyy");
```

### Date Manipulation

#### `dateToStartDate(DateTime date)`
```dart
DateTime dateToStartDate(DateTime date)
```

**Parameters**:
- `date` (DateTime): Input date

**Returns**: `DateTime` - Date with time set to start of day (00:00:00)

**Example Usage**:
```dart
DateTime now = DateTime.now(); // 2023-12-25 14:30:45
DateTime startOfDay = dateToStartDate(now); // 2023-12-25 00:00:00
```

#### `dateToString(DateTime date, {String formatStr = "dd/MM/yyyy hh:mm a"})`
```dart
String dateToString(DateTime date, {String formatStr = "dd/MM/yyyy hh:mm a"})
```

**Parameters**:
- `date` (DateTime): Date to format
- `formatStr` (String, optional): Format pattern

**Returns**: `String` - Formatted date string

**Example Usage**:
```dart
String formatted = dateToString(DateTime.now());
String shortDate = dateToString(DateTime.now(), formatStr: "dd/MM/yyyy");
```

### Smart Date Titles

#### `getDayTitle(String dateStr, {String formatStr = "dd/MM/yyyy hh:mm a"})`
```dart
String getDayTitle(String dateStr, {String formatStr = "dd/MM/yyyy hh:mm a"})
```

**Parameters**:
- `dateStr` (String): Date string
- `formatStr` (String, optional): Input format pattern

**Returns**: `String` - Human-readable day title

**Description**: Returns contextual day titles like "Today", "Tomorrow", "Yesterday", or day name.

**Example Usage**:
```dart
String today = getDayTitle("25/12/2023 10:00 AM"); // Returns "Today" if current date
String tomorrow = getDayTitle("26/12/2023 10:00 AM"); // Returns "Tomorrow"
String dayName = getDayTitle("27/12/2023 10:00 AM"); // Returns "Wed"
```

---

## DateTime Extensions

**File**: `lib/common/common.dart`

Custom extensions for the `DateTime` class providing convenient date comparison methods.

### Extension: `DateHelpers`

#### `isToday`
```dart
bool get isToday
```

**Returns**: `bool` - True if the date is today

**Example Usage**:
```dart
DateTime date = DateTime.now();
if (date.isToday) {
  print("This is today!");
}
```

#### `isYesterday`
```dart
bool get isYesterday
```

**Returns**: `bool` - True if the date is yesterday

**Example Usage**:
```dart
DateTime yesterday = DateTime.now().subtract(Duration(days: 1));
if (yesterday.isYesterday) {
  print("This was yesterday!");
}
```

#### `isTomorrow`
```dart
bool get isTomorrow
```

**Returns**: `bool` - True if the date is tomorrow

**Example Usage**:
```dart
DateTime tomorrow = DateTime.now().add(Duration(days: 1));
if (tomorrow.isTomorrow) {
  print("This is tomorrow!");
}
```

---

## Usage Examples

### Complete Color Theme Example
```dart
import 'package:fitness/common/colo_extension.dart';

class ThemedContainer extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Container(
      decoration: BoxDecoration(
        gradient: LinearGradient(colors: TColor.primaryG),
        borderRadius: BorderRadius.circular(15),
      ),
      child: Text(
        'Themed Content',
        style: TextStyle(
          color: TColor.white,
          fontWeight: FontWeight.bold,
        ),
      ),
    );
  }
}
```

### Complete Date Handling Example
```dart
import 'package:fitness/common/common.dart';

class DateHandler {
  void handleScheduleTime() {
    // Convert minutes to time
    String workoutTime = getTime(540); // "09:00 AM"
    
    // Parse and format dates
    DateTime scheduleDate = stringToDate("09:00 AM");
    String displayDate = dateToString(scheduleDate);
    
    // Check date relationships
    if (scheduleDate.isToday) {
      print("Workout is scheduled for today at $workoutTime");
    } else if (scheduleDate.isTomorrow) {
      print("Workout is scheduled for tomorrow at $workoutTime");
    }
    
    // Get contextual day title
    String dayTitle = getDayTitle(displayDate);
    print("Workout day: $dayTitle");
  }
}
```

---

## Best Practices

1. **Color Consistency**: Always use `TColor` class colors instead of hardcoded values
2. **Gradient Usage**: Use `TColor.primaryG` and `TColor.secondaryG` for consistent gradients
3. **Date Formatting**: Use the utility functions for consistent date/time formatting across the app
4. **Extension Methods**: Leverage the DateTime extensions for readable date comparisons
5. **Localization**: The date utilities support localization through the `intl` package
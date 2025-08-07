# Widget Components API Documentation

This document provides comprehensive documentation for all reusable widget components used throughout the Fitness App.

## Table of Contents
- [Button Components](#button-components)
- [Input Components](#input-components)
- [Navigation Components](#navigation-components)
- [Display Components](#display-components)
- [List Components](#list-components)
- [Card Components](#card-components)

---

## Button Components

### RoundButton

**File**: `lib/common_widget/round_button.dart`

A highly customizable button component with gradient backgrounds and multiple styling options.

#### Constructor
```dart
const RoundButton({
  super.key,
  required this.title,
  this.type = RoundButtonType.bgGradient,
  this.fontSize = 16,
  this.elevation = 1,
  this.fontWeight = FontWeight.w700,
  required this.onPressed
});
```

#### Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `title` | `String` | ✓ | - | Button text to display |
| `type` | `RoundButtonType` | - | `bgGradient` | Button styling type |
| `fontSize` | `double` | - | `16` | Text font size |
| `elevation` | `double` | - | `1` | Button shadow elevation |
| `fontWeight` | `FontWeight` | - | `FontWeight.w700` | Text font weight |
| `onPressed` | `VoidCallback` | ✓ | - | Callback when button is pressed |

#### Button Types

```dart
enum RoundButtonType { 
  bgGradient,     // Gradient background with white text
  bgSGradient,    // Secondary gradient background
  textGradient    // White background with gradient text
}
```

#### Example Usage
```dart
// Primary gradient button
RoundButton(
  title: "Start Workout",
  type: RoundButtonType.bgGradient,
  onPressed: () {
    // Handle button press
  },
)

// Secondary gradient button
RoundButton(
  title: "View Details",
  type: RoundButtonType.bgSGradient,
  fontSize: 14,
  onPressed: () {
    // Handle button press
  },
)

// Text gradient button
RoundButton(
  title: "Skip",
  type: RoundButtonType.textGradient,
  fontWeight: FontWeight.w500,
  onPressed: () {
    // Handle button press
  },
)
```

### TabButton

**File**: `lib/common_widget/tab_button.dart`

A navigation tab button component with active/inactive states and icon support.

#### Constructor
```dart
const TabButton({
  super.key,
  required this.icon,
  required this.selectIcon,
  required this.isActive,
  required this.onTap
});
```

#### Properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `icon` | `String` | ✓ | Path to inactive state icon |
| `selectIcon` | `String` | ✓ | Path to active state icon |
| `isActive` | `bool` | ✓ | Whether tab is currently active |
| `onTap` | `VoidCallback` | ✓ | Callback when tab is tapped |

#### Example Usage
```dart
TabButton(
  icon: "assets/img/home_tab.png",
  selectIcon: "assets/img/home_tab_select.png",
  isActive: selectedIndex == 0,
  onTap: () {
    setState(() {
      selectedIndex = 0;
    });
  },
)
```

---

## Input Components

### RoundTextField

**File**: `lib/common_widget/round_textfield.dart`

A customizable text input field with icon support and consistent styling.

#### Constructor
```dart
const RoundTextField({
  super.key, 
  required this.hitText, 
  required this.icon, 
  this.controller, 
  this.margin, 
  this.keyboardType, 
  this.obscureText = false, 
  this.rigtIcon
});
```

#### Properties

| Property | Type | Required | Default | Description |
|----------|------|----------|---------|-------------|
| `hitText` | `String` | ✓ | - | Placeholder text |
| `icon` | `String` | ✓ | - | Path to prefix icon |
| `controller` | `TextEditingController?` | - | `null` | Text field controller |
| `margin` | `EdgeInsets?` | - | `null` | External margin |
| `keyboardType` | `TextInputType?` | - | `null` | Keyboard input type |
| `obscureText` | `bool` | - | `false` | Whether to obscure text (passwords) |
| `rigtIcon` | `Widget?` | - | `null` | Suffix icon widget |

#### Example Usage
```dart
// Basic text field
RoundTextField(
  hitText: "Enter your name",
  icon: "assets/img/user_text.png",
  controller: nameController,
)

// Email input field
RoundTextField(
  hitText: "Email Address",
  icon: "assets/img/email.png",
  keyboardType: TextInputType.emailAddress,
  controller: emailController,
)

// Password field
RoundTextField(
  hitText: "Password",
  icon: "assets/img/lock.png",
  obscureText: true,
  controller: passwordController,
  rigtIcon: IconButton(
    icon: Icon(Icons.visibility),
    onPressed: togglePasswordVisibility,
  ),
)
```

---

## Navigation Components

### IconTitleNextRow

**File**: `lib/common_widget/icon_title_next_row.dart`

A navigation row component with icon, title, time display, and next arrow.

#### Constructor
```dart
const IconTitleNextRow({
  super.key, 
  required this.icon, 
  required this.title, 
  required this.time, 
  required this.onPressed, 
  required this.color
});
```

#### Properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `icon` | `String` | ✓ | Path to icon asset |
| `title` | `String` | ✓ | Main title text |
| `time` | `String` | ✓ | Time or subtitle text |
| `onPressed` | `VoidCallback` | ✓ | Callback when row is tapped |
| `color` | `Color` | ✓ | Background color |

#### Example Usage
```dart
IconTitleNextRow(
  icon: "assets/img/workout_icon.png",
  title: "Morning Workout",
  time: "09:00 AM",
  color: TColor.lightGray,
  onPressed: () {
    // Navigate to workout details
  },
)
```

---

## Display Components

### TodayTargetCell

**File**: `lib/common_widget/today_target_cell.dart`

A display component for showing target values with gradient text effects.

#### Constructor
```dart
const TodayTargetCell({
  super.key, 
  required this.icon, 
  required this.value, 
  required this.title
});
```

#### Properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `icon` | `String` | ✓ | Path to icon asset |
| `value` | `String` | ✓ | Main value to display |
| `title` | `String` | ✓ | Description/title text |

#### Example Usage
```dart
TodayTargetCell(
  icon: "assets/img/calories.png",
  value: "2,400",
  title: "Calories Burned",
)
```

### TitleSubtitleCell

**File**: `lib/common_widget/title_subtitle_cell.dart`

A simple display component for title and subtitle text pairs.

#### Constructor
```dart
const TitleSubtitleCell({
  super.key, 
  required this.title, 
  required this.subtitle
});
```

#### Properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `title` | `String` | ✓ | Main title text |
| `subtitle` | `String` | ✓ | Subtitle text |

#### Example Usage
```dart
TitleSubtitleCell(
  title: "Weight",
  subtitle: "75.2 kg",
)
```

---

## List Components

### WorkoutRow

**File**: `lib/common_widget/workout_row.dart`

A list item component for displaying workout information with progress.

#### Constructor
```dart
const WorkoutRow({
  super.key, 
  required this.wObj
});
```

#### Properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `wObj` | `Map` | ✓ | Workout data object |

#### Expected Data Structure
```dart
{
  "name": "Full Body Workout",
  "image": "assets/img/Workout1.png",
  "kcal": "180",
  "time": "20",
  "progress": 0.3  // 0.0 to 1.0
}
```

#### Example Usage
```dart
WorkoutRow(
  wObj: {
    "name": "Upper Body Workout",
    "image": "assets/img/workout_upper.png",
    "kcal": "250",
    "time": "45",
    "progress": 0.6
  },
)
```

### UpcomingWorkoutRow

**File**: `lib/common_widget/upcoming_workout_row.dart`

A stateful list item for upcoming workouts with toggle functionality.

#### Constructor
```dart
const UpcomingWorkoutRow({
  super.key, 
  required this.wObj
});
```

#### Properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `wObj` | `Map` | ✓ | Workout data object |

#### Expected Data Structure
```dart
{
  "title": "Morning Yoga",
  "image": "assets/img/yoga.png",
  "time": "30 minutes"
}
```

#### Example Usage
```dart
UpcomingWorkoutRow(
  wObj: {
    "title": "Evening Run",
    "image": "assets/img/running.png",
    "time": "45 minutes"
  },
)
```

### LatestActivityRow

**File**: `lib/common_widget/latest_activity_row.dart`

A list item component for displaying recent activity information.

#### Constructor
```dart
const LatestActivityRow({
  super.key, 
  required this.lObj
});
```

#### Properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `lObj` | `Map` | ✓ | Activity data object |

#### Example Usage
```dart
LatestActivityRow(
  lObj: {
    "name": "Push-ups",
    "image": "assets/img/pushup.png",
    "kcal": "50",
    "time": "10 min"
  },
)
```

---

## Card Components

### MealCategoryCell

**File**: `lib/common_widget/meal_category_cell.dart`

A card component for meal categories with alternating gradient backgrounds.

#### Constructor
```dart
const MealCategoryCell({
  super.key, 
  required this.index, 
  required this.cObj
});
```

#### Properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `index` | `int` | ✓ | Item index (for alternating colors) |
| `cObj` | `Map` | ✓ | Category data object |

#### Expected Data Structure
```dart
{
  "name": "Breakfast",
  "image": "assets/img/breakfast.png"
}
```

#### Example Usage
```dart
MealCategoryCell(
  index: 0,  // Even indices use primary gradient
  cObj: {
    "name": "Lunch",
    "image": "assets/img/lunch.png"
  },
)
```

### MealRecommendCell

**File**: `lib/common_widget/meal_recommed_cell.dart`

A card component for meal recommendations with nutritional information.

#### Constructor
```dart
const MealRecommendCell({
  super.key, 
  required this.mObj
});
```

#### Properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `mObj` | `Map` | ✓ | Meal data object |

#### Expected Data Structure
```dart
{
  "name": "Grilled Chicken Salad",
  "image": "assets/img/meal1.png",
  "kcal": "320",
  "time": "15 min",
  "serving": "2"
}
```

#### Example Usage
```dart
MealRecommendCell(
  mObj: {
    "name": "Protein Smoothie",
    "image": "assets/img/smoothie.png",
    "kcal": "180",
    "time": "5 min",
    "serving": "1"
  },
)
```

### FindEatCell

**File**: `lib/common_widget/find_eat_cell.dart`

A search result card component for food items.

#### Constructor
```dart
const FindEatCell({
  super.key, 
  required this.fObj, 
  required this.index
});
```

#### Properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `fObj` | `Map` | ✓ | Food data object |
| `index` | `int` | ✓ | Item index |

#### Example Usage
```dart
FindEatCell(
  index: 0,
  fObj: {
    "name": "Banana",
    "image": "assets/img/banana.png",
    "kcal": "89"
  },
)
```

---

## Specialized Components

### NotificationRow

**File**: `lib/common_widget/notification_row.dart`

A list item component for displaying notifications.

#### Constructor
```dart
const NotificationRow({
  super.key, 
  required this.nObj
});
```

### SettingRow

**File**: `lib/common_widget/setting_row.dart`

A settings menu item component.

#### Constructor
```dart
const SettingRow({
  super.key, 
  required this.icon, 
  required this.title, 
  required this.onPressed
});
```

### OnBoardingPage

**File**: `lib/common_widget/on_boarding_page.dart`

A page component for onboarding screens.

#### Constructor
```dart
const OnBoardingPage({
  super.key, 
  required this.pObj
});
```

---

## Usage Best Practices

### 1. Data Object Patterns
Most widgets expect specific data structures. Always ensure your data objects contain the required fields:

```dart
// Workout object pattern
final workoutData = {
  "name": "Workout Name",
  "image": "assets/img/workout.png",
  "kcal": "calories",
  "time": "duration",
  "progress": 0.0-1.0  // for progress indicators
};

// Meal object pattern
final mealData = {
  "name": "Meal Name",
  "image": "assets/img/meal.png",
  "kcal": "calories",
  "time": "prep time",
  "serving": "servings"
};
```

### 2. Asset Management
Ensure all image assets referenced in widgets are properly added to `pubspec.yaml`:

```yaml
flutter:
  assets:
    - assets/img/
```

### 3. Color Consistency
All widgets use the `TColor` system for consistent theming:

```dart
// Good
Container(
  decoration: BoxDecoration(
    gradient: LinearGradient(colors: TColor.primaryG),
  ),
)

// Avoid hardcoded colors
Container(
  color: Colors.blue,  // Don't do this
)
```

### 4. Responsive Design
Widgets are designed to be responsive. Use `Expanded` and `Flexible` widgets appropriately:

```dart
Row(
  children: [
    Icon(Icons.star),
    SizedBox(width: 8),
    Expanded(  // Takes remaining space
      child: Text("Long text that might wrap"),
    ),
  ],
)
```

### 5. State Management
Stateful widgets like `UpcomingWorkoutRow` manage their own internal state. For app-wide state, consider using state management solutions like Provider or Bloc.
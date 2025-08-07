# Fitness App - Complete API Reference

This is the master API reference for the Flutter Fitness App, providing comprehensive documentation for all public APIs, functions, and components.

## 📚 Documentation Index

### Core Documentation
- **[Common Utilities API](COMMON_API.md)** - Color system, date utilities, and extensions
- **[Widget Components API](WIDGETS_API.md)** - Reusable UI components and widgets
- **[View Components API](VIEWS_API.md)** - Application screens and navigation
- **[Calendar Agenda API](CALENDAR_API.md)** - Custom calendar package documentation

### Quick Reference
- [Getting Started](#getting-started)
- [Architecture Overview](#architecture-overview)
- [Component Categories](#component-categories)
- [Usage Examples](#usage-examples)
- [Best Practices](#best-practices)

---

## 🚀 Getting Started

### Prerequisites
```bash
# Flutter SDK
flutter --version  # Ensure >=2.19.6 <3.0.0

# Dependencies
flutter pub get
```

### Basic Usage
```dart
import 'package:fitness/common/colo_extension.dart';
import 'package:fitness/common_widget/round_button.dart';
import 'package:fitness/view/main_tab/main_tab_view.dart';

// Use the app's color system
Container(
  decoration: BoxDecoration(
    gradient: LinearGradient(colors: TColor.primaryG),
  ),
)

// Use reusable components
RoundButton(
  title: "Start Workout",
  onPressed: () => Navigator.push(
    context,
    MaterialPageRoute(builder: (context) => WorkoutView()),
  ),
)
```

---

## 🏗️ Architecture Overview

The Fitness App follows a modular architecture with clear separation of concerns:

```
lib/
├── main.dart                 # App entry point
├── common/                   # Shared utilities
│   ├── colo_extension.dart   # Color system
│   └── common.dart           # Date/time utilities
├── common_widget/            # Reusable UI components
├── view/                     # Application screens
└── dev_lib/                  # Custom packages
    └── calendar_agenda/      # Custom calendar widget
```

### Layer Responsibilities

| Layer | Purpose | Examples |
|-------|---------|----------|
| **Common** | Shared utilities and extensions | Colors, date formatting, constants |
| **Common Widget** | Reusable UI components | Buttons, input fields, cards |
| **View** | Application screens and navigation | Login, home, workout screens |
| **Dev Lib** | Custom packages and libraries | Calendar component |

---

## 🧩 Component Categories

### 1. Common Utilities
Essential utilities used throughout the app.

#### TColor System
```dart
// Primary gradient colors
LinearGradient(colors: TColor.primaryG)      // Blue gradient
LinearGradient(colors: TColor.secondaryG)    // Purple-pink gradient

// Individual colors
TColor.primaryColor1    // Main blue (#92A3FD)
TColor.black           // Dark text (#1D1617)
TColor.lightGray       // Input backgrounds (#F7F8F8)
```

#### Date Utilities
```dart
// Convert minutes to time format
String time = getTime(540);  // "09:00 AM"

// Smart date titles
String title = getDayTitle("25/12/2023");  // "Today", "Tomorrow", etc.

// Date extensions
if (DateTime.now().isToday) {
  print("This is today!");
}
```

### 2. UI Components

#### Buttons
```dart
// Gradient button
RoundButton(
  title: "Start Workout",
  type: RoundButtonType.bgGradient,
  onPressed: () {},
)

// Tab button
TabButton(
  icon: "assets/img/home_tab.png",
  selectIcon: "assets/img/home_tab_select.png",
  isActive: true,
  onTap: () {},
)
```

#### Input Fields
```dart
// Text input with icon
RoundTextField(
  hitText: "Enter email",
  icon: "assets/img/email.png",
  keyboardType: TextInputType.emailAddress,
  controller: emailController,
)
```

#### Display Components
```dart
// Target display with gradient text
TodayTargetCell(
  icon: "assets/img/calories.png",
  value: "2,400",
  title: "Calories Burned",
)

// Meal category card
MealCategoryCell(
  index: 0,  // For alternating colors
  cObj: {
    "name": "Breakfast",
    "image": "assets/img/breakfast.png"
  },
)
```

### 3. Views and Navigation

#### Main Navigation
```dart
// Main app with tab navigation
MainTabView()  // Contains 4 tabs: Home, Activity, Camera, Profile

// Individual views
HomeView()              // Dashboard
WorkoutTrackerView()    // Exercise tracking
MealPlannerView()      // Nutrition planning
SleepTrackerView()     // Sleep monitoring
```

#### Navigation Patterns
```dart
// Push to new screen
Navigator.push(
  context,
  MaterialPageRoute(builder: (context) => DetailView()),
);

// Pass data between screens
Navigator.push(
  context,
  MaterialPageRoute(
    builder: (context) => DetailView(
      data: selectedItem,
      index: currentIndex,
    ),
  ),
);
```

### 4. Custom Calendar
```dart
// Basic calendar implementation
CalendarAgenda(
  initialDate: DateTime.now(),
  firstDate: DateTime.now().subtract(Duration(days: 365)),
  lastDate: DateTime.now().add(Duration(days: 365)),
  onDateSelected: (date) {
    print('Selected: $date');
  },
)

// Calendar with events
CalendarAgenda(
  events: [
    DateTime.now().add(Duration(days: 1)),
    DateTime.now().add(Duration(days: 3)),
  ],
  calendarEventColor: Colors.red,
  onDateSelected: (date) {},
)

// Programmatic navigation
final controller = CalendarAgendaController();
controller.goToDay(DateTime(2023, 12, 25));
```

---

## 💡 Usage Examples

### Complete Workout Card Example
```dart
class WorkoutCard extends StatelessWidget {
  final Map workoutData;
  
  const WorkoutCard({super.key, required this.workoutData});
  
  @override
  Widget build(BuildContext context) {
    return Container(
      margin: EdgeInsets.all(8),
      decoration: BoxDecoration(
        gradient: LinearGradient(colors: TColor.primaryG),
        borderRadius: BorderRadius.circular(15),
      ),
      child: Column(
        children: [
          // Workout image
          ClipRRect(
            borderRadius: BorderRadius.circular(10),
            child: Image.asset(
              workoutData["image"],
              height: 120,
              width: double.infinity,
              fit: BoxFit.cover,
            ),
          ),
          
          // Workout info
          Padding(
            padding: EdgeInsets.all(12),
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                Text(
                  workoutData["name"],
                  style: TextStyle(
                    color: TColor.white,
                    fontSize: 16,
                    fontWeight: FontWeight.bold,
                  ),
                ),
                SizedBox(height: 8),
                Row(
                  children: [
                    TodayTargetCell(
                      icon: "assets/img/calories.png",
                      value: workoutData["kcal"],
                      title: "kcal",
                    ),
                    SizedBox(width: 12),
                    TodayTargetCell(
                      icon: "assets/img/time.png",
                      value: workoutData["time"],
                      title: "min",
                    ),
                  ],
                ),
                SizedBox(height: 12),
                RoundButton(
                  title: "Start Workout",
                  type: RoundButtonType.textGradient,
                  onPressed: () {
                    Navigator.push(
                      context,
                      MaterialPageRoute(
                        builder: (context) => WorkoutDetailView(
                          workout: workoutData,
                        ),
                      ),
                    );
                  },
                ),
              ],
            ),
          ),
        ],
      ),
    );
  }
}
```

### Complete Form Example
```dart
class ProfileForm extends StatefulWidget {
  @override
  _ProfileFormState createState() => _ProfileFormState();
}

class _ProfileFormState extends State<ProfileForm> {
  final _nameController = TextEditingController();
  final _emailController = TextEditingController();
  final _passwordController = TextEditingController();
  bool _obscurePassword = true;
  
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: TColor.lightGray,
      appBar: AppBar(
        title: Text("Complete Profile"),
        backgroundColor: TColor.primaryColor1,
        foregroundColor: TColor.white,
      ),
      body: Padding(
        padding: EdgeInsets.all(20),
        child: Column(
          children: [
            // Name field
            RoundTextField(
              hitText: "Full Name",
              icon: "assets/img/user.png",
              controller: _nameController,
              margin: EdgeInsets.only(bottom: 15),
            ),
            
            // Email field
            RoundTextField(
              hitText: "Email Address",
              icon: "assets/img/email.png",
              keyboardType: TextInputType.emailAddress,
              controller: _emailController,
              margin: EdgeInsets.only(bottom: 15),
            ),
            
            // Password field
            RoundTextField(
              hitText: "Password",
              icon: "assets/img/lock.png",
              obscureText: _obscurePassword,
              controller: _passwordController,
              rigtIcon: IconButton(
                icon: Icon(
                  _obscurePassword ? Icons.visibility : Icons.visibility_off,
                  color: TColor.gray,
                ),
                onPressed: () {
                  setState(() {
                    _obscurePassword = !_obscurePassword;
                  });
                },
              ),
              margin: EdgeInsets.only(bottom: 25),
            ),
            
            // Submit button
            RoundButton(
              title: "Complete Profile",
              onPressed: _submitForm,
            ),
          ],
        ),
      ),
    );
  }
  
  void _submitForm() {
    // Validate and submit form
    if (_nameController.text.isEmpty || 
        _emailController.text.isEmpty || 
        _passwordController.text.isEmpty) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(
          content: Text("Please fill all fields"),
          backgroundColor: TColor.secondaryColor1,
        ),
      );
      return;
    }
    
    // Navigate to next screen
    Navigator.pushReplacement(
      context,
      MaterialPageRoute(builder: (context) => MainTabView()),
    );
  }
  
  @override
  void dispose() {
    _nameController.dispose();
    _emailController.dispose();
    _passwordController.dispose();
    super.dispose();
  }
}
```

---

## ✅ Best Practices

### 1. Color Consistency
Always use the TColor system for consistent theming:

```dart
// ✅ Good
Container(
  decoration: BoxDecoration(
    gradient: LinearGradient(colors: TColor.primaryG),
  ),
  child: Text(
    "Themed Content",
    style: TextStyle(color: TColor.white),
  ),
)

// ❌ Avoid
Container(
  color: Colors.blue,  // Don't use hardcoded colors
  child: Text(
    "Content",
    style: TextStyle(color: Colors.white),
  ),
)
```

### 2. Responsive Design
Design for different screen sizes:

```dart
// ✅ Responsive
Container(
  width: MediaQuery.of(context).size.width * 0.9,
  padding: EdgeInsets.symmetric(
    horizontal: MediaQuery.of(context).size.width * 0.05,
  ),
)

// Use flexible widgets
Row(
  children: [
    Icon(Icons.star),
    SizedBox(width: 8),
    Expanded(  // Takes remaining space
      child: Text("Long text that adapts to screen size"),
    ),
  ],
)
```

### 3. State Management
Properly manage widget state and lifecycle:

```dart
class MyWidget extends StatefulWidget {
  @override
  _MyWidgetState createState() => _MyWidgetState();
}

class _MyWidgetState extends State<MyWidget> {
  late TextEditingController _controller;
  late CalendarAgendaController _calendarController;
  
  @override
  void initState() {
    super.initState();
    _controller = TextEditingController();
    _calendarController = CalendarAgendaController();
  }
  
  @override
  void dispose() {
    _controller.dispose();
    _calendarController.dispose();  // Always dispose controllers
    super.dispose();
  }
  
  @override
  Widget build(BuildContext context) {
    return Scaffold(/* ... */);
  }
}
```

### 4. Error Handling
Implement proper error handling:

```dart
void _performAction() async {
  try {
    // API calls or data operations
    await someAsyncOperation();
    
    // Show success message
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(
        content: Text("Operation successful!"),
        backgroundColor: TColor.primaryColor1,
      ),
    );
  } catch (e) {
    // Handle errors gracefully
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(
        content: Text("Error: ${e.toString()}"),
        backgroundColor: TColor.secondaryColor1,
      ),
    );
  }
}
```

### 5. Asset Management
Organize and reference assets properly:

```dart
// ✅ Consistent asset usage
Image.asset(
  "assets/img/workout_icon.png",
  width: 24,
  height: 24,
  fit: BoxFit.contain,
  errorBuilder: (context, error, stackTrace) {
    return Icon(Icons.error, color: TColor.gray);
  },
)

// Ensure assets are declared in pubspec.yaml
flutter:
  assets:
    - assets/img/
    - assets/font/
```

### 6. Data Structure Consistency
Use consistent data structures throughout the app:

```dart
// ✅ Consistent workout data structure
final workoutData = {
  "name": "Full Body Workout",
  "image": "assets/img/workout1.png",
  "kcal": "180",
  "time": "20",
  "progress": 0.3,  // Always 0.0 to 1.0
};

// ✅ Consistent meal data structure
final mealData = {
  "name": "Grilled Chicken Salad",
  "image": "assets/img/meal1.png",
  "kcal": "320",
  "time": "15 min",
  "serving": "2",
};
```

---

## 🔍 Quick API Reference

### Most Used Components

| Component | Usage | Import |
|-----------|-------|--------|
| `TColor` | Color theming | `import 'package:fitness/common/colo_extension.dart';` |
| `RoundButton` | Primary buttons | `import 'package:fitness/common_widget/round_button.dart';` |
| `RoundTextField` | Input fields | `import 'package:fitness/common_widget/round_textfield.dart';` |
| `CalendarAgenda` | Calendar widget | `import 'package:calendar_agenda/calendar_agenda.dart';` |
| `getTime()` | Time formatting | `import 'package:fitness/common/common.dart';` |

### Common Patterns

```dart
// Navigation
Navigator.push(context, MaterialPageRoute(builder: (context) => NewView()));

// Gradient container
Container(decoration: BoxDecoration(gradient: LinearGradient(colors: TColor.primaryG)))

// Responsive sizing
width: MediaQuery.of(context).size.width * 0.9

// Date formatting
String formattedTime = getTime(540);  // "09:00 AM"

// Error handling
ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: Text("Message")));
```

---

## 📞 Support

For additional help:
1. Check the detailed API documentation in the `docs/` directory
2. Review the example implementations in each component's documentation
3. Examine the source code in the respective directories

### Documentation Files
- `COMMON_API.md` - Utilities and color system
- `WIDGETS_API.md` - UI components and widgets
- `VIEWS_API.md` - Application screens and navigation
- `CALENDAR_API.md` - Custom calendar package

---

*Last updated: December 2023*
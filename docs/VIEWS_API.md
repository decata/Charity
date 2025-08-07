# View Components API Documentation

This document provides comprehensive documentation for all view components and screens in the Fitness App.

## Table of Contents
- [Overview](#overview)
- [Main Application Views](#main-application-views)
- [Authentication Views](#authentication-views)
- [Home Views](#home-views)
- [Workout Tracker Views](#workout-tracker-views)
- [Meal Planner Views](#meal-planner-views)
- [Sleep Tracker Views](#sleep-tracker-views)
- [Photo Progress Views](#photo-progress-views)
- [Profile Views](#profile-views)
- [Onboarding Views](#onboarding-views)
- [Navigation Patterns](#navigation-patterns)

---

## Overview

The Fitness App follows a modular view architecture with dedicated directories for each major feature area. All views are implemented as StatefulWidget or StatelessWidget classes following Flutter best practices.

**Base Directory**: `lib/view/`

### View Categories
- **Main Navigation**: Core app navigation and tab management
- **Authentication**: Login, signup, and user onboarding
- **Home**: Dashboard and activity overview
- **Workout Tracker**: Exercise planning and tracking
- **Meal Planner**: Nutrition planning and meal tracking
- **Sleep Tracker**: Sleep monitoring and scheduling
- **Photo Progress**: Progress photo management
- **Profile**: User settings and profile management

---

## Main Application Views

### MyApp
**File**: `lib/main.dart`

The root application widget that sets up the Material App configuration.

```dart
class MyApp extends StatelessWidget {
  const MyApp({super.key});
  
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Fitness 3 in 1',
      debugShowCheckedModeBanner: false,
      theme: ThemeData(
        primaryColor: TColor.primaryColor1,
        fontFamily: "Poppins"
      ),
      home: const MainTabView(),
    );
  }
}
```

**Key Features**:
- Sets up app-wide theme using TColor system
- Configures Poppins font family
- Disables debug banner
- Routes to MainTabView as home

### MainTabView
**File**: `lib/view/main_tab/main_tab_view.dart`

The main navigation container with bottom tab bar and floating action button.

```dart
class MainTabView extends StatefulWidget {
  const MainTabView({super.key});
}
```

**Key Features**:
- Bottom navigation with 4 tabs (Home, Activity, Camera, Profile)
- Central floating action button for search
- Tab persistence using PageStorageBucket
- Tab switching with setState management

**Navigation Tabs**:
1. **Home Tab**: HomeView - Dashboard and overview
2. **Activity Tab**: SelectView - Activity selection
3. **Camera Tab**: PhotoProgressView - Progress photos
4. **Profile Tab**: ProfileView - User profile and settings

**Usage Example**:
```dart
// Tab switching logic
TabButton(
  icon: "assets/img/home_tab.png",
  selectIcon: "assets/img/home_tab_select.png",
  isActive: selectTab == 0,
  onTap: () {
    selectTab = 0;
    currentTab = const HomeView();
    if (mounted) {
      setState(() {});
    }
  }
)
```

### SelectView
**File**: `lib/view/main_tab/select_view.dart`

Activity selection view for choosing different workout types.

```dart
class SelectView extends StatelessWidget {
  const SelectView({super.key});
}
```

---

## Authentication Views

### LoginView
**File**: `lib/view/login/login_view.dart`

User login screen with email/password authentication.

```dart
class LoginView extends StatefulWidget {
  const LoginView({super.key});
}
```

**Key Features**:
- Email and password input fields
- Login validation
- Navigation to signup
- "Forgot password" functionality

### SignUpView
**File**: `lib/view/login/signup_view.dart`

User registration screen for new accounts.

```dart
class SignUpView extends StatefulWidget {
  const SignUpView({super.key});
}
```

**Key Features**:
- User registration form
- Email validation
- Password confirmation
- Terms and conditions acceptance

### WelcomeView
**File**: `lib/view/login/welcome_view.dart`

Welcome screen shown to new users.

```dart
class WelcomeView extends StatefulWidget {
  const WelcomeView({super.key});
}
```

### CompleteProfileView
**File**: `lib/view/login/complete_profile_view.dart`

Profile completion screen for new users.

```dart
class CompleteProfileView extends StatefulWidget {
  const CompleteProfileView({super.key});
}
```

**Key Features**:
- Personal information collection
- Profile photo upload
- Fitness goals selection
- Progress to main app

### WhatYourGoalView
**File**: `lib/view/login/what_your_goal_view.dart`

Goal selection screen for fitness objectives.

```dart
class WhatYourGoalView extends StatefulWidget {
  const WhatYourGoalView({super.key});
}
```

---

## Home Views

### HomeView
**File**: `lib/view/home/home_view.dart`

Main dashboard showing user activity overview and statistics.

```dart
class HomeView extends StatefulWidget {
  const HomeView({super.key});
}
```

**Key Features**:
- Activity summary cards
- Progress charts and graphs
- Recent workout history
- Quick action buttons
- Today's targets display

**Data Structures**:
```dart
List lastWorkoutArr = [
  {
    "name": "Full Body Workout",
    "image": "assets/img/Workout1.png",
    "kcal": "180",
    "time": "20",
    "progress": 0.3
  }
];
```

### ActivityTrackerView
**File**: `lib/view/home/activity_tracker_view.dart`

Detailed activity tracking and monitoring screen.

```dart
class ActivityTrackerView extends StatefulWidget {
  const ActivityTrackerView({super.key});
}
```

### NotificationView
**File**: `lib/view/home/notification_view.dart`

Notifications and alerts management screen.

```dart
class NotificationView extends StatefulWidget {
  const NotificationView({super.key});
}
```

### FinishedWorkoutView
**File**: `lib/view/home/finished_workout_view.dart`

Post-workout summary and completion screen.

```dart
class FinishedWorkoutView extends StatefulWidget {
  const FinishedWorkoutView({super.key});
}
```

### BlankView
**File**: `lib/view/home/blank_view.dart`

Utility blank view for placeholder content.

```dart
class BlankView extends StatefulWidget {
  const BlankView({super.key});
}
```

---

## Workout Tracker Views

### WorkoutTrackerView
**File**: `lib/view/workout_tracker/workout_tracker_view.dart`

Main workout tracking interface with exercise lists and scheduling.

```dart
class WorkoutTrackerView extends StatefulWidget {
  const WorkoutTrackerView({super.key});
}
```

**Key Features**:
- Workout calendar integration
- Exercise library browsing
- Progress tracking
- Scheduled workout management

### WorkoutDetailView
**File**: `lib/view/workout_tracker/workour_detail_view.dart`

Detailed view for individual workout sessions.

```dart
class WorkoutDetailView extends StatefulWidget {
  const WorkoutDetailView({super.key});
}
```

### WorkoutScheduleView
**File**: `lib/view/workout_tracker/workout_schedule_view.dart`

Workout scheduling and calendar management.

```dart
class WorkoutScheduleView extends StatefulWidget {
  const WorkoutScheduleView({super.key});
}
```

### AddScheduleView
**File**: `lib/view/workout_tracker/add_schedule_view.dart`

Interface for adding new workout schedules.

```dart
class AddScheduleView extends StatefulWidget {
  const AddScheduleView({super.key});
}
```

### ExercisesStepDetails
**File**: `lib/view/workout_tracker/exercises_stpe_details.dart`

Step-by-step exercise instruction view.

```dart
class ExercisesStepDetails extends StatefulWidget {
  const ExercisesStepDetails({super.key});
}
```

---

## Meal Planner Views

### MealPlannerView
**File**: `lib/view/meal_planner/meal_planner_view.dart`

Main meal planning interface with nutrition tracking.

```dart
class MealPlannerView extends StatefulWidget {
  const MealPlannerView({super.key});
}
```

**Key Features**:
- Daily meal planning
- Nutrition calculation
- Meal recommendations
- Calorie tracking

### MealScheduleView
**File**: `lib/view/meal_planner/meal_schedule_view.dart`

Meal scheduling and timing management.

```dart
class MealScheduleView extends StatefulWidget {
  const MealScheduleView({super.key});
}
```

### MealFoodDetailsView
**File**: `lib/view/meal_planner/meal_food_details_view.dart`

Detailed nutritional information for specific foods.

```dart
class MealFoodDetailsView extends StatefulWidget {
  const MealFoodDetailsView({super.key});
}
```

### FoodInfoDetailsView
**File**: `lib/view/meal_planner/food_info_details_view.dart`

Comprehensive food information and nutritional data.

```dart
class FoodInfoDetailsView extends StatefulWidget {
  const FoodInfoDetailsView({super.key});
}
```

---

## Sleep Tracker Views

### SleepTrackerView
**File**: `lib/view/sleep_tracker/sleep_tracker_view.dart`

Main sleep monitoring and tracking interface.

```dart
class SleepTrackerView extends StatefulWidget {
  const SleepTrackerView({super.key});
}
```

**Key Features**:
- Sleep pattern visualization
- Sleep quality tracking
- Sleep goal setting
- Historical sleep data

### SleepScheduleView
**File**: `lib/view/sleep_tracker/sleep_schedule_view.dart`

Sleep schedule management and planning.

```dart
class SleepScheduleView extends StatefulWidget {
  const SleepScheduleView({super.key});
}
```

### SleepAddAlarmView
**File**: `lib/view/sleep_tracker/sleep_add_alarm_view.dart`

Alarm creation and management for sleep scheduling.

```dart
class SleepAddAlarmView extends StatefulWidget {
  const SleepAddAlarmView({super.key});
}
```

---

## Photo Progress Views

### PhotoProgressView
**File**: `lib/view/photo_progress/photo_progress_view.dart`

Main photo progress tracking interface.

```dart
class PhotoProgressView extends StatefulWidget {
  const PhotoProgressView({super.key});
}
```

**Key Features**:
- Progress photo capture
- Photo timeline view
- Before/after comparisons
- Progress measurement tools

### ComparisonView
**File**: `lib/view/photo_progress/comparison_view.dart`

Side-by-side photo comparison interface.

```dart
class ComparisonView extends StatefulWidget {
  const ComparisonView({super.key});
}
```

### ResultView
**File**: `lib/view/photo_progress/result_view.dart`

Progress results and analytics display.

```dart
class ResultView extends StatefulWidget {
  const ResultView({super.key});
}
```

---

## Profile Views

### ProfileView
**File**: `lib/view/profile/profile_view.dart`

User profile management and settings interface.

```dart
class ProfileView extends StatefulWidget {
  const ProfileView({super.key});
}
```

**Key Features**:
- Profile information editing
- Settings and preferences
- Account management
- App configuration options

---

## Onboarding Views

### OnBoardingView
**File**: `lib/view/on_boarding/on_boarding_view.dart`

App introduction and feature overview screens.

```dart
class OnBoardingView extends StatefulWidget {
  const OnBoardingView({super.key});
}
```

**Key Features**:
- Feature introductions
- App navigation tutorial
- Getting started guidance
- Skip/continue options

### StartedView
**File**: `lib/view/on_boarding/started_view.dart`

Initial app launch screen.

```dart
class StartedView extends StatefulWidget {
  const StartedView({super.key});
}
```

---

## Navigation Patterns

### State Management
Most views use standard Flutter StatefulWidget patterns:

```dart
class ExampleView extends StatefulWidget {
  const ExampleView({super.key});

  @override
  State<ExampleView> createState() => _ExampleViewState();
}

class _ExampleViewState extends State<ExampleView> {
  // State variables
  int selectedIndex = 0;
  List<Map> dataList = [];

  @override
  void initState() {
    super.initState();
    // Initialize data
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      // UI implementation
    );
  }
}
```

### Common Navigation Methods

#### Push Navigation
```dart
Navigator.push(
  context,
  MaterialPageRoute(
    builder: (context) => DestinationView(),
  ),
);
```

#### Pop Navigation
```dart
Navigator.pop(context);
```

#### Replace Navigation
```dart
Navigator.pushReplacement(
  context,
  MaterialPageRoute(
    builder: (context) => NewView(),
  ),
);
```

### Data Passing Between Views
```dart
// Passing data to a view
Navigator.push(
  context,
  MaterialPageRoute(
    builder: (context) => DetailView(
      data: selectedItem,
      index: currentIndex,
    ),
  ),
);

// Receiving data in a view
class DetailView extends StatefulWidget {
  final Map data;
  final int index;
  
  const DetailView({
    super.key,
    required this.data,
    required this.index,
  });
}
```

---

## Best Practices

### 1. Consistent Theming
All views use the TColor system for consistent styling:

```dart
AppBar(
  backgroundColor: TColor.primaryColor1,
  foregroundColor: TColor.white,
)
```

### 2. Responsive Design
Views adapt to different screen sizes:

```dart
Container(
  width: MediaQuery.of(context).size.width * 0.9,
  height: MediaQuery.of(context).size.height * 0.3,
)
```

### 3. Asset Management
Proper asset referencing:

```dart
Image.asset(
  "assets/img/workout_icon.png",
  width: 24,
  height: 24,
  fit: BoxFit.contain,
)
```

### 4. State Lifecycle
Proper state management and cleanup:

```dart
@override
void dispose() {
  controller.dispose();
  super.dispose();
}
```

### 5. Error Handling
Implement proper error handling in views:

```dart
try {
  // API calls or data operations
} catch (e) {
  // Handle errors appropriately
  ScaffoldMessenger.of(context).showSnackBar(
    SnackBar(content: Text('Error: ${e.toString()}')),
  );
}
```
# Fitness App - Flutter 3-in-1 Fitness Tracker

A comprehensive Flutter fitness application that combines workout tracking, meal planning, and progress monitoring in a single, beautifully designed mobile app.

## 🌟 Features

### 🏃‍♂️ Workout Tracker
- Track various workout types (Full Body, Lower Body, Ab Workouts, etc.)
- Schedule workouts and set reminders
- Monitor progress with detailed statistics
- Exercise step-by-step guides with timers

### 🍎 Meal Planner
- Plan daily meals and track nutrition
- Browse meal categories and recommendations
- Calculate calories and nutritional values
- Schedule meal times and reminders

### 📸 Photo Progress
- Take progress photos to track physical changes
- Compare before and after photos
- Visual progress tracking over time

### 😴 Sleep Tracker
- Monitor sleep patterns and quality
- Set sleep schedules and alarms
- Track sleep duration and consistency

### 📊 Analytics & Charts
- Beautiful charts showing progress over time
- Activity tracking with detailed statistics
- Goal setting and achievement tracking
- Weekly and monthly progress reports

## 🚀 Getting Started

### Prerequisites
- Flutter SDK (>=2.19.6 <3.0.0)
- Dart SDK
- Android Studio / VS Code with Flutter extensions
- Android emulator or physical device

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd fitness
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Run the app**
   ```bash
   flutter run
   ```

### Project Structure

```
lib/
├── main.dart                 # App entry point
├── common/                   # Shared utilities and extensions
│   ├── colo_extension.dart   # Color system and theme
│   └── common.dart           # Date/time utilities and extensions
├── common_widget/            # Reusable widgets
│   ├── round_button.dart     # Custom gradient buttons
│   ├── round_textfield.dart  # Custom input fields
│   ├── tab_button.dart       # Navigation tab buttons
│   └── ...                   # Other reusable components
├── view/                     # Application screens
│   ├── home/                 # Home screen and dashboard
│   ├── login/                # Authentication screens
│   ├── main_tab/             # Main navigation
│   ├── meal_planner/         # Meal planning screens
│   ├── photo_progress/       # Progress photo screens
│   ├── profile/              # User profile screens
│   ├── sleep_tracker/        # Sleep tracking screens
│   └── workout_tracker/      # Workout tracking screens
└── dev_lib/                  # Custom packages
    └── calendar_agenda/      # Custom calendar component
```

## 🎨 Design System

### Colors
The app uses a beautiful gradient-based color system:
- **Primary Colors**: Blue gradient (`#92A3FD` to `#9DCEFF`)
- **Secondary Colors**: Purple-pink gradient (`#C58BF2` to `#EEA4CE`)
- **Neutral Colors**: Black (`#1D1617`), Gray (`#786F72`), Light Gray (`#F7F8F8`)

### Typography
- **Font Family**: Poppins
- **Weights**: Regular (400), Medium (500), Bold (700)

### Components
All UI components follow Material Design principles with custom styling and gradient effects.

## 📱 Dependencies

### Core Dependencies
- **flutter**: Flutter SDK
- **cupertino_icons**: iOS-style icons
- **intl**: Internationalization support

### UI Components
- **carousel_slider**: Image carousels and sliders
- **fl_chart**: Beautiful charts and graphs
- **simple_animation_progress_bar**: Animated progress indicators
- **simple_circular_progress_bar**: Circular progress indicators
- **animated_toggle_switch**: Animated toggle switches
- **dotted_dashed_line**: Decorative line elements
- **readmore**: Expandable text widgets

### Custom Packages
- **calendar_agenda**: Custom calendar component (local package)

## 🏗️ Architecture

The app follows a clean architecture pattern with:
- **View Layer**: UI components and screens
- **Widget Layer**: Reusable UI components
- **Common Layer**: Shared utilities and extensions
- **Custom Packages**: Specialized components like calendar

## 📖 Documentation

For detailed API documentation, see:
- [Common Utilities API](docs/COMMON_API.md)
- [Widget Components API](docs/WIDGETS_API.md)
- [View Components API](docs/VIEWS_API.md)
- [Calendar Agenda API](docs/CALENDAR_API.md)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Flutter team for the amazing framework
- All the package contributors
- Design inspiration from modern fitness apps
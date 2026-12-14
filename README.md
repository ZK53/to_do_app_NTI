# To Do App (Flutter)

A Flutter mobile to-do application with authentication, profile management, and task management features. The app connects to a REST API to register users, sign them in, load profile data, and create, view, update, and delete tasks.

## Overview

**To Do App** is a Flutter project built around a simple task workflow:

- Users start on a splash screen while the app determines the initial route.
- First-time users are shown an onboarding screen, then directed to login.
- Authenticated users are taken directly to the home screen.
- After signing in, users can manage their profile and personal task list.

The project uses a screen-based structure with service classes for API communication and local token persistence with `SharedPreferences`.

## Features

### App Flow
- Splash screen on launch.
- First-launch onboarding screen ("Let's Start").
- Initial route resolution based on:
  - first app launch status,
  - saved access token availability.

### Authentication
- User registration with username and password.
- User login with username and password.
- Token-based authenticated requests using a Bearer access token.
- Access and refresh tokens saved locally with `SharedPreferences`.
- Logout with local token cleanup.

### Profile
- Fetch and display current user data.
- Update profile username.
- Pick a new profile image from the device gallery (used when submitting profile updates).
- Change password (current password, new password, confirmation).

### Tasks
- Fetch the authenticated user's task list.
- Display tasks on the home screen.
- Empty-state UI when no tasks are available.
- Create a new task with:
  - title (required),
  - description (optional),
  - date and time (optional).
- Edit an existing task.
- Delete a task with confirmation dialog.
- Pull-style refresh of task/user data by reloading after navigation actions (e.g., after add/edit/profile update).

### UI / UX
- Responsive layout using `flutter_screenutil`.
- Custom reusable UI components (button, text field, date/time picker).
- SVG and image assets for branding and screen visuals.
- Material-based UI with a custom font family (`LexendDeca`).

## Technologies & Packages

| Category | Details |
|---|---|
| Framework | Flutter |
| Language | Dart |
| SDK Constraint | `^3.12.2` (from `pubspec.yaml`) |
| Networking | `dio` |
| Local Storage | `shared_preferences` |
| Responsive UI | `flutter_screenutil` |
| Date/Time Formatting | `intl` |
| Image Selection | `image_picker` |
| SVG Rendering | `flutter_svg` |
| Icons | `cupertino_icons` |
| Linting | `flutter_lints` (dev dependency) |

## Architecture & Project Organization

The codebase follows a **simple layered structure** organized by responsibility:

- **`screens/`**: UI screens and screen-level state (`StatefulWidget` + `setState`).
- **`services/`**: API-facing business logic for auth, profile, and tasks.
- **`models/`**: Data models (`UserModel`, `TaskModel`) with JSON parsing helpers.
- **`core/`**: Shared utilities and infrastructure:
  - `network/`: API base URL/endpoints and a generic Dio helper.
  - `cache/`: SharedPreferences helper/key definitions.
  - `helper/`: app initialization and navigation utilities.
  - `components/`: reusable UI widgets.
  - `utils/`: app colors.

### State Management
- No external state management package is used.
- State is managed locally in screens using Flutter's built-in `setState`.

### Networking
- The app uses `Dio` for HTTP requests.
- The API base URL is configured in `lib/core/network/end_points.dart`.
- Service classes (`AuthService`, `ProfileService`, `TaskService`) perform feature-specific API calls.
- A generic `ApiHelper` also exists in `core/network/api_helper.dart` with request helpers and token-refresh handling logic.

### Authentication & Session Handling
- On app start, `main.dart` initializes Flutter bindings and loads saved tokens via `AuthService.loadTokens()`.
- `RootWidget` determines the first screen using `AppInitialization`:
  - `LetsStartScreen` for first launch,
  - `HomeScreen` when an access token is present,
  - `LoginScreen` otherwise.
- Tokens are stored in `SharedPreferences` under `access_token` and `refresh_token`.

## Project Structure

```text
lib/
├── core/
│   ├── cache/
│   │   ├── cache_helper.dart          # SharedPreferences wrapper utility
│   │   └── cache_keys.dart            # Cache key constants
│   ├── components/
│   │   ├── custom_button.dart         # Reusable button widget
│   │   ├── custom_date_time_picker.dart # Date/time picker field
│   │   ├── custom_svg.dart            # SVG asset wrapper widget
│   │   └── custom_text_field.dart     # Reusable text field widget
│   ├── helper/
│   │   ├── app_initialization.dart    # First-launch/auth route decision logic
│   │   ├── navigation.dart            # Navigation helper methods
│   │   └── root_widget.dart           # Startup routing widget
│   ├── network/
│   │   ├── api_helper.dart            # Generic Dio client/helper
│   │   └── end_points.dart            # API base URL and endpoint paths
│   └── utils/
│       └── colors.dart                # App color constants
├── models/
│   ├── task_model.dart                # Task data model
│   └── user_model.dart                # User data model
├── screens/
│   ├── add_task_screen.dart           # Create task UI
│   ├── change_password_screen.dart    # Change password UI
│   ├── edit_task_screen.dart          # Edit/delete task UI
│   ├── home_screen.dart               # Task list/home UI
│   ├── lets_start_screen.dart         # Onboarding screen
│   ├── login_screen.dart              # Login UI
│   ├── profile_screen.dart            # Profile menu/user info UI
│   ├── register_screen.dart           # Registration UI
│   ├── splash_screen.dart             # Splash UI
│   └── update_profile_screen.dart     # Update profile UI
├── services/
│   ├── auth_service.dart              # Auth API calls and token storage
│   ├── profile_service.dart           # Profile API calls
│   └── task_service.dart              # Task API calls
└── main.dart                          # App entry point
```

Other relevant directories:

```text
assets/
├── fonts/LexendDeca/                  # LexendDeca font files
└── images/                            # App images and SVG assets
    ├── auth/
    ├── dropdown/
    └── profile/
```

## Getting Started

### Prerequisites
- Flutter SDK installed (compatible with Dart SDK `^3.12.2` as defined in `pubspec.yaml`)
- An Android/iOS emulator or a physical device
- Internet access (the app calls a remote API)

### Installation
1. Clone the repository:
   ```bash
   git clone <your-repository-url>
   cd to_do_app_NTI
   ```

2. Install dependencies:
   ```bash
   flutter pub get
   ```

## Configuration

### API Configuration
- The API base URL is currently hardcoded in:
  - `lib/core/network/end_points.dart`
- Current configured base URL:
  - `https://ntitodo-production-8a7f.up.railway.app/api/`

### Environment Variables / Secrets
- No `.env` file or secret key configuration was found in the project.
- No API keys or private credentials should be added to the README or committed to source control.

### Assets & Fonts
- Image assets are declared under `assets/images/` in `pubspec.yaml`.
- The `LexendDeca` font family is declared in `pubspec.yaml` and used as the app theme font.

## How to Run

Run the app using the standard Flutter workflow:

```bash
flutter pub get
flutter run
```

To run on a specific device (example):

```bash
flutter devices
flutter run -d <device_id>
```

## API Endpoints Used (from source code)

The app is configured to use the following endpoint paths (relative to the configured base URL):

| Purpose | Endpoint |
|---|---|
| Login | `login` |
| Register | `register` |
| Refresh token | `refresh_token` |
| Change password | `change_password` |
| Get user data | `get_user_data` |
| Update profile | `update_profile` |
| Delete user (defined in endpoints) | `delete_user` |
| Create task | `new_task` |
| Tasks (base path for update/delete) | `tasks` |
| Get my tasks | `my_tasks` |

> Note: Endpoint constants are defined in code; not every defined endpoint is necessarily used by a screen in the current UI.

## Notes / Implementation Details

- The app entry point is `lib/main.dart`, which initializes token loading before running the app.
- `RootWidget` shows a splash screen briefly before routing to the appropriate screen.
- Task creation/editing supports sending `title`, `description`, `date`, and `time` to the API.
- The task service supports image upload in API calls, but the current add/edit task screens do not include an image picker for tasks.
- The add/edit task screens include a "Group" dropdown UI, but the selected group is not sent to the task API in the current implementation.

## Testing

A basic widget test file exists at `test/widget_test.dart`. If you want to run tests locally:

```bash
flutter test
```

> Note: Test results may depend on environment and app state/mocking because some screens trigger asynchronous service calls.

## License

No license file was found in this repository.

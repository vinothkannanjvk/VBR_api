# Connecting VBR Flutter Mobile App & Admin Panel to the Backend API

Per project requirements, no `.dart` source files in `/Users/vinothkannan/Documents/Flutter/VBR` were modified directly. Use the configuration below when wiring `lib/core/constants/api_constants.dart`, `lib/core/services/api_service.dart`, and `lib/core/services/admin_api_service.dart` to read from compile-time environment variables (`String.fromEnvironment`) without hardcoding secrets or tokens.

---

## 1. Environment-Driven `ApiConstants` (`lib/core/constants/api_constants.dart`)

Replace the hardcoded `baseUrl` with `String.fromEnvironment`:

```dart
class ApiConstants {
  static const String baseUrl = String.fromEnvironment(
    'API_BASE_URL',
    defaultValue: 'http://localhost:4000/api/v1',
  );

  // Mobile Auth & App Config
  static const String authLoginEndpoint = '/auth/login';
  static const String authRegisterEndpoint = '/auth/register';
  static const String authForgotPasswordEndpoint = '/auth/forgot-password';
  static const String authRefreshEndpoint = '/auth/refresh';
  static const String authLogoutEndpoint = '/auth/logout';
  static const String appConfigEndpoint = '/app/config';
  static const String appPreferencesEndpoint = '/app/preferences';

  // Mobile Feeds & Public Content
  static const String predictionsEndpoint = '/predictions';
  static const String resultsEndpoint = '/results';
  static const String resultProofsEndpoint = '/results/proofs';
  static const String vipNumbersEndpoint = '/vip';
  static const String monthlyFollowEndpoint = '/monthly-follow';
  static const String notificationsEndpoint = '/notifications';
  static const String contentEndpoint = '/content';

  // Admin Auth & Endpoints
  static const String adminAuthLoginEndpoint = '/admin/auth/login';
  static const String adminAuthRefreshEndpoint = '/admin/auth/refresh';
  static const String adminAuthLogoutEndpoint = '/admin/auth/logout';
  static const String adminDashboardEndpoint = '/admin/dashboard';
  static const String adminDashboardUsersEndpoint = '/admin/dashboard/users';
  static const String adminVipEndpoint = '/admin/vip';
  static const String adminResultsEndpoint = '/admin/results';
  static const String adminMonthlyFollowEndpoint = '/admin/monthly-follow';
  static const String adminNotificationsEndpoint = '/admin/notifications';
  static const String adminContentEndpoint = '/admin/content';
  static const String adminSettingsEndpoint = '/admin/settings';
  static const String adminPredictionsEndpoint = '/admin/predictions';
  static const String adminRolesEndpoint = '/admin/roles';
  static const String adminUploadsEndpoint = '/admin/uploads';

  static const int connectTimeout = 30000;
  static const int receiveTimeout = 30000;
}
```

---

## 2. Running Local vs Production Builds

- **Local Development (Mobile & Admin Web)**:
  ```bash
  # Uses defaultValue: http://localhost:4000/api/v1
  flutter run

  # Android Emulator (maps host localhost to 10.0.2.2)
  flutter run --dart-define=API_BASE_URL=http://10.0.2.2:4000/api/v1
  ```

- **Production Build (Shared Azure Gateway `/testapp/api/v1`)**:
  ```bash
  flutter build web --release \
    --dart-define=API_BASE_URL=https://app-service-api-c3hwa9dpeggseyb5.centralindia-01.azurewebsites.net/testapp/api/v1

  flutter build apk --release \
    --dart-define=API_BASE_URL=https://app-service-api-c3hwa9dpeggseyb5.centralindia-01.azurewebsites.net/testapp/api/v1
  ```

---

## 3. Bearer Token & Envelope Notes

- All API responses (except `/health` and `/health/db`) return the unified envelope:
  ```json
  {
    "success": true,
    "statusCode": 200,
    "data": { ... },
    "timestamp": "2026-11-28T11:00:00.000Z",
    "path": "/api/v1/..."
  }
  ```
- Attach `Authorization: Bearer <accessToken>` in `ApiService` and `AdminApiService` request modifiers after login; unwrap `res.body['data']` when hydrating Flutter models.
- Never embed JWT secrets, database URLs, or Azure Storage connection strings inside Flutter code.

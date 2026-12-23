# Currency Converter

A simple Flutter currency converter that converts a USD amount to INR using a fixed conversion rate of **80 INR per USD**.

This project demonstrates basic Flutter state management, text input, custom Material and Cupertino UI widgets, and responsive layout across platforms.

## Features

- Enter a USD amount
- Convert it to INR
- Display the converted amount with up to three decimal places
- Material UI implementation
- Cupertino UI implementation

## Project Structure

- `lib/main.dart` - Application entry point and app configuration
- `lib/currency_converter_material_page.dart` - Material Design converter page
- `lib/currency_converter_cupertino_page.dart` - Cupertino-style converter page
- `test/widget_test.dart` - Flutter widget tests

## Getting Started

### Prerequisites

- Flutter SDK
- A supported Flutter device or emulator

### Installation

1. Clone the repository:

   ```bash
   git clone <repository-url>
   cd currency_converter
   ```

2. Install dependencies:

   ```bash
   flutter pub get
   ```

3. Run the app:

   ```bash
   flutter run
   ```

## Testing

Run the widget test suite with:

```bash
flutter test
```

## Conversion Formula

```text
INR = USD amount x 80
```

The exchange rate is currently hard-coded for practice purposes and is not a live market rate.



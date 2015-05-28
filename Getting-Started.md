## Setup

- create a `debug.properties` file at the root of the repository
- add your [Parse](https://parse.com/) project credentials

```
parseApplicationId=XXXXXX
parseClientSecret=XXXXXX
```

- sync with Gradle

## Building

Press `CTRL+R` (Run) in Android Studio to build and deploy the app.

From the command line:

```
./gradlew assembleDebug
```
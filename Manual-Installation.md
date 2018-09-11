## Manual Installation

If `react-native link` doesn't work for you, you can manually add the following lines of code to your app.

### Android

In `android/settings.gradle`:

```java
include ':react-native-snackbar'
project(':react-native-snackbar').projectDir = new File(rootProject.projectDir, '../node_modules/react-native-snackbar/android')
```

In `android/app/build.gradle`:

```java
dependencies {
    ...
    compile project(':react-native-snackbar')
}
```

In `android/app/java/your.package.name/MainApplication.java`:

```java
import com.azendoo.reactnativesnackbar.SnackbarPackage;  // <- add this

...

    @Override
    protected List<ReactPackage> getPackages() {
      return Arrays.<ReactPackage>asList(
          new MainReactPackage(),
          new SnackbarPackage() // <- add this
      );
    }
```

### iOS

In your terminal from your app's directory:

```bash
cd ios
pod install
```

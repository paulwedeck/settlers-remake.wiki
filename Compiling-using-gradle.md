### Check out the repository
```
git clone https://github.com/jsettlers/settlers-remake.git
```

### Download and set up Android SDK
* Download the Android SDK
* Create a new file called `local.properties`:
```
sdk.dir=<path to where you put your android sdk>
```

### Run
```
./gradlew run
```
You can also use `runMapCreator` to start the map creator.

In this configuration, all maps including the test maps are available to be played.

Run on your Android device:
```
./gradlew runAndroid
```

### Build the release
```
./gradlew :assembleDist
```
You will find the zip files in /build/distributions

The maps in the `maps/release` directory are packed into the release ZIP and the Android APK package.

# Using IntelliJ / Android studio
You should first follow the above steps until you can run the application.

You need to download [IntelliJ IDEA](https://www.jetbrains.com/idea/) or [Android Studio 2.0](http://developer.android.com/sdk/index.html).

Start it. When prompted about the project directory, point it to where you cloned our repository to.

You should follow our guide to set up code formatting.

### Limitations / Problems

While many of our projects are compatible to Java 1.7 (thanks to Android) the tests all allow for Java 1.8 to be used. IntelliJ does not support different source compatibilities for tests and java files. Simply ignore the compatibility errors for now.

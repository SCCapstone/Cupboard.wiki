# Code Style:

We will use an indentation of 2 spaces. You must change your editor settings to adhere to this.

**Webstorm**:
```
File > Settings > Editor > Code Style > Javascript
Tab Size: 2
Indent: 2
Continuation Indent: 2
```

# Github Related:

### Downloading your remote branch to local:
``` shell
git fetch <remote> <rbranch>:<lbranch> 
git checkout <lbranch>
```
`<rbranch>` is the remote branch or source ref and `<lbranch>` is the as yet non-existent local branch.

# Gradle and APK: 

* [Generating Signed APK](https://facebook.github.io/react-native/docs/signed-apk-android.html)
* [Generating Unsigned APK](https://stackoverflow.com/questions/35283959/build-and-install-unsigned-apk-on-device-without-the-development-server)

### Adding new react-native-firebase modules:
Make sure you run `./gradlew.bat clean` in your android folder before attempting to build.

### Gradle wont build signed APK:
Append this in your `android/app/build.gradle`
```gradle
buildTypes {
    release {
        signingConfig signingConfigs.release
    }
}
```

### Failed to capture snapshot of input files for task 'bundleReleaseJsAndAssets' during up-to-date check:
**DON'T MIX TERMINALS.** Powershell can not, and will not, understand what a symbolic link is (that has been created by bash terminal). In order to fix this you will have to delete `node_modules` folder and run `npm install` from within Powershell (unless you can get the `JAVA_HOME` env variable working on the bash terminal). **STICK TO ONE TERMINAL.**

# React & React-native

* [Built in component methods](http://buildwithreact.com/article/component-lifecycle)
* [Passing data backwards in react-navigation](https://github.com/react-community/react-navigation/issues/1617#issuecomment-323831271)
* [Hiding the keyboard](https://stackoverflow.com/questions/29685421/react-native-hide-keyboard)
Welcome to the android-progressbar-master wiki!
### Gradle
This library now works with gradle and available on the central maven repository. Just add the following repository to your settings.gradle.kts:

    dependencyResolutionManagement {
		repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
		repositories {
			mavenCentral()
			maven(url = "https://jitpack.io")
		}
	}

Then in your app build.gradle:

    dependencies {
        // other repos ...
         implementation("com.github.nzdeveloper009:android-progressbar-master:1.0.0")
    }

### Where can I find some example code? / How do I use this?
You can find the general usage with all the possibilities here: [Usage](https://github.com/nzdeveloper009/android-progressbar-master/wiki/Usage)

If you want some examples that you can copy&paste then check this page: [Examples](https://github.com/nzdeveloper009/android-progressbar-master/wiki/Examples)
### How do I contribute? / I found a bug!
See the following page for more information [How To Contribute](https://github.com/nzdeveloper009/android-progressbar-master/wiki/How-To-Contribute).
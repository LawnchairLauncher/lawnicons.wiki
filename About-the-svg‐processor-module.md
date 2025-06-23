The [`svg-processor` module](https://github.com/LawnchairLauncher/lawnicons/blob/develop/svg-processor) does a few things:

* Converts SVGs to Android vector drawables ([`SvgFilesProcessor.kt`](https://github.com/LawnchairLauncher/lawnicons/blob/develop/svg-processor/src/main/kotlin/app/lawnchair/lawnicons/helper/SvgFilesProcessor.kt)),
* Creates the `drawable.xml` icon pack index, the fallback `grayscale_icon_map.xml` for themed icons in older Lawnchair versions, and moves the existing `appfilter.xml` file to the proper `res` directory ([`ConfigProcessor.kt`](https://github.com/LawnchairLauncher/lawnicons/blob/develop/svg-processor/src/main/kotlin/app/lawnchair/lawnicons/helper/ConfigProcessor.kt)), and
* Create an appfilter difference file (`appfilter_diff.xml`) used by the "New icons" screen ([`AppfilterDiffCreator.kt`](https://github.com/LawnchairLauncher/lawnicons/blob/develop/svg-processor/src/main/kotlin/app/lawnchair/lawnicons/helper/AppfilterDiffCreator.kt)).

All tasks are executed when there is [a change in `app/assets/appfilter.xml` or  the `svgs` directory](https://github.com/LawnchairLauncher/lawnicons/blob/develop/svg-processor/build.gradle.kts).

## Running `svg-processor` manually
To manually run `svg-processor`, do the following steps:

For Windows CMD:
```sh
gradlew.bat svg-processor:run
```

For PowerShell or Mac/Linux:
```sh
./gradlew svg-processor:run
```
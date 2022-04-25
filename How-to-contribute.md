
## Configuring the deployment ID

First rename the `deployment.properites.example` in the root of the project.

```
mv deployment.properties.example deployment.properties
```

Open the resultant file and replace the `INSERT_DEPLOYMENT_ID_HERE` with your deployment id from your Web Messaging deployment. This is necessary to run the tests as well as the sample application.

## Android Studio Settings

For linting these Android Studio settings can assist.

File -> Manage IDE Settings -> Import Settings -> `./android-studio-settings.zip` (repo root folder)

## Xcode Version Dependency

Currently, Xcode 12 is required to build the iOS dependencies correctly. This KMM Application uses CocoaPods to manage its iOS dependencies. There is currently a known issue with Kotlin versions 1.5, CocoaPods for dependency management, and Xcode 13. This issue results in the execution of the cinterop tasks for the dependent pods producing a fatal `TaskExecutionException` as discovered here: https://kotlinlang.slack.com/archives/C3SGXARS6/p1635262123074100.


## Configuring the deployment ID

The Messenger Transport tests and testbed apps are dependent upon an indentifier provided by your Genesys Cloud Web Messaging deployment. This ID is configured in the project's `deployment.properties` file.

First rename the `deployment.properites.example` in the root of the project.

```
$ cp deployment.properties.example deployment.properties
```

Open the resultant `deployment.properties` file and replace the `INSERT_DEPLOYMENT_ID_HERE` placeholder with the deployment ID from your Web Messaging deployment.

## Android Studio Settings

For linting, these settings can be imported into Android Studio.

File -> Manage IDE Settings -> Import Settings -> `./android-studio-settings.zip` (repo root folder)

## Xcode

Xcode 13 is required to build the iOS SDK. The recommended minimum version of Xcode is 13.3.

## CocoaPods

This project integrates with the [CocoaPods dependency manager](https://cocoapods.org) for the iOS platform and also uses the [cocoapods-generate](https://github.com/square/cocoapods-generate) plugin. Please follow the instructions in the kotlinlang documentation to [Set up the environment to work with CocoaPods](https://kotlinlang.org/docs/native-cocoapods.html#set-up-the-environment-to-work-with-cocoapods).

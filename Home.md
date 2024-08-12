# Making a release

## Update the build file

Open the `app/build.gralde` file and update it as followings:

* Increase `versionCode` by one
* Update `versionName` to `1.1` or `2.0`, for example.

## Generate signed bundle

1. Open Android Studio and select **Build > Generate Signed Bundle / APK...**
1. When a dialog opens, follow the instruction to create a keystore if not exists.
1. When asked to choose a build variant, choose `closedTesting` if the bundle is for Internal Testing or Closed Testing (on Google Play)
1. By default, the bundle is generated here: `<project-root>/app/closedTesting/app-closedTesting.aab`

## Create a Git tag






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
This command will create a local tag named “7_1-0”, which means that the `versionCode` build variable is set to `7` and the `versionName` is set to `1.0`.

`$ git tag -a “7_1-0” -m “Set versionCode to make a release for Closed testing”`

Then, push the changes to remote repo or GitHub:

`$ git push origin main`
`$ git push --tags origin`

## Upload the bundle to Google Play

1. Sign into Google Play
1. Under the **Release** section on the left, choose **Testing > Internal testing** then click on the **Create new release** button.
1. Follow the instructions including uploading the generated signed bundle. It may takes several days before the app is approved. However, the app can still be shared to trusted testers in the mean time.





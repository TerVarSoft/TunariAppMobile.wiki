ionic run android --device
ionic build android
ionic resources
ionic platform rm android
ionic platform add https://github.com/apache/cordova-android.git#master

Licencias:
mkdir "%ANDROID_HOME%\licenses"
echo |set /p="8933bad161af4178b1185d1a37fbf41ea5269c55" > "%ANDROID_HOME%\licenses\android-sdk-license"

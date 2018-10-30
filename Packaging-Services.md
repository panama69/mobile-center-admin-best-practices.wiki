# Packaging Services
Mobile Center works with both packaged and non-packaged mobile apps. Packaging is an instrumentation method that injects the MC intercept library into the application bundle and also re-signs the app with proper credentials. The advantage of using packaged apps is to provide better object recognition for record/replay as well as additional sensors simulations (photo, fingerprint, etc.).

After you upload an app to Mobile Center, the server automatically attempts to package the app. This provides users with the option of selecting either a packaged app or the original version when running a test. To enable this functionality of automatic app packaging and signing by MC, the administrator needs to set up the packaging and signing services.

The packaging service is also used during the upgrade process, when the existing app being upgraded with latest version of the instrumentation library.

General information about packaging services, including manual procedure for packaging the apps is explained here: [App packaging and signing services](https://admhelp.microfocus.com/mobilecenter/en/latest/Content/_lp_prepare_your_app_for_upload.htm)

## Android Packaging
By default, the Android packaging service is installed together with Mobile Center Server. It does not require any special configuration but it can impact overall performance of MC Server machine since the packaging service is a Java process which runs on the server.

## iOS Packaging
The packaging procedure for iOS apps is slightly different. First, due to Apple constraints, the packaging procedure for IOS apps can only be done on OSX, so there is a requirement for Mac machine and XCode environment.

Secondly, Apple Developer Certificate and Provisioning Profile must be used. In an iOS application's bundle, you'll find the Entitlements.plist, which is a list of capabilities that an application allows.  When signing your application using a certificate intended for distribution, the signing utility will not allow an entitlement with get-task-allow set to YES.  This is because get-task-allow is what allows the MC library to connect to a process, and Apple does not want that on apps meant for distribution. Therefore, a Development Certificate and Provisioning profile for Development must be used.

Those parameters should be configured in /conf/packager.properties file on the Mac machine where the packager service is installed. For installation instructions, see [MC Automatic Packaging Service](https://admhelp.microfocus.com/mobilecenter/en/latest/Content/AutomaticPackagingService.htm).

Once the MC iOS packaging service is installed, you can also access it via a browser using the URL: http://<MAC_MACHINE_ADDR>:<PORT>/instrumentation/index.html (use Chrome in order to allow the download functionality of the packaged app).
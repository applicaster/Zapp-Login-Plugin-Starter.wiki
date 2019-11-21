## Getting Started

### Installation

Clone the project from github, cd to the Android folder, and open in Android Studio.

Project consists of two modules:

* `starter-kit` - library module that show sample implementation of Login Plugin based on Content Access Manager framework;

* `sample-app` - launchable application module that manually invokes `starter-kit`;

During the regular flow Plugin instance should be initialized by the Applicaster SDK, but for demo and development purposes it is possible to emulate this flow manually:

For more detailed info see [MainActivity code](https://github.com/applicaster/Zapp-Login-Plugin-Starter/blob/master/Android/sample-app/src/main/java/com/applicaster/cam/starterkit/MainActivity.kt).

### Structure

To enable Content Access Manager communication you should implement `ICamContract` interface and provide implementation for all methods.

Following code demonstrates mock implementation of `ICamContract`: [MockCamContract](https://github.com/applicaster/Zapp-Login-Plugin-Starter/blob/master/Android/starter-kit/src/main/java/com/applicaster/cam/starterkit/cam/MockCamContract.kt)

After creation of `ICamContract` implementation you can start CAM flow using following call: `ContentAccessManager.onProcessStarted(camContract, context)`

[SampleLoginPlugin](https://github.com/applicaster/Zapp-Login-Plugin-Starter/blob/master/Android/starter-kit/src/main/java/com/applicaster/cam/starterkit/SampleLoginPlugin.kt) is a sample of  Applicaster login plugin which is added as plugin screen and hook screen. Instance of this class will be created and called by the Applicaster SDK.  Generally this class is entry-point to Login plugin and communication bridge between Applicaster SDK and login plugin.
Implemented behaviour is just sample of CAM usage, inheritance and interfaces can be modified or removed. 

[ContentAccessService](https://github.com/applicaster/Zapp-Login-Plugin-Starter/blob/master/Android/starter-kit/src/main/java/com/applicaster/cam/starterkit/ContentAccessService.kt) is a sample class that is responsive for communication between login plugin (such as `SampleLoginPlugin`) and `ICamContract`.

`SampleLoginPlugin` and `ContentAccessService` are not strictly necessary and could be easily replaced with your own custom implementation.

### Samples for plugin publishing:
* [Sample Zapp manifest](https://github.com/applicaster/Zapp-Login-Plugin-Starter/blob/master/Android/starter-kit/plugin-manifest.json)
* [Sample image assets for Zapp (you should follow the same naming)](https://github.com/applicaster/Zapp-Login-Plugin-Starter/blob/master/Android/starter-kit/android.zip)
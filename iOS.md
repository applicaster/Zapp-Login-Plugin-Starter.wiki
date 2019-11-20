## Getting Started

### Installation

Clone the project from github, cd to the iOS folder, and type `pod install`.

Inside iOS folder there are:

* `Content Access Plugins Starter Kit` - pod that shows sample implementation of Login Plugin based on Content Access Manager framework;

* `StarterKitPluginSample` - sample app which uses the sample pod

### Structure

To enable Content Access Manager communication you should implement `CAMDelegate` interface and provide implementation for all methods.

Following code demonstrates mock implementation of `CAMDelegate`: [CAMStarterKitLoginPlugin](https://github.com/applicaster/Zapp-Login-Plugin-Starter/blob/master/iOS/Content%20Access%20Plugins%20Starter%20Kit/Classes/CAMStarterKitLoginPlugin.swift)

### Samples for plugin publishing:
* [Sample Zapp manifest](https://github.com/applicaster/Zapp-Login-Plugin-Starter/blob/master/iOS/manifest_ios.json)
* [Sample image assets for Zapp (you should follow the same naming)](https://github.com/applicaster/Zapp-Login-Plugin-Starter/blob/master/iOS/ios-assets-sample.zip)

# Getting Started

## Installation
Clone this project from GitHub, cd to QuickBrick folder and run `yarn` to install dependencies. Run `yarn zapplicaster prepare -a <app_version_id>`. This will populate the development-app folder with your quick brick app. Then start the react-native packager by running `yarn start`. Please refer to the [documentation](https://github.com/applicaster/QuickBrick/blob/master/DOCS/plugin-setup.md) to run your app for Samsung or tvOS development.

## Structure
Starter-kit is a library module that show sample implementation of Login Plugin based on QuickBrick;
Project consists of two modules (screens):
* Traditional Login Screen;
* Second Screen Activation, which uses QR code for logging in.

Screens could be used separately, but feel free to unite them with your own custom implementation.

## Plugin publishing
Project contains sample plugin manifest and package.json files. Follow guidelines in the code in order to create and publish your Login Plugin.
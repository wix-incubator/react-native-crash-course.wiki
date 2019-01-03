# It all starts with Navigation (React Native Navigation)

Every app starts with navigation. In this section, we are going to build the skeleton of our app using [react-native-navigation](https://github.com/wix/react-native-navigation). React-native-navigation is an open source project created by wix mobile team. It is now the top open source project by Wix with almost 10k stars.  As opposed to other popular JS navigation solutions for react-native, RNN is a 100% native navigation solution with a simple cross-platform JS API. This tutorial will help you to learn the basics and feel more comfortable diving into the more complex features and API. You can view the full documentation [here](https://wix.github.io/react-native-navigation/#/).

Here is the outline of what we are going to build in this section:
![app skelaton](https://github.com/wix-playground/wix-mobile-crash-course/blob/master/assets/blogSkelaton.png)

* We will create a `PostsList` screen.
* Pressing on a post will push the `ViewPost` screen
* From the `ViewPost` screen, we can delete the post and go back to the posts list.
* From the list, we also have an option to open a modal with the `AddPost` screen.
* From the `AddPost` screen, we can cancel or save and go back to the posts list.

## Installation
We will start with a simple react-native init project. You can follow react-native [getting started guide](https://facebook.github.io/react-native/docs/getting-started) (choose "Building projects with Native Code") to make sure that you have all dependencies installed. If this is not the first time you are creating a react-native project just go to your terminal and run:
```
react-native init wixMobileCrashCourse
cd wixMobileCrashCourse
```
To run the project you will need to run:
```
react-native run-ios
react-native run-android
```
You should see your new app running on your simulators:

<img src="https://github.com/wix-playground/wix-mobile-crash-course/blob/master/assets/react%20native%20init.png" align="center" width="80%" >

Now It’s time to install `react-native-navigation`. As react-native-navigation is a native navigation library - integrating it into your app will require editing native files. Follow the installation guides in the [documentation](https://wix.github.io/react-native-navigation/#/docs/Installing).
Make sure that your app is still running on both simulators and that you are not getting any red screens.

## Adding the Screens






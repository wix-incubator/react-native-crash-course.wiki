**WIP**

In order to integrate native code to our application, a native module is used.
A native module has a set of javascript functions and implemented natively for each platform

In addition, there is also a Native UI Component that will create a native View that can be used inside the jsx, in a native module (what we will do) we can only create functions

In this example, we will implement a toast mechanism
We will create a module with one function  show(title:) that will display a “native toast” in   and iOS

In Android, we will use the native Android toast command
In iOS, we will use the native UIAlertController

the final code is [here](https://github.com/roiberlin/native-toast-library)

## Setup

Like in the case of creating a react native project there is also a template that creates  react native module called **react-native-create-library**

Open the terminal application on your computer and reach the folder where you want to put your project there 

In order to create the react native module project, we will use the **react-native-create-library** command

We will install the **react-native-create-library** command

`npm install -g react-native-create-library`

And then create our module

`react-native-create-library -—platforms ios,android NativeToastLibrary`

Your new module project should look like this

<img src="https://github.com/wix-playground/wix-mobile-crash-course/blob/master/assets/nativeModuleFolder.png"/>

### Deleting windows platform

Because we are not using windows we will delete it 
We should delete the windows folder in our project and inside the package.json file we should delete the line that contains “react-native-windows” under “peerDependencies”

## Native Android Toast

In order to display Toast in Android, we will use the android Toast object. We will need to get the context - for that we will use `getReactApplicationContext` function

You should open the android folder using android studio

First, make the build process run using the android studio suggestions
(In my case it was changing in the build.gradle file:
classpath value to ‘com.android.tools.build:gradle:2.3.2’
buildToolsVersion to ‘25.0.0’)

In order to prevent name clashes with other native libraries change the package name

* Under java directory rename com.reactlibrary directory to ‘com.reactlibrarynativetoast’
* Also update the files RNNativeToastLibraryModule, RNNativeToastLibraryPackage, AndroidManifest.xml change there com.reactlibrary to com.reactlibrarynativetoast

Now we can add our function

Open RNNativeToastLibraryModule file and add this code

```java
@ReactMethod
public void show(String text) {
Context context = getReactApplicationContext();
Toast.makeText(context,text, Toast.LENGTH_LONG).show();
}
```

@ReactMethod - mark the method as public for react native that can be used in the javascript project

## Native iOS Toast

In iOS, we don’t have toast object but we have UIAlertController that can have similar functionality (using actionSheet style and if we dismiss it after constant time)

Another thing that we need in order to display the UIAlertController is UIViewController we will use the rootViewController of the window for it

You should open RNNativeToastLibrary.xcodeporj using Xcode

You should have an error that xcode doesn’t recognize RCTBridgeModule.h (if not, you can continue to the code section)

In order to fix this issue open the file package.json in the project directory and above the peerDependencies line add

```
"devDependencies": {
   "react-native": "^0.41.2"
 },
```

The version should be the same as in the peerDependencies

Now open terminal and move to the project directory and type `npm install`

When you look at the project directory you can see that a node_modules directory was added

Now return to Xcode 

### Add React Native iOS Project

1. Open Xcode
2. Press on the **RNNativeToastLibrary (1)**  project on top (with blue icon)
3. Choose **Build Pahses (2)**
4. Press on **Link Binary with Libraries (3)** and press on the **plus button (4)**

<img src="https://github.com/wix-playground/wix-mobile-crash-course/blob/master/assets/addRNiosProject.png"/>

5. In the popup window press Add Other… button
6. Choose node_modules -> react-native -> React -> React.xcodeproj

### Add React Native iOS Library

Like in the previous step:
1. Open Xcode
2. Press on the **RNNativeToastLibrary (1)**  project on top (with blue icon)
3. Choose **Build Pahses (2)**
4. Press on **Link Binary with Libraries (3)** and press on the **plus button (4)** 

Now At the popup window choose **libReact.a** (note to choose from ‘React’ target - as in the Image attached)

<img src="https://github.com/wix-playground/wix-mobile-crash-course/blob/master/assets/libReacta.png" />

Build your project (Command + B) and you can see that RCTBridgeModule.h is recognised

## And now to the coding part







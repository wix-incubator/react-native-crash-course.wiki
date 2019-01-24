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

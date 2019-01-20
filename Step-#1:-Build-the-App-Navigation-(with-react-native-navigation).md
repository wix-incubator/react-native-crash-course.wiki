# Step #1: Build the App Navigation (with react-native-navigation) 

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
Inside `src/posts/screens` let’s create three screens (PostsList, ViewPost and AddPost). Each screen will be a very basic component that looks like this:
```js
import React, {Component} from 'react';
import {View, Text, StyleSheet} from 'react-native';

class PostsList extends Component {

  render() {
    return (
      <View style={styles.container}>
        <Text style={styles.text}>PostsList Screen</Text>
      </View>
    );
  }
}

export default PostsList;

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    backgroundColor: '#D3EDFF',
  },
  text: {
    fontSize: 28,
    textAlign: 'center',
    margin: 10,
  }
});
```

We will create a `src/screens.js` file and [register the new screens](https://wix.github.io/react-native-navigation/#/docs/Usage?id=registercomponentscreenid-generator) that we just created. Every screen component in our app must be registered with a unique name before we are able to use it. Here is what our `screens.js` file should look like:
```js
import {Navigation} from 'react-native-navigation';
 
export function registerScreens() {
  Navigation.registerComponent('blog.PostsList', () => require('./posts/screens/PostsList').default);
  Navigation.registerComponent('blog.AddPost', () => require('./posts/screens/AddPost').default);
  Navigation.registerComponent('blog.ViewPost', () => require('./posts/screens/ViewPost').default);
}
```

From our index.js file, we will call registerScreens and [initialize the app layout](https://wix.github.io/react-native-navigation/#/docs/Usage?id=registerapplaunchedlistenercallback) that we want via the setRoot command. The possibilities of the layout API are almost endless and you can compose almost any arbitrary native layout. You can check out all of the [layout types here](https://wix.github.io/react-native-navigation/#/docs/layout-types). We will start with the most simple layout which is based on one stack with one component, our PostsList screen. Here is how the index.js should look like:
```js
import {Navigation} from 'react-native-navigation';
import {registerScreens} from './src/screens';

registerScreens();

Navigation.events().registerAppLaunchedListener(() => {
  Navigation.setRoot({
    root: {
      stack: {
        children: [
          {
            component: {
              name: 'blog.PostsList',
              options: {
                topBar: {
                  title: {
                    text: 'Blog'
                  }
                }
              }
            }
          }
        ],
      }
    }
  });
});
```

We have set the root using one stack with the PostsList component and the top bar title provided in the Options object. You can check the complete Options object format [here](https://wix.github.io/react-native-navigation/#/docs/styling?id=options-object-format).

After refreshing the app, you get the blue PostsList screen.
All the changes described in this section are provided in this [commit](https://github.com/wix-playground/wix-mobile-crash-course/commit/2de9761877a3fa7ed6339daae7d370979da14017).
<img src="https://github.com/wix-playground/wix-mobile-crash-course/blob/master/assets/PostsList.png" align="center" >




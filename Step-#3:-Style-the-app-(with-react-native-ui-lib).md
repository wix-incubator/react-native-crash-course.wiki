> > Previous: [Step #2: Add the App Logic and State Management (with Remx)](https://github.com/wix-playground/wix-mobile-crash-course/wiki/Step-%232:-Add-the-App-Logic-and-State-Management-(with-Remx))

In the previous section, we have finished working on our app logic. But let’s face it, our app looks like... s... In this section, we will make it look stunning with [react-native-ui-lib](https://github.com/wix/react-native-ui-lib) while going over the foundations of this library.

React-native-ui-lib is our open source UI toolset & components library for React Native. It is fully maintainable by the react-native-ui-lib team at Wix. It was designed to enable the user to build and customize his own visual language so it is not specific in any way to Wix.

Wix App, for example, is using a private ui-lib library - wix-react-native-ui-lib as a wrapper around react-native-ui-lib. Most of the components come directly from react-native-ui-lib, and are customized to our purpose and visual language (One App purpose).

<img src="https://github.com/wix-playground/wix-mobile-crash-course/blob/master/assets/ui-lib%20screens%20(1).png" align="center" height="600px">

## Preliminaries
1. Follow [these steps](https://github.com/wix/react-native-ui-lib/wiki/SETUP) to run the ui-lib demo project and play with it for a bit. Go over the Presets, Check out the components and inputs screen, check out the lists and view the Apple music example. 
1. Read this article about layout modifiers: [Easy Layouting with React Native](https://medium.com/the-react-native-log/easy-layouting-with-react-native-b96c4c6fae7) (10 min)
1. Make sure to save [react-native-ui-lib docs](https://z448401921.github.io/react-native-ui-lib/uilib-docs/public/docs/) in your bookmarks.

## Installation

`npm install --save react-native-ui-lib`

React-native-ui-lib is a wrapper around react-native components. It takes a normal react-native component and adds additional capabilities and styling. So we will need to change all of our components imports from react-native to react-native-ui-lib.

[commit](https://github.com/wix-playground/wix-mobile-crash-course/commit/0695bd62bef51709ec9775fb6f4a0630ad82e5e2)

## Styling

Currently, our app is styling each component separately. For example, our style object of the title in the ViewPost screen can look something like this:

```js
title: {
    fontSize: 28,
    fontWeight: Platform.OS === 'ios' ? '300':undefined,
    fontFamily: Platform.OS === 'android' ? 'sans-serif-light':undefined,
    color: '#8d007b',
    textAlign: 'center',
    marginTop: 23
  }
```

This is very bad. Why? It’s very time consuming, we have lots of duplicate code, we don’t have any control over the app style. One of the most important things about creating a visual language is to have strict roles and presets of styling (Color, Typography etc). Consider a large app with multiple developers and designers and everybody will just manually write any style they want for each component. It will be a mess… We will have multiple types of styles cross the app and if we would want to change something (let’s say the size of all of our app titles) we will need to do it on each screen.

Luckily, the UILib already comes with a set of predefined constants and presets. [Colors](https://github.com/wix/react-native-ui-lib/blob/dec607df9c94fd37e3dc6f01b1db6847d24f1155/src/style/colorsPalette.js), [Typography](https://github.com/wix/react-native-ui-lib/blob/dec607df9c/src/style/typography.js), [Shadows](https://github.com/wix/react-native-ui-lib/blob/dec607df9c/src/style/shadows.js) and more. You can easily use it anywhere in your code. It's also very easy to [define your own presets](https://github.com/wix/react-native-ui-lib/wiki/STYLE).

We will use the predefined presets from the ui-lib and refactor our app to use them. There are two ways that we can do it:

1. Importing the presets and spreading them in the style object.
```js
import {Colors, Typography} from 'react-native-ui-lib';
...
title: {
    ...Typography.text40,
    color: Colors.purple10,
    textAlign: 'center',
    marginTop: 23
  },
```
2. Using the ui-lib [modifiers](https://github.com/wix/react-native-ui-lib/wiki/MODIFIERS). As you already read in the preliminaries section, modifiers can be used for layout, but they can also be used for styling. It’s quick, readable and less code. You can check out in the documentation which modifiers can be used on each component. Let’s do a quick refactor and move our app to use modifiers. For example, this is how our ViewPost screen can look (we removed the styles object completely):

```js
import {Button} from 'react-native';
import {View, Text} from 'react-native-ui-lib';
...
class ViewPost extends Component {
  ...

  render() {
    const {title, text} = this.props.post;

    return (
      <View flex spread padding-24>
        <View>
          <Text text30 purple10>{title}</Text>
          <Text text70 dark20 marginT-12>{text}</Text>
        </View>
        <Button
          title="Delete Post"
          onPress={this.onPostDeletePressed}
          color={'red'}
        />
      </View>
    );
  }
}

export default ViewPost;
```

[commit](https://github.com/wix-playground/wix-mobile-crash-course/commit/13d14804630120e38a1d04725cf3959c8ccc1206)

## Refactoring the “Delete” Button

The [Button](https://z448401921.github.io/react-native-ui-lib/uilib-docs/public/docs/Button/) component is a good example of a simple component in the ui-lib. In the [docs](https://z448401921.github.io/react-native-ui-lib/uilib-docs/public/docs/Button/) we can read that It’s wrapping react-native TouchableOpacity component and adding multiple props that we can use. In addition to all the props that we can pass to TouchableOpacity, we can also pass multiple props as described in the docs. It also gives us a default styling that we can easily play with. Let’s refactor our “Delete” button:

```js
<Button
   label="Delete Post"
   text80
   red20
   bg-red70
   fullWidth
   onPress={this.onPostDeletePressed}
/>
```

Here is how our button will look now:

<img src="https://github.com/wix-playground/wix-mobile-crash-course/blob/master/assets/deleteButton.png" align="center" height="600px">

## Refactoring our Text Inputs

Let’s also use the ui-lib TextInput component to achieve a floating placeholder for the title and to open a modal for writing the post text. A good way to work with the ui-lib is to check out the example project, find out what you need and go to the code sample from the docs ([bottom of the page](https://z448401921.github.io/react-native-ui-lib/uilib-docs/public/docs/TextInput/)). Here is how our TextInputs should look like (don’t forget to import them from the ui-lib):

```js
<TextInput
     text70
     containerStyle={{marginBottom: 12}}
     floatingPlaceholder
     placeholder="Add a Catchy Title"
     onChangeText={this.onChangeTitle}
     floatOnFocus
 />
<TextInput
      text70
      floatingPlaceholder
      placeholder="This is the beginning of a great post"
      onChangeText={this.onChangeText}
      Expandable
/>
```

<img src="https://github.com/wix-playground/wix-mobile-crash-course/blob/master/assets/textInputs.gif" align="center" height="600px">

## Refactoring the Posts List

Our app is starting to look decent and the last thing that we need to do is to take care of the post list. We will use the ui-lib [ListItem](https://z448401921.github.io/react-native-ui-lib/uilib-docs/public/docs/ListItem/) component. Let’s update our renderItem function and give our list basic styling:
```js
...

renderItem = ({item}) => (
    <ListItem
      activeBackgroundColor={Colors.purple70}
      activeOpacity={0.1}
      height={77.5}
      onPress={() => this.pushViewPostScreen(item)}
    >
      <ListItem.Part left>
        <Image
          source={{uri: item.img}}
          style={styles.image}
        />
      </ListItem.Part>
      <ListItem.Part middle column containerStyle={[styles.border, {paddingRight: 17}]}>
        <ListItem.Part containerStyle={{marginBottom: 3}}>
          <Text dark10 text70 style={{flex: 1, marginRight: 10}} numberOfLines={1}>{item.title}</Text>
        </ListItem.Part>
        <ListItem.Part>
          <Text style={{flex: 1, marginRight: 10}} text90 dark40 numberOfLines={1}>{item.text}</Text>
        </ListItem.Part>
      </ListItem.Part>
    </ListItem>
  );

  render() {
    return (
      <FlatList
        data={this.props.posts}
        keyExtractor={item => `{key-${item.id}`}
        renderItem={this.renderItem}
      />
    );
  }
}

function mapStateToProps() {
  return {
    posts: postsStore.getPosts()
  };
}

export default connect(mapStateToProps)(PostsList);


const styles = StyleSheet.create({
  image: {
    width: 54,
    height: 54,
    borderRadius: BorderRadiuses.br20,
    marginHorizontal: 14,
  },
  border: {
    borderBottomWidth: StyleSheet.hairlineWidth,
    borderColor: Colors.dark60,
  }
});
```

The [ListItem](https://z448401921.github.io/react-native-ui-lib/uilib-docs/public/docs/ListItem/) component is very flexible and was design to support multiple styles, this is why the renderItem function seems a bit long. It will be great to refactor it and move it into a separated component, you can do it now, or wait for the wix-react-native-ui-lib section. As you probably remember, We talked about the fact that wix-react-native-ui-lib repo is a private repo that wraps the OS ui-lib and adds customization that is only relevant for the Wix App. For example, the api in wix-react-native-ui-lib will look something like this:

```js
<WixListItem 
  title={post.title} 
  subtitle={post.text} 
  thumbnail={{uri: post.img}}
/>
```

Under the hood, it’s using ListItem from the OS ui-lib and applying styling that is only relevant for Wix App.

[commit](https://github.com/wix-playground/wix-mobile-crash-course/commit/40a676203546bba1b4c0890616457d3af814f029)

## Summary and Recap
In this section, we used react-native-ui-lib to redesign our app. We talked about why it’s important to have a strict and consistent design, We got familiar with the ui-lib presets, used modifiers, and refactor our app to use ui-lib components. This is how our app looks like now:

<img src="https://github.com/wix-playground/wix-mobile-crash-course/blob/master/assets/finalApp.gif" align="center" height="600px">

Bear in mind that we only used a very small portion of what this powerful library gives us, but I hope that now you will feel more familiar with the library and it’s docs and could explore the features that it offers on your own. Take your time and play with it a little bit and try to give the app your own look.

-----

## What’s Next

We built an entire app without any Tests!!! Don’t tell uncle bob and let’s add some tests ASAP

* [Step #4: Add E2E Tests (with Detox)](https://github.com/wix-playground/wix-mobile-crash-course/wiki/Step-%234:-Add-E2E-Tests-(with-Detox))











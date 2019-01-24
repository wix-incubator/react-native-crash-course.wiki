- [x] [Step #1: **Build the App Navigation**](https://github.com/wix-playground/wix-mobile-crash-course/wiki/Step-%231:-Build-the-App-Navigation-(with-react-native-navigation))

## What we're going to do

In this section we will enable adding, displaying, and deleting a post with [Remx](https://github.com/wix/remx) - Wix's open source state management library, though you can use any state management solution you'd like (Redux, Mobx, or anything else).

To that end, we are going to:

* Create a Remx store to hold and manage all of our posts' data.
* Write actions that will hold our business logic and invoke the store's getters and setters according to our needs.
* Connect our `PostLists` component to display the data from the store.

## About Remx
When the Wix Mobile Team started to build the Wix App, they took a look at all of the well-known and battle-tested choices mentioned above - Redux, Mobx, Local component state, and others. They felt that a large-scale project that lots of developers from different teams will work on, needs a combination that will take only the pros from each of these methods. And So Remx was born.

Remx takes the redux (flux) architecture and enforces it through a short, simple, clean, strict, and easy to learn API. Almost zero boilerplate! And we think that it's time for you to fall in love with Remx. 

> We are not going to go into the big argument about Redux Vs Mobx Vs other state management solutions. Some of our projects use Redux, some use Mobx, some are even using both. We recommend using our own open source in-house state management library called Remx.

## Preliminaries
* Have no idea what Flux is? Watch the following [video](https://www.youtube.com/watch?v=nYkdrAPrdcw#t=10m10s) (14 min)
* To understand why we created Remx, read this short [documentation](https://github.com/wix/remx#why) (5 min read).
* Watch a talk by Yedidya K explaining the benefits of Remx: [Remx: The Happy Middle](https://www.youtube.com/watch?v=_hLnBlqKrIA) (21:37 min)

# Getting Started
## 1. Install Remx
Go to your terminal and run: `npm install --save remx`

## 2. Create a Remx Store
Create a `posts.store.js` file for your Remx store.
The first thing that we need to decide is how our state will be structured - for simplicity use the following structure, where posts are structured in an array:

```js
{
  "posts": [
    {
      "id": 1,
      "title": "Post 1",
      "author": "Post 1 text",
      "img": "https://picsum.photos/200/200/?image=1"
    },
    {
      "id": 2,
      "title": "Post 2",
      "author": "Post 2 text",
      "img": "https://picsum.photos/200/200/?image=2"
    }
  ]
}
```

> There are many tips for structuring your app state. You can read the following post: [Avoiding Accidental Complexity When Structuring Your App State](https://hackernoon.com/avoiding-accidental-complexity-when-structuring-your-app-state-6e6d22ad5e2a) by Tal Kol.  
Following the tips in this article will probably lead you **not to use arrays** in a real project - indeed, it's not the smartest choice. We're doing it here just to keep our example as simple as possible, and to avoid the need to parse our data.

# Define Your Remx Store

Remx API is super slim and includes only 4 functions, we will use 3 of them in our `posts.store.js` file: state, getters, and setters.

## 3. Create an empty posts array and define the state

**How `remx.state(initialState)` Works**

* The `state` function takes a plain object and makes it observable.
* The state should be defined **inside** the store, and should not be exported. 
* All interactions with the state should be done through **exported** getters and setters. 
* Any change to the state will trigger a re-render of any connected react component that should be effected from the change. So for example if you have a state with two props, A and B, and you have a connected component that is using only prop A, only changes to prop A will trigger a re-render of the component.

Here's what your `posts.store.js` file should look like:

```js
import * as remx from 'remx';
const initialState = {
  posts: []
};
const state = remx.state(initialState);
```
## 4. Add Getters and Setters 

**How `remx.getters(...)` Works**  
* All functions that will **return** parts of the state should be wrapped within the `getters` function 
* The wrapped `getters` functions should be defined inside the same store file and should be exported 
* Remx has an automatic caching mechanism for `getters` for preventing unnecessary renders.

**How `remx.setters(...)` Works**  
* All functions that will **change** parts of the state should be wrapped within the `setters` function
*The wrapped `setters` functions should be defined inside the store and should be exported.

In our example, Because we structured our app with arrays, and exactly in the same way that we are going to display and set our data, our getters and setters will be pretty dumb for now, they will only set the posts and get the posts. 

Bear in mind that we can and we will do much more complex logic inside the getters and setters like parsing the data or manipulating multiple parts of our state. 

Our final storeTopics.js file should look like this:
```js
import * as remx from 'remx';

const initialState = {
  posts: []
};

const state = remx.state(initialState);

const getters = remx.getters({
  getPosts() {
    return state.posts;
  }
});

const setters = remx.setters({
  setPosts(posts) {
    state.posts = posts;
  }
});

export const postsStore = {
  ...getters,
  ...setters
};
```

## Creating our first action

Actions are where we put our imperative business logic, and so we call them by simply invoking them (with arguments if needed). Actions can be asynchronous, and shouldn't return anything (to enforce uni-directional data flow). We don't need any dispatching function because our stores are just plain old JS objects (that we tested separately). So although not a part of the api (there's really nothing special about dispatch anyway), we encourage the separation of actions and stores for low coupling, and to put action files next to the same use-case store files, for high cohesion.

We will create our posts.actions.js file next to our posts.store.js file. The first action will be to fetch our posts from somewhere and update the posts store state with the setter that we just created.
For now, we will “fake” the data that we are going to receive from the server. Our action should look like this:
```js

import {postsStore} from './posts.store';

const posts = [
  {
    id: 1,
    title: 'Post 1',
    text: 'Post 1 text',
    img: 'https://picsum.photos/200/200/?image=977'
  },
  {
    id: 2,
    title: 'Post 2',
    text: 'Post 2 text',
    img: 'https://picsum.photos/200/200/?image=1'
  }
];

export function fetchPosts() {
  postsStore.setPosts(posts);
}
```

## Connecting the Posts List Screen

Now we can connect the PostsList screen to display the posts from our store using `remx.connect` method.
`remx.connect(mapStateToProps)(MyComponent)` connects a react component to the state. This function can optionally take a mapStateToProps function, for mapping the state into props.
If you are used to redux you can keep working with a mapStateToProps but it’s important to understand that you can also just import the store and call the getters straight from your component.

* In componentDidMount, we will use the fetchPosts action that we just created.
* We will create a mapStateToProps function that will use the getter that we created to get the posts. (We can also avoid using mapStateToProps and just call the getter when we need)
* We will connect our component to our mapStateToProps function.
* In the render function, we will add another Text component that will display our posts as raw data (Don’t worry we will convert it to a list really soon)

Here is how our PostList.js should look:
```js
...
import {connect} from 'remx';
import {postsStore} from '../posts.store';
import * as postsActions from '../posts.actions';

class PostsList extends Component {

  static propTypes = {
    componentId: PropTypes.string,
    posts: PropTypes.array
  };

 ...

  componentDidMount() {
    postsActions.fetchPosts();
  }

  ...

  render() {
    return (
      <View style={styles.container}>
        <Text style={styles.text} onPress={this.pushViewPostScreen}>PostsList Screen</Text>
        <Text>{JSON.stringify(this.props.posts)}</Text>
      </View>
    );
  }
}

function mapStateToProps() {
  return {
    posts: postsStore.getPosts()
  };
}

export default connect(mapStateToProps)(PostsList);
```

After refreshing the app we should see the posts raw data:

<img src="https://github.com/wix-playground/wix-mobile-crash-course/blob/master/assets/wiringRemx.png" align="center" height="600px">

All of the changes above can be found on this [commit](https://github.com/wix-playground/wix-mobile-crash-course/commit/04e82c8e8e759951b8bf7f132af05ad45edf2c77).

## Creating our own local server in 30 sec

Let’s spend some time on creating our own local REST api that we will be able to use. It will take us only 30 sec using [Json-server](https://github.com/typicode/json-server).

To install JSON Server run

`npm install -g json-server`

Create a db.json file on the root folder with some initial posts data for example:

```js
{
  "posts": [
    {
      "id": 1,
      "title": "Post 1",
      "author": "Post 1 text",
      "img": "https://picsum.photos/200/200/?image=1"
    },
    {
      "id": 2,
      "title": "Post 2",
      "author": "Post 2 text",
      "img": "https://picsum.photos/200/200/?image=2"
    }
  ]
}
```

We will add to our package json a script that will run our JSON server:

`"fake-server": "json-server --watch db.json"`

Run the fake server

`npm run fake-server`

That is it, we now have our own REST api server, if you will go to http://localhost:3000/posts/1, you'll get our posts.

## Fetching our posts from our server

So now instead of mocking the posts data, we can fetch it in our action from our server.
As we already said, actions can be asynchronous. We will transform our fetchPosts action into an asynchronous function and we will use fetch to [fetch](https://facebook.github.io/react-native/docs/network) the data:

```js
import {postsStore} from './posts.store';

export async function fetchPosts() {
  const response = await fetch('https://localhost:3000/posts');
  const posts = await response.json();
  postsStore.setPosts(posts);
}
```

Refreshing the app, it should display the posts from our fake server.

Remx also has an api for adding a logger that will enable us to log all getter/setter, mapStateToProps and component render calls. Just add the following lines to the index.js file:
`import {registerLoggerForDebug} from 'remx'`
`registerLoggerForDebug(console.log); `

<img src="https://github.com/wix-playground/wix-mobile-crash-course/blob/master/assets/remx-logger.png" align="center">

Adding the logger we can see the full data flow that we currently have in our app. mapStateToProps with 0 posts > PostsList gets rendered > setPosts setters is called setting the posts from the server > mapStateToProps with the new posts > PostsList gets rendered again.

That’s it, we have our remx store and our own fake server and we can continue working on our app logic: Adding Posts, Deleting posts etc.

## Adding Post

We will start by adding our setter in our posts store:

```js
addPost(post) {
    state.posts = [...state.posts, post];
}
```

Normally, a Javascript array's contents are modified using mutative functions like push, unshift, and splice. In our case, react-native FlatList is a pure component so we can’t mutate the state directly. Here is a good link to learn more about [Immutable Update Patterns](https://redux.js.org/recipes/structuringreducers/immutableupdatepatterns). Another option will be to use [FlatList](http://extraData) extraData prop.

We will add our new action:

```js
export async function addPost(post) {
  const response = await fetch('http://localhost:3000/posts', {
    method: 'POST',
    headers: {
      Accept: 'application/json',
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(post),
  });
  const postToAdd = await response.json();
  postsStore.addPost(postToAdd);
}
```

And we will use our addPost action on save pressed:

```js
onSavePressed() {
    Navigation.dismissModal(this.props.componentId);
    const randomImageNumber = Math.floor((Math.random() * 500) + 1);
    postsActions.addPost({
      title: this.state.title,
      text: this.state.text,
      img: `https://picsum.photos/200/200/?image=${randomImageNumber}`
    });
  }
```

All actions described in this section are provided in this [commit](https://github.com/wix-playground/wix-mobile-crash-course/commit/d88307d9b0eb8084957e8c571e8d3427e60853a5).

## Displaying the Post

It’s time to spend some time on our posts list and ViewPost screen. We will use react-native FlatList to create a list of our posts, and we will pass the post to the ViewPost screen.

```js
...
pushViewPostScreen(post) {
    Navigation.push(this.props.componentId, {
      component: {
        name: 'blog.ViewPost',
        passProps: {
          somePropToPass: 'Some props that we are passing'
          post
        },
        options: {
          topBar: {
   ...
   renderItem = ({item}) => (
    <Text onPress={() => this.pushViewPostScreen(item)}>
      {item.title}
    </Text>);
   ...       
   render() {
    return (
      <View style={styles.container}>
        <Text style={styles.text} onPress={this.pushViewPostScreen}>PostsList Screen</Text>
        <Text>{JSON.stringify(this.props.posts)}</Text>
        <Text style={styles.text}>PostsList Screen</Text>
        <FlatList
          data={this.props.posts}
          keyExtractor={item => item.id}
          renderItem={this.renderItem}
        />
      </View>
    ...
```

We will use the post and display it on the ViewPost screen.

All actions described in this section are provided in this [commit](https://github.com/wix-playground/wix-mobile-crash-course/commit/1cfffd6be2cb7255d6bb2d86f1b342cf47bdf46a?diff=unified).

## Deleting Posts

The last thing that we will do in this section will be to add the option to delete a post. Again, we will start with our store and add a `deletePost` setter in our store.

```js
deletePost(id) {
    state.posts = filter(state.posts, post => post.id !== id);
}
```

Bear in mind that we are using lodash filter function that does not mutate the state and returns a new array.

We will then move to our actions file and add the `deletePost` action:

```js
export async function deletePost(id) {
  await fetch(`http://localhost:3000/posts/${id}`, {
    method: 'DELETE'
  });
  postsStore.deletePost(id);
}
```

We are deleting the post from the server and then we are deleting it from our state.
We will now use the action inside our ViewPost screen in the onPostDeletePressed function.

All actions described in this section are provided in this [commit](https://github.com/wix-playground/wix-mobile-crash-course/commit/10d7e95ff47b0c0135d3a17b1962f4956f85e74d).

## Quick Recap

So what have we learned in this tutorial?

* We created our Remx store and connected it to our PostList screen
* We created a fake server in 30 sec.
* We learn how to work with remx and async actions.
* We started to implement our app features, On each feature we started from creating the setter is the store > implementing the action > using it in the component

Feel like you want to some challenge? Try implementing the following feature: From the PostView screen add an Edit button which will open a modal in which you will be able to edit posts. Think about the following questions before you start:
1. Should the EditPost screen be a pushed screen or a modal?
2. When you will update the post, would the PostList screen will be re-rendered and updated? Why? 
3. Would the ViewPost screen will be re-rendered and updated? Why? What do we need to do for it to work?

-----

## What’s Next
* [Step #3: Style the app (with react native ui lib)](https://github.com/wix-playground/wix-mobile-crash-course/wiki/Step-%233:-Style-the-app-(with-react-native-ui-lib))









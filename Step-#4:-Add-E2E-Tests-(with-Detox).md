> > Previous: [Step #3: Style the app (with react native ui lib)](https://github.com/wix-playground/wix-mobile-crash-course/wiki/Step-%233:-Style-the-app-(with-react-native-ui-lib))

Automated testing frees us from the need of manually testing our code each time, a task that becomes virtually impossible as the code-base grows. High velocity native mobile development requires us to adopt continuous integration workflows, which means our reliance on manual QA has to drop significantly.

The most difficult part of automated testing on mobile, is the tip of the testing pyramid - E2E. The core problem with E2E tests is flakiness - tests are usually not deterministic. We believe the only way to tackle flakiness head on is by moving from black box testing to gray box testing. That's where Detox comes into play.

[Detox](https://github.com/wix/detox) is our in house open source Gray box end-to-end testing and automation library for mobile apps. Detox tests your mobile app while it's running in a real device/simulator, interacting with it just like a real user.
 
Before we dive into writing tests for our app, make sure to go over the preliminaries.

## Preliminaries

1. Watch this video: [Gray Box End to End Testing Framework For Mobile Apps - Rotem Mizrachi](https://youtu.be/kPXbCQpoBAA) (57 min)
2. Detox uses Matchers to find UI elements in your app, Actions to emulate user interaction with those elements and Expectations to verify values on those elements. Read the following section from Detox docs: [Matchers](https://github.com/wix/Detox/blob/master/docs/APIRef.Matchers.md), [Actions](https://github.com/wix/Detox/blob/master/docs/APIRef.ActionsOnElement.md), [Expectations](https://github.com/wix/Detox/blob/master/docs/APIRef.Expect.md). (15 min)
3. Read the following tutorial: [How to Test your React Native App Like a Real User by Elad Bogomolny](https://medium.com/@bogomolnyelad/how-to-test-your-react-native-app-like-a-real-user-ecfc72e9b6bc).

## Installation

Follow [Detox Getting Started guide](https://github.com/wix/Detox/blob/master/docs/Introduction.GettingStarted.md) and add Detox to your project. We recommend using mocha and not Jest as your test runner for detox.

You should now have your first 3 failing tests. Congrats!


## Writing our first test

The first green test that we will write is a simple test that will check if we are rendering the posts list.
The best practice is to use the testID prop for this purpose. This means we'll modify the app code and add this prop to our posts list:

```js
<FlatList
        data={this.props.posts}
        testID="posts-list"
        keyExtractor={item => `{key-${item.id}`}
        renderItem={this.renderItem}
/>
```

In the test we will match the posts list and set the expectation:

```js
it('should display the posts list on app launch', async () => {
    await expect(element(by.id('posts-list'))).toBeVisible();
});
```

## Writing the rest of our Tests

End to End tests is at the top of the testing pyramid. They should test our app main flows. Why not just testing everything with e2e tests? E2e tests are “expensive”, all of our tests, including detox tests, run on CI, consider an app with hundreds of e2e tests, it will take ages to run on CI.
Detox tests also don’t give us an instance feedback cycle, We can exclude single tests (using .only) but still, we will not be able to get that green-red feedback loop while we are developing as we have with unit and component tests.

Write the following tests in your app:
* It should display a post
* It should add a post
* It should delete a post

A couple of suggestion when writing your tests:
A good test should be readable to everyone and not only for developers. Try to create a driver which will make your test look like a simple user flow.
Try splitting your tests into [Given When Then](https://solidsoft.wordpress.com/2017/05/16/importance-of-given-when-then-in-unit-tests-and-tdd/) sections.
You can use your mac “Accessibility inspector” to [inspect your app testIDs](https://www.youtube.com/watch?v=EkG5_kWkqwE&t=250s). On the top left corner choose the simulator as the source > Click on the target icon > point out on any component to view it’s testID. 
Make sure that your hardware keyboard is not connected with your simulator (cmd+shift+k) it often fails tests because the simulator doesn’t open the simulator keyboard.

If you need any hints, you can check the final e2e test file [here](https://github.com/wix-playground/wix-mobile-crash-course/blob/master/e2e/firstTest.spec.js).

<img src="https://github.com/wix-playground/wix-mobile-crash-course/blob/master/assets/e2e.gif" />

## Mocking

One rule that should guide any test scenario is predictability. Whenever you write tests, you need to make sure that the inputs are consistent and the outputs are consistent.

There are two types of tests that we do with Detox:

* **Production e2e**

Every part of the system is being tested (including the server). It’s the closest thing to a real user sitting with a device in his hand. It has many uncontrollable variables and each one can affect the test outcome. For example, if the network is down, the test will fail. If the server has bugs, the test will fail. If your app has AB tests, you can get a different one on each run and the test will fail… We can’t trust those tests to be rock-solid.

So why do we do production e2e tests? The main benefit is that we can reduce the amount of manual testing that we do. Consider running a test suite of 100 tests and 10 fails. We can then only check manually 10 scenarios and investigate the issue (maybe it’s a real issue, maybe it’s a server issue etc.)

* **Mock e2e** (or UI Automation)

As opposed to production E2E, in a mock E2E test, we are setting controlled and consistent inputs and environment replacing all endpoints with mock servers and data. We are controlling the servers and the requests and responses that the test will get. For example, in our app, we would be able to tell detox to test with our mock server and on production to use a real server.

A mock E2E test is predictable and stable and will just keep working because the environment and the server will be the same on each run. On the other hand, it will not catch any bugs or integration issues with the real server.


Looking at the Pros and Cons:

|     | Pros | Cons |
| ---------------- | ---------------- | ---------------- |
| Production E2E     | Real User Experience <br> Easy to setup <br> Easy to write <br> High Confidence    | Flaky <br> SLow <br> Hard to maintain    |
| Mock E2E     | Closer to Code <br> Stable <br> Easy to maintain    | Hard to setup <br> Hard to write    |

We believe that mocked E2E tests are the best way to actually run integration tests on react-native.

So when thinking about the tests that we just wrote in the previous section, we can notice a huge problem which can simulate problems that we will have when running production e2e… In one test we are adding a post and on the next test, we are depending on the fact that this post already exists and deleting him. If we will change the order of those tests the “delete a post” test will fail. Tests cannot be dependent on one another, they should always run with the same input and the same output.
Let's fix it.

## Creating our Detox Mock Server

For an app to use a mock server we’ll need to somehow make the app know when it should not try to connect to the actual server. The way of doing it is by creating a new flavor of our Javascript bundle that uses different endpoints.

<img src="https://github.com/wix-playground/wix-mobile-crash-course/blob/master/assets/detoxMock.png" />

### Configuration

In order to do it:

1. Follow the instruction [here](https://github.com/wix/Detox/blob/master/docs/Guide.Mocking.md#configuration) to configure `Metro` by creating `rn-cli.config.js` to your root dir and setting resolver.sourceExts to prioritize any given source extension over the default one.

Here is how it looks in our project

```js
const defaultSourceExts = require('metro-config/src/defaults/defaults').sourceExts
module.exports = {
  resolver: { 
    sourceExts: process.env.RN_SRC_EXT
                ? process.env.RN_SRC_EXT.split(',').concat(defaultSourceExts)
                : defaultSourceExts
  }
};
```

2. In `package.json` we will add an additional script

```js
"start-e2e": "RN_SRC_EXT=e2e.js react-native start",
```  

When running `npm run start-e2e` it will override the default files with the ones with the e2e extention.

To check that it works you can duplicate one of your files and change its behavior. For example, duplicate `posts.action.js` and in the deletePost function add alert(‘e2e’). Run the app with `npm run start-e2e` and make sure that when deleting a post the alert is triggered and when running the app with `npm run start` the alert does not get triggered.

### Creating a separate api file

Currently, all of our server calls are located at our `posts.actions.js` file. The best practice is to separate all of those calls to a separated file, it will make our code look much cleaner and will enable us to reuse our code. So let's create an `api.js` file with all of our api calls.

This is how our [`posts.actions.js`](https://github.com/wix-playground/wix-mobile-crash-course/blob/master/src/posts/posts.actions.js) and [`api.js`](https://github.com/wix-playground/wix-mobile-crash-course/blob/master/src/api.js) files should look like.

### Overriding the api file

We will now create an `api.e2e.js` file. Whenever we will run `npm run start-e2e` it will override the original `api.js` file. In our `api.e2e` file, we will mock all of our function to use a simple array with mock posts instead of actually fetching/posting to the server. In addition, we will add a `reset` function that will be used after every test to reset the data to an initial state. Our `api.e2e.js` file should look like [this](https://github.com/wix-playground/wix-mobile-crash-course/blob/master/src/api.e2e.js).

### Refactoring our tests 
In our tests, we will need to use the reset function that we just created after every test. In addition, we will need to do a small refactor for the post id’s that we are using in the test, to fit our new mock server logic. Our tests should look like [this](https://github.com/wix-playground/wix-mobile-crash-course/blob/master/e2e/firstTest.spec.js).

Now that we will run our e2e tests they will be rock solid and won't be dependent on any server.

All the steps from this section can be viewed in this [commit](https://github.com/wix-playground/wix-mobile-crash-course/commit/73fcb3ea893f32f765ddb66d0336717db05afb55).

## Quick Recap

Up until now:

* You got to know part of [Detox](https://github.com/wix/Detox) API and how to [install it in your project](https://github.com/wix/Detox/blob/master/docs/Introduction.GettingStarted.md.)
* We’ve written e2e tests for the main flows in the app.
* We’ve refactored our test to use [mock data](https://github.com/wix/Detox/blob/master/docs/Guide.Mocking.md#mocking)

-----
## What's Next

* [Step #5: Add Unit Tests (with Jest)](https://github.com/wix-playground/wix-mobile-crash-course/wiki/Step-%235:-Add-Unit-Tests-(with-Jest))

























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









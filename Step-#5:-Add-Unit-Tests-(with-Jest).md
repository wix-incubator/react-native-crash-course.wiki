> > Previous: [Step #4: Add E2E Tests (with Detox)](https://github.com/wix-playground/wix-mobile-crash-course/wiki/Step-%234:-Add-E2E-Tests-(with-Detox))

In this section, we will add unit tests to our app.

Before we dive into testing our app, let’s talk a bit about tests.
Testing is a very important part of the software development process at Wix. Tests serve several purposes. Firstly, they check that your code actually does what it is supposed to. Secondly, they act as a safety net for refactoring big project and allow better code quality and less manual QA. As a bonus, testable code is usually structured and written better than non-tested code. 

We encourage developers to write their code TDD (Test Driven Development). 

### The Three Rules of TDD

1. You are not allowed to write any production code unless it is to make a failing unit test pass.
1. You are not allowed to write any more of a unit test than is sufficient to fail; and compilation failures are failures.
1. You are not allowed to write any more production code than is sufficient to pass the one failing unit test.

Which means the workflow is:

1. Write a failing test. Stop writing the test as soon as it fails.
1. Write the minimal production code required for the test to pass. Stop writing any code once the test passes.
1. Refactor the test code and the production code without altering the functionality. All tests should pass.

Following TDD methodologies help us achieve a much cleaner code, higher test coverage and ensure we are following the [YAGNI](https://en.wikipedia.org/wiki/You_aren%27t_gonna_need_it) principle and make sure we are not optimizing prematurely, but above all, TDD helps the needs dictate the design.

So let’s talk about the elephant in the room… Until now we didn’t write TDD. Well, it’s hard to write TDD from day one while learning a new framework. It’s a skill and it’s something that takes time to learn and get used to. In this section, we will try to refactor our code TDD style and add all the tests that are missing.

## Testing and React Native

Let's take a look at the testing pyramid.

<img src="https://github.com/wix-playground/wix-mobile-crash-course/blob/master/assets/testingPyramid.png" />

### Unit tests

At Wix, we test all of our business logic with unit tests. Each test, test one point of the contract of a single method of a class. A test should have a very narrow and well-defined scope. Complex dependencies and interactions to the outside world are mocked. Unit tests are fast, and allow us to develop TDD.

### E2E tests

As you saw in the previous section we use Detox for writing our E2E tests. E2E tests should test the main flows of your app. Ther are slow, but they are the closest thing to a real user the uses your app.

### Component tests  

Well… up until this day there is an argument between the different teams at Wix mobile about component testing. Component testing should test our React components. If you came from a web background you are probably familiar with component testing and probably used frameworks like Enzyme to test your components. The problem is that on the web we have jsdom, and on react-native, we are running our app on a real device. There are a couple of options to write component testing in react-native like [Enzym-Drivers](https://github.com/wix/enzyme-drivers) or [Jest for React Native](https://jestjs.io/docs/en/tutorial-react-native) but some would argue that they are not really testing anything because they are using shallow rendering.  If you want to read more about this topic I recommend [this great post](https://medium.com/@niryo/introducing-kompot-b2946243d322) by Nir Yosef.

So, in conclusion, we agreed to disagree and some teams at Wix write component tests and some don’t. 

How can you fill the missing gap? We write more e2e and unit tests. The best practice in react-native is to extract as much logic as possible from the component into a separate file ( “presenter/”service”/”helper”). If the component is very slim and clean and uses a presenter for all the logic, we will be able to test the logic separately with unit tests.

In addition, we started working with a new utility library called “[Kompot](https://github.com/wix-incubator/Kompot)” which uses detox to test component. It is somewhere in the middle between component testing and e2e tests.


Ok, I think we talked enough, it’s time to start learning jest, which is our prefer tool for writing unit tests. Please go over the preliminaries before diving into the hands-on part.

## Preliminaries

1. Watch this crazy playlist by MPJ: [Unit testing in Javascript](https://www.youtube.com/playlist?list=PL0zVEGEvSaeF_zoW9o66wa_UCNE3a7BEr)
1. Read Jest intro about:
[Using Matchers](https://jestjs.io/docs/en/using-matchers)
[Testing Asynchronous Code](https://jestjs.io/docs/en/asynchronous)
[Mock Functions](https://jestjs.io/docs/en/mock-functions)
1. Bookmark Jest API reference for [Expect](https://jestjs.io/docs/en/expect), [Mock Functions](https://jestjs.io/docs/en/expect) and [The Jest Object](https://jestjs.io/docs/en/expect)

## Getting Started

Install Jest in your app according to [Jest Getting Started guid](https://jestjs.io/docs/en/getting-started).

> Note: You might need to troubleshoot some issues with babel and jest configuration. You can use the following projects as a reference for how your `jest,config.js` and `babel.config.js`  should look like:
> * [Jest react native example](https://github.com/facebook/jest/blob/master/examples/react-native/.babelrc.js)
> * [Our final project](https://github.com/wix-playground/wix-mobile-crash-course/blob/master/jest.config.js)
You should now have your first passing test (as described in Jest guide).

A couple of tips:
* Run `jest --watch` to get instant feedback for every change you make in your code. Jest Watch mode also enables to specify the name or path to a file to focus on a specific set of tests.
* Add to your `package.json` scripts for running only e2e/unit test and a script for running all tests. 
* For a true TDD experience, we recommend using [wallaby.js](https://wallabyjs.com/) (Not mandatory)

## Testing our store

Your first task is to write unit tests for our remx store.

Next to `posts.store.js` create a new file `posts.store.test.js` and write the following tests:

```js
describe('posts store', () => {
  beforeEach(() => {
    postsStore = require('./posts.store').postsStore;
  });
  it('should have an initial state without any posts', () => {});
  it('should set posts', () => {});
  it('should add a post', () => {});
  it('should delete a post', () => {});
});
```

Need some help?

* You can check out Yedidy’s talk about [how to test your remx store](https://www.youtube.com/watch?v=_hLnBlqKrIA) (Jump to 16:50)
* You can take a look at the final tests in [here](https://github.com/wix-playground/wix-mobile-crash-course/blob/master/src/posts/posts.store.test.js).

## Testing our actions

Add tests for our posts actions (fetch add and delete).

A couple of hints:

* Do we actually need to test the store if it’s a unit test? Or do we just need to mock the store and make sure that the correct getters and setters are called?
* How do we mock our api file? Check out `mockResolvedValue` in Jest Api.
* If you are having any trouble, you can take a look at the final tests in [here](https://github.com/wix-playground/wix-mobile-crash-course/blob/master/src/posts/posts.actions.test.js)

## Refactoring AddPost.js 

Your next task is to refactor `AddPost.js` and extract both `onChangeTitle` and `onChangeText` into a separate `AddPost.presenter.js` file. Try to do it TDD style. 

You can use this as your starting point:

```js
describe('AddPost presenter', () => {

 beforeEach(() => {
   Presenter = require('./AddPost.presenter');
 });

 it('should enable the save button if title is not blank', () => {});
 it('should not enable the save button if title is blank', () => {});
 it('should dismiss the modal when clicking on save', () => {});
 it('should call add post action when clicking on save', () => {});
});
```

Try to get the feeling of how it’s like to refactor your code when you have both e2e tests and unit tests that are protecting you from breaking something in our code.

A couple of hints:
* Use jest.mock to mock `react-native-navigation`
* Use jest.mock to mock `posts.actions`
* If you are having any trouble, you can take a look at the final tests in [here](https://github.com/wix-playground/wix-mobile-crash-course/blob/master/src/posts/screens/AddPost.presenter.test.js)

## Quick Recap
In this section, we learn a bit about why to test and what are the challenges when testing a react-native app. In addition, we added unit tests to our app.

I hope that you are starting to get the feeling about why tests are good for you and how it can give you the confidence when refactoring code or diving into a code that someone else wrote.

-----

## What’s Next
* [Performance - Tools and Best Practices](Performance - Tools and Best Practices)














Javascript, Android, iOS - each with its own IDE's and tools, so there's lot's of things to install. 
In this article, we gathered everything that you will need for developing apps with react-native and all of the recommended tools that we are using at Wix Mobile Guild:

* [Terminal](#terminal)
* Aliases
* Git
* React Native Environment
  * IDE
  * Test Runner
  * Debugger
* iOS / Android
  * Xcode
  * Android Studio

## Terminal

Install [iTerm2](https://www.iterm2.com/downloads.html).
Install [Oh my Zsh](https://ohmyz.sh/)

We use the terminal very often in our day-to-day work with react-native environment.
The recommended tool for terminal is iTerm2 with Oh-my-zsh. 
The main reasons are:
* It’s super easy to define new aliases
* Git abbreviations come out of the box (see here)
* You can easily display your git branch
* Readable color schemes
* Easy to manage tabs/screens/splits

All iTerm2 features can be found [here](https://iterm2.com/features.html).
Both tools are open-source so if you might want a new feature you’re more than welcome to implement it and contribute.

## Aliases

Aliases are an abbreviations to commands. We use them very often and it’s highly  recommended to define your own aliases. It will save you time and will make you more productive.

### How to define an alias?

1. Open your `.zshrc` file in your root folder:

`open ~/.zshrc`

2. And add a new line in the aliases section (doesn’t really matter, just for order manners): 

`alias openzshrc="open -a /Applications/Visual\ Studio\ Code.app ~/.zshrc"`

3. Type `openzshrc`  in your terminal and check that it worked ;)

### Recommended Aliases that you can add

To get even more productive, you are welcome to read the  [React Native Developers - Save your Time with these 24 Terminal Tricks](https://medium.com/@RanGreenberg/react-native-developers-save-your-time-with-these-24-terminal-tricks-10dc24f98e19) blog post and add the aliases that you like.



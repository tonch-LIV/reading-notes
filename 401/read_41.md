# 401_Read_41 - React Native

- [Getting Started with React Native](#getting-started-with-react-native)
  - [Answers.1](#answers1)
- [Expo](#expo)
  - [Answers.2](#answers2)
- [Expo Snack](#expo-snack)
  - [Answers.3](#answers3)
- [Ejecting](#ejecting)
  - [Answers.4](#answers4)
- [Tutorial](#tutorial)
- [Bookmark and Review](#bookmark-and-review)
- [Things to Learn More About](#things-to-learn-more-about)

## [Getting Started with React Native](https://facebook.github.io/react-native/docs/getting-started)

React Native works similar to React in that it uses JS and React to allow developers to apply existing React knowledge to mobile development. Components create "native" interface elements on the platform deployed to.

### Answers.1

1. Name three Core Components of React Native and describe what they do.
    - `View` - replaces `<div>`, but works similar by grouping other components and controling their layout.
    - `Text` - Displays and allows stylization of text, similar to `<p>` or `<span>`.
    - `Image` - Displays images; `<img>`.
    - `Pressable` - Detects poress interations; `onClick`.
2. What problem does React Native solve (why call it native)?
    - Reduces or eliminates need to write code in an entirely different language for applications on different OS' (Android / iOS). Facilitates the sharing of code (components and logic) between developers. **Native**, because components use device native capabilities.
3. What are the building blocks of a React Native app?
    - Hooks, Components, JSX, Styles, Props, State.
4. How does that compare to a React app?
    - Where app runs and components used for interface/ing.

## [Expo](https://expo.io/)

Expo is a framework and collection of tools that simplify building and testing mobile apps. Includes libraries, dev tools, and services that help with tasks (previewing, building, submitting, updating apps, etc.).

### Answers.2

1. What solution does expo provide?
    - Simplifies setup and dev process for React Native apps. Lets devs spend more time building app features.
2. Expo tries to manage as much of the complexity of building apps as possible, which is why we call it the ___ workflow.
    - managed workflow; Expo handles the native project's config.
3. What is the difference between React Native and Expo?
    - React Native is an extension of React to build native interfaces for applications on mobile devices; Expo adds tools, libraries, services, etc. that make developing said applications an easier process.

## [Expo Snack](https://snack.expo.io/)

A dev environment that runs in a browser. A quick way to experiment with development of React native and share work with others.

### Answers.3

1.Checkout this tool. What does snack allow you to do?
    - Allows a dev to write, edit, execute, and sare React Native examples without having to run a full setup locally or even more extensive, deploy. Allows you to preview the results on either Android, iOS, or web version; useful for testing, learning, and sharing.

## [Ejecting](https://docs.expo.io/versions/latest/expokit/eject)

Link leads non-existent page... re-directs, then results in 404.  
Research returns in learning that `eject` has been deprecated and no longer used.  

Info I could find tells us that, "ejecting gave developers driect control over native projects when needs exceeded the managed workflow's capabilities."  

### Answers.4

1. What does “eject” mean within the context of Expo?
    - moving out of Expo's managed workflow to access and maintan underlying Android and iOS projects directly.
2. When should you not eject?
    - When Expo already supports everything needed by your app. Should be justified as process adds complexity over projects maintanence.
3. Why might you choose to eject?
    - to add an unsupported native library,
    - write cutom functionality,
    - make config changes not overseen by Expo.

## Tutorial

[React Native Basics](https://facebook.github.io/react-native/docs/tutorial)

Connects familiar React concepts to mobile components.

## Bookmark and Review

[React Native](https://facebook.github.io/react-native/)

A reference for components, API's, platform behavior, etc.

## Things to Learn More About

- Changes in state handling,
- mobile layout styling (flex, box, grid, etc.),
- things to keep in mind with Expo Go as a dev build,
- mobile app navigation

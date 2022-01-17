<br/>

### Introduction-

Back in the days when I started to learn React Native, I was really impressed by how easy I can build an app for both platforms Android, iOS.

After dirtying my hands and building a few apps on the road, I learned a few important principles that help me to build a better performance, cleaner, and readability code for the next developers.

In this article I will be happy to share with you a few important points that could help you, the article is geared towards developers at any level of React Native development.
 
<br/>

### 1. Feature folder -

Working on a big project gets easy to have code conflicts with other developers, in our project we have 12 teams, and in each team we have 3-6 team members, when splitting the work between the teams per feature folder it's easier to manage the work and reduce conflicts, additionally when separating the code to a folder you can easily take this feature to a sperate project like npm/Bit. 

My rule of thumb will be:

- Common component/logic will be outside the feature folder and specific content will be inside.

- Redux will be inside the feature folder with an option to export

<br/>

![](https://user-images.githubusercontent.com/50053032/126937444-9c381a12-c3a9-4e54-b90e-58c1952a5faa.png)

<br/>

### 2. Take the logic outside of the components -

I have seen this behavior a lot when a developer writes a long component with a bunch of logic and then when a new developer wants to do changes in the code it could take days and not hours, I like to write my logic outside the component in a new file that dedicated to logic functions and if necessary use it as a callback and pass the relevant parameters, in that way your code will be more:

- understandable and clean with a function name that mentions the purpose of the logic

- the logic can be reusable in other components too

- it's easier to test it with a unit test when it's an independent function.


**Bad**  🔴

WelcomeCenter.tsx

```js

const WelcomeCenter = () => 
{

const getPartOfTheDay = () =>
{
.... return "morning"
}

return <Text>{getPartOfTheDay()}<Text>

}

```
**Good**  ✅

```js
// WelcomeCenter.tsx

import { getPartOfTheDay } from './utils/WelcomeCenterLogic';

const WelcomeCenter = () => 
{

return <Text>{getPartOfTheDay()}<Text>

}

// WelcomeCenterLogic.tsx

export const getPartOfTheDay = () =>
{
.... return "morning"
}

```

<br/>

### 3. Support Appearance - dark mode/light mode

Support in light and dark appearance make your user experience better and the feeling more professional, in AT&T we create a great system to handle this problem easily.

First, we are mapping the light and dark colors to two different consts with the same keys, by mapping the keys with the same name we get the effect of abstraction.

There is a third const that will be contained inside the two other consts and its purpose is to contain the colors that stay the same in the two appearances.

<br/>

![](https://user-images.githubusercontent.com/50053032/149674504-bd760b6e-682a-4cd2-b502-8857dcf4af19.png)

```js

 export default ({ title, subTitle }: Props): ReactElement => {
  const styles = useStylesWithColors(stylesBuilder);

  return (
    <View style={styles.container}>
      <Text style={styles.title}>{title}</Text>
      <Text style={styles.subTitle}>{subTitle}</Text>
    </View>
  );
};

const stylesBuilder: SB = ({ GRAY_800, GRAY_700 }) => ({
  container: {
    flex: 1,
    flexDirection: 'row',
  },
  title: {
    color: GRAY_800,
  },
  subTitle: {
    color: GRAY_700,
    marginTop: Spacing.S,
  },
});

```
<br/>

In this example, we use 'useStylesWithColors' function to transfer the color with the correct theme.

useStylesWithColors will look like this:

<br/>

```js
import { useMemo } from 'react';
import { StyleSheet, useColorScheme } from 'react-native';
import { darkModeColors, lightModeColors} from '@theme/colors';

export const useStylesWithColors = (stylesBuilder: StylesBuilder) => {
  const isDarkMode = useColorScheme() === ThemeModes.DARK;
  const createStyleSheetWithTheme = () => StyleSheet.create(stylesBuilder(isDarkMode ? darkModeColors : lightModeColors))
  return useMemo(createStyleSheetWithTheme, [stylesBuilder, isDarkMode]);
};

```
<br/>


The function checks which theme your app is using, after that we build the style with the correct theme, every time one of the dependencies 'stylesBuilder' or 'isDarkMode' were changed we will run 'createStyleSheetWithTheme' function again and update the style.

<br/>

###  4. Support accessibility with big/small font - 

![](https://user-images.githubusercontent.com/50053032/149828414-07da087a-98a7-4b99-a0c7-a735f21b7047.jpeg)

<br/>

Handling different sizes of fonts can be really tricky if you don't do special support, when the user will increase his default phone font size it's will look bad, but if you keep it simple with some concepts it gets easy:


- Limit your font size, your app should get a max value for the font size and support it this range.
In our app we support between the range of 0 to 2 

<br/>

```js

const MAX_FONT_SIZE_MULTIPLIER = 2

<Text maxFontSizeMultiplier={MAX_FONT_SIZE_MULTIPLIER}>Bla</Text>

```
<br/>

- Limit your number of lines for unimportant text, and if this text is important wrap it with ScrollView and swipe up to see the hidden content.

<br/>

```js

const MAX_FONT_SIZE_MULTIPLIER = 2

<Text numberOfLines={MAX_FONT_SIZE_MULTIPLIER}>Bla</Text>

```

<br/>

- Prevent creating a calculation between different sizes of fonts, it makes the code unstable and can cause bugs, or twitches of the Element, the correct way is to use flex to handle spaces when you have limited space, and use margin if you want to keep the size of the spaces the same.

<br/>

<br/>


### Conclusion:

<br/>

React Native is amazing, There is a big community, a lot of solutions, components, structures, and so on and so on,
it's important to learn the best practises and the right design patterns, and from there the sky isn't the limit.

I hope you’re now feeling more familiar with what’s going on in a React Native app.

Thanks for reading! What are your thoughts? What topic in React Native would you like to read about next?

<br/>
<br/>
<br/>


**Introduction -**

Back in the days when I started to learn React Native, I was really impressed by how easy I can build an app for both platforms Android, iOS.

After dirtying my hands and building a few apps on the road I learned important principles that help me to build a better performance, cleaner and readability code for the next developers.

In this article I will be happy to share with you a few important points that could help you, the article is geared towards developers at any level of React Native development.
 
1. Feature folder -

Working on a big project gets easy to have conflicts with other developers, in our project we have 12 teams, and each team we have 3-6 team members, when splitting the work between the teams per feature folder it's easier to manage the work and reduce conflicts, additionally when separating the code you can easily take this feature to a sperate project like npm/Bit. 

My rule of thumb will be:

- Common components/logic will be outside the feature folder and specific content will be inside.
- Redux will be inside the feature folder with an option to export

Ex:

![](https://user-images.githubusercontent.com/50053032/126937444-9c381a12-c3a9-4e54-b90e-58c1952a5faa.png)


2. Take logic outside of the components -
I have seen this behavior a lot when a developer writes a long component with a bunch of logic and then when a new developer wants to do changes in the code it could take days and not hours, I like to take my logic outside the component in a new file that dedicated to logic functions and if neccery use it as a callback and pass the relevant parameters, in that way you code will be more:

- understandable and clean with the name that mentions the purpose of the function
- it can be reusable in other functions too
- it is easier to test it with a unit test when it's an independent function.

Ex:


<br />

**Bad**  🔴

<br />

WelcomeCenter.tsx

<br />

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

<br />

WelcomeCenter.tsx

**Good**  ✅

<br />


<br />

```js
import { getPartOfTheDay } from './utils/WelcomeCenterLogic';

const WelcomeCenter = () => 
{

return <Text>{getPartOfTheDay()}<Text>

}

```

<br />

WelcomeCenterLogic.tsx

<br />

```js

export const getPartOfTheDay = () =>
{
.... return "morning"
}

```

<br />



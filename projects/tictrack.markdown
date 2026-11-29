---
layout: page
title: TicTrack
permalink: /TicTrack/
---

![TicTrack Logo][logo]

[Github][tictrack-github]

[Devpost][tictrack-devpost]

[Our Demo Video][demo]

# TicTrack

TicTrack is an app that my friends (Noah Xi, Brandon Bonura, Zhengkun Lou) and I made for HackGT 13. Everything was coded with agentic coding tools such as Cursor, while we performed the ideating, testing, and presentation for the product.

## Purpose

TicTrack is a CBIT therapy app built for people with tic-related symptoms. Short for comprehensive behavioral intervention for tics, CBIT involves identifying a tic, creating an alternative, safer "blocker" action, and redirecting the urge to the blocker. Our app contains two main parts:

1. Main CBIT Function
    - The user describes their tics through in text either directly or through our speech-to-text models.
    - An LLM is used to match the description to a pre-existing list of tics.
    - The user ranks the tics in terms of severity and frequency; a "targeted tic" is then chosen based on these rankings.
    - The user goes through a daily practice that varies in intensity based on tic severity.
    - The user can check their progress and change their targeted tic/blockers whenever they wish.

2. Healthcare Provider Support
    - Doctors have a separate login and interface.
    - They can view patients' progress, as well as send direct messages to answer any questions they may have.   

## Framework

TicTrack is written in Typescript and built with Expo and React Native. It also has a separate backend that uses MongoDB for storing account information.

## Demo

If you'd like to demo the app, download the repository and run 

{% highlight shell %}
npm install
npm expo start
{% endhighlight %}

Then, open the instance in Expo Go, or run `npx expo start --web` to open the app in the browser.

[tictrack-github]: https://github.com/aye1024/TicTrack
[tictrack-devpost]: https://devpost.com/software/tictrack
[demo]: https://www.youtube.com/watch?v=O81hG1YwhYM
[logo]: /assets/tictrack.png

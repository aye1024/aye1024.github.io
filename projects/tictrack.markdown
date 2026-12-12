---
layout: page
title: TicTrack
permalink: /TicTrack/
---

![TicTrack Logo][logo]

[Github][tictrack-github]

[Devpost][tictrack-devpost]

[Our Demo Video][demo]

TicTrack is an app that my friends (Noah Xi, Brandon Bonura, Zhengkun Lou) and I made for HackGT 13. Everything was coded using agentic coding tools such as Cursor; we performed the ideating, testing, and presentation for the product.

## Purpose

TicTrack is a CBIT therapy app built for all people with tic-related symptoms. Short for comprehensive behavioral intervention for tics, CBIT involves identifying a tic, creating an alternative, safer "blocker" action, and redirecting the tic urge to the blocker. Our app contains two main parts:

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

TicTrack is written in Typescript and built with Expo and React Native. It also has a separate backend database that uses MongoDB for storing account information.

## Creation Process

Since this was my first hackathon (same with Noah and Brandon), the majority of us did not know what to expect. Thankfully, Zhengkun, a PhD student, joined our team last minute. Us freshmen on the team quickly discovered that modern hackathon projects are almost all coded using AI tools, and most of the labor is in the ideation and presentation of the application. Hence, we focused most of our efforts on these two stages of the hackathon.

A lot of our time was spent caricaturing and refining the user interaction cycle for this application. While Noah and Zhengkun figured out how they wanted the app to look, I implemented the ideas using Cursor, testing the results, and suggesting potential improvements to the application. In the meantime, Brandon made a backend databse using MongoDB to store user account information. 

After we finished making the MVP, we spent a few hours late into the night (and early morning) filming our demo video. This involved a lot of scripwriting, revising, filming, and videoediting at 3 in the morning, something that I was happy experiencing once and never again.

## What I Learned

From this project (and from HackGT 13), I experienced the power of agentic coding firsthand, and felt the shifting dynamics of the development process. In hackathons, teams only need to make a passable MVP that they can demo. As such, the majority of teams (including us) opt to leverage AI tools to code the application, while most of the effort is spent in perfecting the idea and the pitch. While I believe we made a great application with a real use-case, we did not win any prizes; I noticed that most of the teams that did win developed a project that targeted a specific company track (companies give prizes for specific types of projects). 

While making TicTrack was a fun experience, this hackathon forced me to reconsider the roles of hackathons in my development; rather than coding something from scratch and learning a new framework for this hackathon, I practiced my soft skills and focused more on the overall ideation and deployment processes while offloading the development to coding agents. I assume this will be true for future hackathons with the continued rise of AI in computer science, and so I will likely focus more on coding personal projects from scratch.

## Demo

If you would like to demo the app, download the repository, go to the root directory and run 

{% highlight shell %}
npm install
npm expo start
{% endhighlight %}

Then, open the instance in Expo Go, or run `npx expo start --web` to open the app in the browser.

[tictrack-github]: https://github.com/aye1024/TicTrack
[tictrack-devpost]: https://devpost.com/software/tictrack
[demo]: https://www.youtube.com/watch?v=O81hG1YwhYM
[logo]: /assets/tictrack.png

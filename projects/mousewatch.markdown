---
layout: page
title: MouseWatch
permalink: /MouseWatch/
---

![MouseWatch Logo][logo]

[Github][mousewatch-github]

[Our Demo Video][demo]

MouseWatch is an application Brandon, Noah, and I made for HackATL 2026 that detects suspicious personal computer use based on a mouse data. This was done by training a machine learning model on a public data set that included measurements including drag, jitter, speed, and acceleration. Afterwards, the user plays an aim trainer for around 5 minutes, uploads the mouse data to the application, and MouseWatch works its magic. 

## Purpose

Videogames grow in popularity as more people spend more and more time on the internet. However, cheat detection, specifically for FPS games such as CSGO and Valorant, are becoming a major issue. With MouseWatch, games can detect if a player is using unnatural aim assist during a game or if another player is playing on the account by analyzing a continuous stream of mouse data. 

## Framework

There are two separate models used in MouseWatch.

### Population Model

The population model is a `StandardScaler` followed by `GaussianNB`. It is trained on the mouse data of over 1000 people, and is the baseline that is fine-tuned upon to create the second model.

### Personal Template

The personal template is a model fine tuned using mouse data from a user's specialized activity. For our demo, we used 5 minutes of mouse data on an aim trainer; however, MouseWatch works for any other activity including browsing the internet or playing games. Users can record their data, then use the commands:

{% highlight shell %}
python -m mousewatch --user-id 100001 --no-tray --output user-100001.csv --profile missing.joblib
python -m mousewatch.finetune --user-id 100001 --trace user-100001.csv --base-model ..\models\pointerprint.joblib --output master-100001.joblib
python -m mousewatch --no-tray --output user-100001-test.csv --profile master-100001.joblib
{% endhighlight %}

## Creation Process

Similar to the process of creating TicTrack, most of our effort in making this project went to the ideation, testing, and presentation of the product. The idea of a cheat/malicious activity detector that uses mouse data came from Brandon, who referenced a recent study that found mouse data to be a somewhat accurate measure for deteting the user. 

Testing the product was the fun part; each time Cursor iterated on the prototypes for the population model and fine tunings, we produced 5 minutes of aim training data, then allowed other people in our residence hall to test the application. In testing, we found that the majority of users cannot bypass MouseTrack's detection, even when the alternate user tries to "match" the original user's aiming and mouse-moving tendencies. 

In presenting our product to the judges, we quickly found out that HackATL is a *business* hackathon, not a software development hackathon. As such, we fell flat pretty quickly when judges asked questions related to market research.

## What I Learned

In this hackathon, I learned that business hackathons exist. Additionally, this hackathon reaffirmed my view of hackathons in 2026; everyone is using some coding agent to build their project. If you don't use one, then you are losing time on other crucial steps of the process.

I probably will not be going to hackathons to build skills and projects, that will probably be done through some of my personal projects (such as this website). I might attend hackathons just for fun, and to build connections, though.

## Demo

If you'd like to demo, go to the Github page and follow the instructions on the README. 

[mousewatch-github]: https://github.com/aye1024/MouseWatch
[demo]: https://www.youtube.com/watch?v=pH1crN75Nss
[logo]: /assets/mousewatch.png

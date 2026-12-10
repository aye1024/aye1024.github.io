---
layout: page
title: MouseWatch
permalink: /MouseWatch/
---

![MouseWatch Logo][logo]

[Github][mousewatch-github]

[Our Demo Video][demo]

# MouseWatch

MouseWatch is an application made for HackATL 2026 that detects anomalies based on a user's mouse data. This was done by training a machine learning model on a public data set that included measurements including drag, jitter, speed, and acceleration. Afterwards, the user plays an aim trainer for around 5 minutes, uploads the mouse data to the application, and MouseWatch works its magic. 

## Purpose

This application could be used for both for personal device security and for businesses. For people working with large sums of money (such as stockbrokers or payroll managers), mistakes that allow unauthorized users access to their devices can be costly. Furthermore, this lightweight mouse anomaly detection application could be used for anticheat, especially for shooter games with intense mouse movement such as Fortnite or Valorant. With MouseWatch, intruders on a device can be identified within seconds, and a push notification can be sent to the user's phone to alert them of a potential security compromise.

## Framework

There are two separate models used in MouseWatch.

1. Population Model
The population model is a `StandardScaler` followed by `GaussianNB`. It is trained on the mouse data of over 1000 people, and is the baseline that is fine-tuned upon to create the second model.

2. Personal Template
The personal template is a model fine tuned using mouse data from a user's specialized activity. For our demo, we used 5 minutes of mouse data on an aim trainer; however, MouseWatch works for any other activity including browsing the internet or playing games. Users can record their data, then use the commands:

{% highlight shell %}
python -m mousewatch --user-id 100001 --no-tray --output user-100001.csv --profile missing.joblib
python -m mousewatch.finetune --user-id 100001 --trace user-100001.csv --base-model ..\models\pointerprint.joblib --output master-100001.joblib
python -m mousewatch --no-tray --output user-100001-test.csv --profile master-100001.joblib
{% endhighlight %}

## Demo

If you'd like to demo, go to the Github page and follow the instructions on the README. 

[mousewatch-github]: https://github.com/aye1024/MouseWatch
[demo]: https://www.youtube.com/watch?v=pH1crN75Nss
[logo]: /assets/mousewatch.png

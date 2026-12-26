---
layout: post
title: Cascade UI
date: 2026-12-26
categories: posts en
description: "Describing Web-based UI for Cascade more than a year past first release"
tags:
  - cascade
  - mlops
  - ui
---

## Intro

I've been planning to write a post on [Cascade UI](https://github.com/Laiserk/cascade_ui) while back, when it was released, but here I am more than a year past that point.

This post is going to be about [web-based UI for Cascade](https://oxid15.github.io/cascade/en/latest/tutorials/ui.html).

[Cascade](https://oxid15.github.io/cascade/en/latest/index.html) is a **small-scale MLOps** solution that aims to provide MLOps features without the platform costs. I will describe version 0.3.0 of UI specifically that is latest at the time of writing this and a bit of a history too.

Graphical interfaces are very important in experiment management. Although not a central part, they allow visualizing experiments, presenting and aggregating lots of experiment results.

Lots of other MLOps solutions have their own UI. [MLflow](https://mlflow.org/) features  web-based view of experiments. You can view experiments and runs as tables and plot metrics on graphs. You can also compare experiments using parallel plots. The tool named [Aim](https://aimstack.io/) is built around very efficient logging and visualization of large number of metrics. It features metric visualization plots with its own query language to filter large quantities of experiments. [Guild AI](https://guildai.org/) also has a simple web interface to show information about experiment runs in tabular format and run logs. For metrics and plots there is a Tensorflow integration.

Not all MLOps tools feature a dedicated UI. Tools like [sacred](https://github.com/IDSIA/sacred) have only CLI, but this can be justified, since sacred has third-party web views that are not part of the main library.

## Cascade interfaces

[Python API](https://oxid15.github.io/cascade/en/latest/tutorials/tutorials.html) for sure was the first interface Cascade got. It is the main way you can run experiment tracking, data pipeline building and other stuff, but you can only write using that interface, there was almost no proper reading option.

Then Cascade got `Viewers`. Those are dash-based mini apps that allowed to view metrics as a table, plot them over time and even diff your meta JSONs.

After some time [CLI](https://oxid15.github.io/cascade/en/latest/howtos/cli.html) was introduced, making it easier to run viewers and adding query language with text-based results table rendering. It made accessing the results at scale easier, but Viewers had a number of problems.

They were implemented in [dash](https://dash.plotly.com/) - Python-based framework for interactive visualization in web. This means using any Viewer will require you to install dash and some additional dependencies. The idea for new UI was to remove such dependency and make using UI easier.

Viewers were also a set of different servers that in my experience required me running three or more terminal tabs at once, running viewers on ports 8000, 8001 and 8002 while constantly switching tabs in browser.

In addition to this clutter, viewers were not very flexible in terms of UI functionality and lacked certain features like displaying meta diff in a compact way or displaying comments or tags.

## UI design

When I designed how new Cascade's own UI is going to work I tried to stick to the principles on which this tool was built and also try to fix the problems of existing visual interface.

I wanted it to be *optional* so that users who do not want any UI will not pay for it in any way. I also wanted to bring the least possible amount of dependencies, since staying lightweight is important in small-scale development.

It should *run locally* on device over user's existing experiments. So that you don't need to set up a server or a docker container in order for UI to work.

The feature set and interface should be simple, but provide all the *essential tools for ML experiment analysis*. It is better to eventually replace the Viewers mechanism.
All that requirements helped to shape how future UI would look like. It should become a separate package, have a slim set of dependencies, run locally and provide all essential functions like viewing metadata, making plots and comparing experiments.

## Implementation

I decided to implement a Python-based backend on [fastapi](https://fastapi.tiangolo.com/) as a main process that will work as a server for frontend. Frontend part was implemented by Cascade UI contributor [Laiserk](https://github.com/Laiserk) initially (I have taken over frontend development too afterwards) so the decision of using Typescript and Vue.js is on them, and I trust this.

The main problem for us initially was the separation of backend and frontend processes. Usually for development you run `python main.py` for backend server and then `npm run` to set up frontend server. What is okay for development might not be suitable for real users. This would not be in line with the setup simplicity requirement from before.

Eventually I came up with a solution to use a single fastapi backend server and host static web pages through it without additional node process. This allows to run a single command and launch backend server that will also at the same time host all pre-built web pages.

## Features

Main focus initially was to replace Viewers and provide a unified tool for the same functions, but eventually UI ended up with a bit more.

Viewers had an ability to display metric values across the line as a chart and compare different lines on the same axes. They also had metrics in table form and an ability to compare meta directly as a JSON-based diff.

### Workspace Overview

Cascade UI runs inside Workspaces - the topmost container in Cascade. Main page shows the list of repos inside of it and comments left on this workspace. You can jump to any repo, line or model using a universal search bar that recognizes partial paths and model slugs.

![Workspace page](../images/2026-12-25-cascade-ui/workspace-page.png)

### Repo page

Going inside a repo you can see a list of lines - containers for models and datasets. A line can represent sequential model logging checkpoints inside one training or separate experiments depending on a setup.

![Repo page](../images/2026-12-25-cascade-ui/repo-page.png)

### Lines for Models and Datasets

Lines are containers for models or datasets that store them sequentially. On Line page you can select which fields from metadata to display in a table. For example test and train metrics.

![Line page](../images/2026-12-25-cascade-ui/line-page.png)

### Main page for a Model

Model page (as well as a Dataset page) displays everything that is tracked about a Model (or a Dataset). Slug, path, tags, metrics, parameters any artifacts, files, logs or configs associated with this model. On the screenshots everything is randomly generated for demonstration.

![Model page](../images/2026-12-25-cascade-ui/model-page.png)

### Compare Models

Compare page allows you to add several models to comparison (you can also do it from the model page). After adding models you can also select additional fields of comparison and hide the ones that are identical.
Since the process of creating a comparison table can be tedious, the comparison state is saved in browser's cache so it survives if you reload the page or switch to other Cascade view. It is also saved in the URL so that you can save or share the view with a colleague.

![Compare page](../images/2026-12-25-cascade-ui/compare-page.png)

### Plot Metrics

Plot page allows you to compare metrics inside the lines of models. You can plot the same metric of different lines for example to compare training loss values of two runs. Or you can plot different metrics of a single training run to compare training and validation losses on a single scale. You can add several plots to a single page and similarly to Compare page you can share the URL.

![Plot page](../images/2026-12-25-cascade-ui/plots-page.png)

### Cascade Quiery in UI

Query page provides UI functionality for CLI queries where you can add new columns and write filter and sorting expressions. Besides the ability to scroll and view more results than you can in console, UI adds an ability to navigate to model pages.

![Query page](../images/2026-12-25-cascade-ui/query-page.png)

## Future plans

In the future iterations for UI I want to see more *interactive abilities*. Currently it displays information, but for the most part you can not control anything using UI or act on anything aside from writing comments. In the future I think I could add the ability manage models, files or artifacts. I am also thinking of starting runs similar to what can you do in CLI now with `cascade run`.

So that was all about Cascade UI for now. I hope this project is going to expand what you can achieve with Cascade.

# Graphic User Interface for Sprockets
*Last updated at 2017-06-08*

## 1. Objectives
Sprockets test_driver expands state transition graph based on STL. Since the number of vertexes (i.e. states) edges (i.e. transitions) could be expanded much more than ones specified in STL, an effective graph representation would be much helpful for users to understand what is going on currently and which state transitions fail during test.

This document shows general flow how test_driver interacts with a web browser to draw a graph for test and represent its progress.

This document compares 2 graph representation options: [graphiviz](#3-graph-representation-option-1-graphiviz) and [sigma.js](#4-graph-representation-option-2-sigmajs) in detail.

## 2. Overall Architecture
![GUI - Overall hierarchy](https://docs.google.com/drawings/d/1foDZgt5Reu2Ln_x6T_bKmKJ-GVFL66LuvwNO8jQKKeI/pub?w=767&h=252)

(Original diagram can be editted from [here](https://docs.google.com/drawings/d/1foDZgt5Reu2Ln_x6T_bKmKJ-GVFL66LuvwNO8jQKKeI/edit))

When test_driver is running, it hosts a web server which waits for web socket connections. GUI page on a web browser connects a web socket, fetches the state transition information, and renders a directed graph representing the state transition.

Output formatter forwards any state transition happening or error messages to GUI page to refresh the graph.

## 3. Graph Representation Option 1: [graphiviz](http://www.graphviz.org/)
TBD

## 4. Graph Representation Option 2: [sigma.js](http://sigmajs.org/)
TBD

## 5. Other Graph Representation Options
* [SCXML](https://en.wikipedia.org/wiki/SCXML)
* [d3js](https://d3js.org/)

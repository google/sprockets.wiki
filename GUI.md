# Graphic User Interface for Sprockets
*Last updated at 2017-06-08*

## 1. Objectives
Sprockets test_driver expands state transition graphs based on STL. Since the number of vertexes (i.e. states) and edges (i.e. transitions) could be expanded much more than ones specified in STL, an effective visual graph representation would be much helpful for users to understand what is going on currently and which state transitions fail during test.

This document shows general flow how test_driver interacts with a web browser to draw a graph for test and represent its progress.

This document compares 2 graph representations, [graphiviz](#41-graphiviz) and [sigma.js](#42-sigma.js) in details.

## 2. Overall Architecture
![GUI - Overall hierarchy](https://docs.google.com/drawings/d/1foDZgt5Reu2Ln_x6T_bKmKJ-GVFL66LuvwNO8jQKKeI/pub?w=767&h=252)

(Original diagram can be editted from [here](https://docs.google.com/drawings/d/1foDZgt5Reu2Ln_x6T_bKmKJ-GVFL66LuvwNO8jQKKeI/edit))

When test_driver is running, it hosts a web server waiting for web socket connections from GUI pages. It supports multiple GUI pages connecting simultaneously.

A GUI page on a web browser connects a web socket to the web server running in test_driver, fetches the state transition information, and renders a directed graph representing the state transition. Since graph can be too big to show in a page, GUI page should support 1) zooming in/out 2) scrolling up/down/left/right, and 3) auto centering to current transition when current transition goes out of screen.

[Error handler](https://github.com/google/sprockets/blob/master/stl/error_handler.py) forwards any state transition happening or error/success/progress messages to GUI page to refresh the graph. GUI pages highlight current state transition (i.e. edge) and (optionally) print error/success/progress messages in a separate console window.

## 3. Requirements
* test_driver.py has a mode to accept a websocket from GUI to control test flow. GUI should be able to start the test specified in the manifest, stop the test, get the entire graph of the test, and get current test status.
* error_handler in test_driver.py reports compile-time parsing errors and run-time state transition progress including successes and errors.
* GUI interprets and presents the graph and state transition progress in the main window.
* When user selects a node, a pop-up window shows detailed information of given node including states.
* When user selects an edge, a pop-up window shows detailed information of given edge including events and error_states. Note that pre_states and post_states are obvious from graph.
* GUI prints messages of state transition progress including error messages in the console window.
* GUI associates graph edges and error messages. When user selects an edge in the graph window, the console window scrolls to the latest error message associated to the edge. Or vice versa.
* [Stretched] For each state transition failures, GUI can instruct test_drivier.py to restart the test only to test the given transition. test_driver.py knows shortest path to test the given state transition.

## 4. Graph Representation Options
### 4.1. [graphiviz](http://www.graphviz.org/)
* pros
  * Actual representation of graph is automatically calculated including node positions, edge shapes, etc.
* const
  * modifiable to add callbacks

### 4.2. [sigma.js](http://sigmajs.org/)
* pros
  * Supports most requirements to manipulate the state transition graph efficiently. It can zoom, have different views, hover over nodes & edges, add callbacks, change colors of nodes & edges, etc.
  * [MIT license](https://github.com/jacomyal/sigma.js/blob/master/LICENSE.txt) which allows modification by any purpose.
* cons
  * Node position should be provided. Not calulated.
  * Edge is always straight. When 3 nodes are on the same line, it is hard to distinguish edges.

### 4.3. Other Graph Representation Options, but Not Chosen
* [SCXML](https://en.wikipedia.org/wiki/SCXML): XML based, and seems too heavy in graph representation
* [d3js](https://d3js.org/)

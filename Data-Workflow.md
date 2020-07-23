We employ a linear flow model to generate the layouts of storyline visualizations and the detailed definitions of the data structures in our optimization framework.

![iStoryline-pipeline-mini](https://user-images.githubusercontent.com/18184786/67398371-d21ef380-f5aa-11e9-93ba-08c3a6b0e837.png)

## Step 0 Input

Two kinds of inputs could be handled, namely, the story scripts and the user interactions. The inputs would be translated into the `Story` object defined as following:

```javascript
var story = {
  entities: [], // character names
  keyTimeframe: [], // timestamps when events happens
  timeframeTable: new Map(), // characters map to their life spans
  sessionTable: new Map(), // sessionIDs map to characters
  locationTree: {}, // hierarchical location info
  // ...
}

var timeframeTable = {
  'characterName': [[0, 100], [150, 200]],
  // ...
}

var sessionTable = {
  1: {'start': 0, 'end': 10, 'entity': 'characterName'},
  // ...
}

var locationTree = {
  name: 'locationName', 
  sessions: [], // sessionIDs contained in this locationNode
  entities: [], // characterNames contained in this locationNode
  children: [], // locationNodes who are children to the root locationNode
}
```

## Step 1 Order

The translated story will be then processed by `storyOrder` function that comprises of three alternative sorting functions, namely, `GreedySort`,`LocationSort`, and `StreamSort`. The characters will be sorted in the y-axis to minimize the crossings between two consecutive timespans.

```javascript
var story = {
  // ...
  sequence: new Map(), // orderID map to characters
  // ...
}

var sequence = [
  [1, {'start': 0, 'end': 10, 'entity': 'characterName'}],
  // ...
]
```

## Step 2 Align

The story with sequence info will be next processed by `storyAlign` function that intends to minimize the line deviations using `GreeyAlign` and `StreamAlign` functions.

```javascript
var story = {
  // ...
  alignedSession: new Map(),
  // ...
}

var alignedSession = []
```

## Step 3 Compact

The story with alignedSession will be further processed by the `storyCompact` function to minize the unnecessary white space. Three modules, namely, `GreedySlotCompact`, `OpCompact` , and `OpSlotCompact` are developed.

```javascript
var story = {
  // ...
  initialNodes: [], // the key points of storyline layouts
  // ...
}

var initialNodes = [
  [[1, 1], [2, 2], ...],
  [[3, 3], [4, 4], ...],
  // ...
]
```

## Step 4 & 5 Render and Transform

The story with initialNodes will be rendered by `storyRender` function. Two types of rendered nodes will be generated, namely, `smoothNodes` and `sketchNodes` which could be further transformed into different layout shapes.

```javascript
var story = {
  // ...
  renderedNodes: [],
  smoothNodes: [],
  sketchNodes: [],
  styleConfig: {}
  // ...
}

var renderedNodes = [
  [[[1, 1], [2, 2], ...], [[4, 4], [5, 5], ...], ...], // the line of a character
  // ...
]

var styleConfig = {}
```
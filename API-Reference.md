# Public APIs

We implement **3 base classes** to enable users to interactively construct the storyline layouts, namely, DataStore, SessionTable, and CharacterStore. We also develop **13 functions** to assis users in customizing and editing the automatically-generated storyline layouts, which are listed as following:

![iStoryline-apis](https://user-images.githubusercontent.com/18184786/67787124-502e3f00-fa70-11e9-9e92-e1da8cf7b70b.png)

## Basic Usage

```javascript
import iStoryline from "istoryline"
let iStoryliner = new iStoryline();

// generate storyline visualizations from the story script
let storyScriptUrl = './data/Redcap.xml';

// graph can be drawed using any canvas or svg libraries
let graph = await iStoryliner.readFile(storyScriptUrl);
```

<a name="_sort" href="#_sort">#</a> <i>iStoryliner</i>.<b>sort</b>(<i>names</i>, <i>range</i>[, <i>ctrs</i>])

Changes the order of lines

```javascript
let graph = iStoryliner.sort(['Red cap', 'Mother'], [1, 10]);
```

<a name="_sort" href="#_sort">#</a> <i>iStoryliner</i>.<b>bend</b>(<i>names</i>, <i>range</i>[, <i>ctrs</i>])

Bends a line

```javascript
let graph = iStoryliner.bend(['Mother'], [10]);
```

<a name="_sort" href="#_sort">#</a> <i>iStoryliner</i>.<b>straighten</b>(<i>names</i>, <i>range</i>[, <i>ctrs</i>])

Straightens a line

```javascript
let graph = iStoryliner.straighten(['Red cap'], [1, 20]);
```

<a name="_sort" href="#_sort">#</a> <i>iStoryliner</i>.<b>compress</b>(<i>names</i>, <i>range</i>[, <i>ctrs</i>])

Compress white space

```javascript
let graph = iStoryliner.compress(['Red cap', 'Wolf'], [1, 20], scale=0.5);  // scale < 1
```

<a name="_sort" href="#_sort">#</a> <i>iStoryliner</i>.<b>expand</b>(<i>names</i>, <i>range</i>[, <i>ctrs</i>])

Expand white space

```javascript
let graph = iStoryliner.expand(['Red cap', 'Wolf'], [1, 20], scale=2);  // scale > 1
```

<a name="_sort" href="#_sort">#</a> <i>iStoryliner</i>.<b>space</b>(<i>interSep</i>, <i>outerSep</i>)

Changes white space globally

```javascript
let graph = iStoryliner.space(10, 20);
```

<a name="_sort" href="#_sort">#</a> <i>iStoryliner</i>.<b>merge</b>(<i>names</i>, <i>range</i>[, <i>ctrs</i>])

Merges lines

```javascript
let graph = iStoryliner.merge(['Red cap', 'Mother'], [1, 10]);
```

<a name="_sort" href="#_sort">#</a> <i>iStoryliner</i>.<b>split</b>(<i>names</i>, <i>range</i>[, <i>ctrs</i>])

Splits the merged lines

```javascript
let graph = iStoryliner.split(['Red cap', 'Mother'], [1, 10]);
```

<a name="_sort" href="#_sort">#</a> <i>iStoryliner</i>.<b>adjust</b>(<i>names</i>, <i>range</i>, <i>points</i>[, <i>ctrs</i>])

Adjusts the path of a line

```javascript
let graph = iStoryliner.adjust(['Red cap'], [1, 20], [[10, 200], [100, 200]]);
```

<a name="_sort" href="#_sort">#</a> <i>iStoryliner</i>.<b>related</b>(<i>names</i>, <i>range</i>, <i>style</i>[, <i>ctrs</i>])

Connect lines to indicate the semantic relationships

```javascript
let graph = iStoryliner.relate(['Red cap', 'Mother'], [1, 10], 'Twine' | 'Knot' | 'Collide');
```

<a name="_sort" href="#_sort">#</a> <i>iStoryliner</i>.<b>stylish</b>(<i>names</i>, <i>range</i>, <i>style</i>[, <i>ctrs</i>])

Set the sketch style of lines

```javascript
let graph = iStoryliner.stylish(['Red cap'], [1, 20], 'Dash' | 'Zigzag' | 'Wave' | 'Bump');
```

<a name="_sort" href="#_sort">#</a> <i>iStoryliner</i>.<b>reshape</b>(<i>upperPath</i>, <i>lowerPath</i>[, <i>ctrs</i>])

Changes the shape of layouts

```javascript
let graph = iStoryliner.reshape([[10, 200], [100, 200]], [[10, 400], [100, 400]]);
```

<a name="_sort" href="#_sort">#</a> <i>iStoryliner</i>.<b>scale</b>(<i>width</i>, <i>height</i>[, <i>reserveRatio</i>])

Scales the size of layouts

```javascript
let graph = iStoryliner.scale(500, 200);  // reserveRatio = false
```
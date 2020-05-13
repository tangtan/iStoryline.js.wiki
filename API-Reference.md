# Public APIs

We implement *iStoryliner* to enable users to generate storyline visualizations interactively, which are listed as follows:

## Basic Usage

```javascript
import iStoryline from "iStoryline.js"
let iStoryliner = new iStoryline();

// generate storyline visualizations from the story script
let storyScriptUrl = './data/Redcap.xml';

// graph can be drawed using any canvas or svg libraries
let graph = await iStoryliner.load(storyScriptUrl, fileType='xml');

// story can be saved as a document
let graph = iStoryliner.dump(fileName='newRedcap', fileType='xml');
```

<a name="_addCharacter" href="#_addCharacter">#</a> <i>iStoryliner</i>.<b>addCharacter</b>(<i>names</i>, <i>times</i>)

Appends a new character to the story

```javascript
let graph = iStoryliner.addCharacter(['Me'], [1, 10]);

// We can also remove the character
let graph = iStoryliner.removeCharacter(['Me']);
```

<a name="_addSession" href="#_addSession">#</a> <i>iStoryliner</i>.<b>addSession</b>(<i>names</i>, <i>times</i>)

Appends a new group to the story

```javascript
let graph = iStoryliner.addSession(['Me', 'Red cap'], [1, 10]);

// We can also remove the group
let graph = iStoryliner.removeSession(['Me', 'Red cap'], [1, 10]);
```

<a name="_addLocation" href="#_addLocation">#</a> <i>iStoryliner</i>.<b>addLocation</b>(<i>location</i>, <i>names</i>, <i>times</i>)

Appends a new location to the story

```javascript
let graph = iStoryliner.addLocation(['Grandma's House'], ['Red cap', 'Wolf'], [1, 10]);

// We can also remove the location
let graph = iStoryliner.removeLocation(['Grandma's House']);
```


<a name="_sort" href="#_sort">#</a> <i>iStoryliner</i>.<b>sort</b>(<i>names</i>, <i>times</i>)

Changes the order of lines

```javascript
let graph = iStoryliner.sort(['Red cap', 'Mother'], [1, 10]);
```

<a name="_bend" href="#_bend">#</a> <i>iStoryliner</i>.<b>bend</b>(<i>names</i>, <i>times</i>)

Bends a line

```javascript
let graph = iStoryliner.bend(['Mother'], [10]);
```

<a name="_straighten" href="#_straighten">#</a> <i>iStoryliner</i>.<b>straighten</b>(<i>names</i>, <i>times</i>)

Straightens a line

```javascript
let graph = iStoryliner.straighten(['Red cap'], [1, 20]);
```

<a name="_compress" href="#_compress">#</a> <i>iStoryliner</i>.<b>compress</b>(<i>names</i>, <i>times</i>[, <i>scale</i>])

Compress white space

```javascript
let graph = iStoryliner.compress(['Red cap', 'Wolf'], [1, 20], scale=0.5);  // scale < 1
```

<a name="_extend" href="#_extend">#</a> <i>iStoryliner</i>.<b>expand</b>(<i>names</i>, <i>times</i>[, <i>scale</i>])

Expand white space

```javascript
let graph = iStoryliner.expand(['Red cap', 'Wolf'], [1, 20], scale=2);  // scale > 1
```

<a name="_space" href="#_space">#</a> <i>iStoryliner</i>.<b>space</b>(<i>interSep</i>, <i>outerSep</i>)

Changes the inner or outer space between line groups

```javascript
let graph = iStoryliner.space(10, 20);
```

<a name="_adjust" href="#_adjust">#</a> <i>iStoryliner</i>.<b>adjust</b>(<i>names</i>, <i>times</i>, <i>points</i>)

Adjusts the path of a line

```javascript
let graph = iStoryliner.adjust(['Red cap'], [1, 20], [[10, 200], [100, 200]]);
```

<a name="_relate" href="#_relate">#</a> <i>iStoryliner</i>.<b>relate</b>(<i>names</i>, <i>times</i>, <i>style</i>)

Connect lines to indicate the semantic relationships

```javascript
let graph = iStoryliner.relate(['Red cap', 'Mother'], [1, 10], 'Twine' | 'Knot' | 'Collide' | 'Merge' | 'Split');
```

<a name="_stylish" href="#_stylish">#</a> <i>iStoryliner</i>.<b>stylish</b>(<i>names</i>, <i>times</i>, <i>style</i>)

Set the sketch style of lines

```javascript
let graph = iStoryliner.stylish(['Red cap'], [1, 20], 'Zigzag' | 'Wave' | 'Bump');
```

<a name="_reshape" href="#_reshape">#</a> <i>iStoryliner</i>.<b>reshape</b>(<i>upperPath</i>, <i>lowerPath</i>)

Changes the shape of layouts

```javascript
let graph = iStoryliner.reshape([[10, 200], [100, 200]], [[10, 400], [100, 400]]);
```

<a name="_scale" href="#_scale">#</a> <i>iStoryliner</i>.<b>scale</b>(<i>width</i>, <i>height</i>[, <i>reserveRatio</i>])

Scales the size of layouts

```javascript
let graph = iStoryliner.scale(500, 200);  // reserveRatio = false
```
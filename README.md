# Installation

With `npm`:

```
npm install @rnacanvas/draw.bases.bonds
```

# Usage

All exports of this package can be accessed as named imports.

```javascript
// some example imports
import { StraightBond, CurvedBond } from '@rnacanvas/draw.bases.bonds';
```

## `class StraightBond`

A bond composed of an SVG line element
connecting two bases
(e.g., a primary or secondary bond).

### `readonly length`

The length of the line of a straight bond.

<b>This property might not hold correct values
if a straight bond has not been added to a drawing that is part of the document body.</b>

```javascript
// an RNAcanvas drawing
var drawing = new Drawing();

// add to the document body
document.body.append(drawing.domNode);

var base1 = drawing.addBase('A');
var base2 = drawing.addBase('U');

var sb = StraightBond.between(base1, base2);

// add to the drawing
drawing.domNode.append(sb.domNode);

base1.centerX = 0;
base1.centerY = 0;

base2.centerX = 10;
base2.centerY = 0;

sb.basePadding1 = 1;
sb.basePadding2 = 2;

sb.length; // 7
```

### `atLength()`

Returns the point at a given length along a straight bond.

<b>This method may not work correctly
if a straight bond has not been added to a drawing that is part of the document body.</b>

```javascript
// an RNAcanvas drawing
var drawing = new Drawing();

// add to the document body
document.body.append(drawing.domNode);

var base1 = drawing.addBase('A');
var base2 = drawing.addBase('U');

base1.centerX = 0;
base1.centerY = 10;

base2.centerX = 0;
base2.centerY = 20;

var sb = StraightBond.between(base1, base2);

// add to the drawing
drawing.domNode.append(sb.domNode);

sb.basePadding1 = 0;
sb.basePadding2 = 0;

sb.atLength(5).x; // 0
sb.atLength(5).y; // 15

// the direction of the straight bond is also included
sb.atLength(5).direction; // Math.PI / 2
```

For negative lengths,
returns the starting point of a straight bond (i.e., point 1).

For lengths greater than the length of a straight bond,
returns the end point of the straight bond (i.e., point 2).

### `closestPoint()`

Returns the closest point along the length of a straight bond to the specified point
(as well as the length along the straight bond that the closest point is at).

```javascript
// an RNAcanvas drawing
var drawing = new Drawing();

var base1 = drawing.addBase('A');
var base2 = drawing.addBase('U');

base1.centerX = 0;
base1.centerY = 0;

base2.centerX = 100;
base2.centerY = 0;

var sb = StraightBond.between(base1, base2);

sb.basePadding1 = 0;
sb.basePadding2 = 0;

var p = sb.closestPoint({ x: 40, y: 25 });

p.x; // 40
p.y; // 0

// the length along the straight bond that the closest point is at
p.length; // 40
```

### `readonly direction`

The direction angle from point 1 to point 2 of a straight bond (in radians).

<b>This property might not hold correct values
if a straight bond has not been added to a drawing that is part of the document body.</b>

```javascript
// an RNAcanvas drawing
var drawing = new Drawing();

// add to the document body
document.body.append(drawing.domNode);

var base1 = drawing.addBase('G');
var base2 = drawing.addBase('C');

base1.centerX = 0;
base1.centerY = 0;

base2.centerX = 10;
base2.centerY = 10;

var sb = StraightBond.between(base1, base2);

// add to the drawing
drawing.domNode.append(sb.domNode);

sb.basePadding1 = 0;
sb.basePadding2 = 0;

sb.direction; // Math.PI / 4
```

### `addEventListener()`

Can be used to listen for any changes to a straight bond.

```javascript
var base1 = Nucleobase.create('G');
var base2 = Nucleobase.create('C');

var sb = StraightBond.between(base1, base2);

// any function
var listener = () => {};

sb.addEventListener('change', listener);

sb.basePadding1 += 10; // listener called
sb.setAttribute('stroke', 'blue'); // listener called

// even direct DOM node manipulations are listened for
sb.domNode.setAttribute('stroke-width', '5'); // listener called
```

### `removeEventListener()`

Allows event listeners to be removed.

```javascript
var base1 = Nucleobase.create('A');
var base2 = Nucleobase.create('U');

var sb = StraightBond.between(base1, base2);

var listener = () => {};

sb.addEventListener('change', listener);
sb.basePadding1 += 10; // listener called

sb.removeEventListener('change', listener);
sb.basePadding1 += 10; // listener not called
```

### `static recreate()`

(An alias for the `static deserialized()` method.)

Recreates a saved straight bond from its serialized form
(given the parent drawing that it's in).

The DOM node and bases of the straight bond must already be present in the parent drawing.

Throws if unable to recreate the straight bond.

```javascript
// an RNAcanvas drawing
var drawing = new Drawing();

var base1 = drawing.addBase('G');
var base2 = drawing.addBase('C');

var sb1 = StraightBond.between(base1, base2);

// add to the drawing
drawing.domNode.append(sb1.domNode);

var savedBond = sb1.serialized();

var sb2 = StraightBond.recreate(savedBond, drawing);

sb2.domNode === sb1.domNode; // true

sb2.base1 === base1; // true
sb2.base2 === base2; // true
```

## `class CurvedBond`

A bond that can be curved (e.g., often used for tertiary bonds).

See documentation [here](https://pzhaojohnson.github.io/rnacanvas.draw.bonds.curved/).

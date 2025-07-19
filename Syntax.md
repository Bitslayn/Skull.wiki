<!-- REGION Syntax -->

# Syntax

This page explains each layer of the syntax from highest containing lowest, as well as the different types

Spaces and new lines are ignored outside of quoted strings, so pretty formatting isn't strict

All pages of a book are concatenated, meaning if a block, property, or field extends beyond a page, it will still be read normally

```
#
property[
  key: value;
  key: value
]
property[
  "This value's key is [1]";
  enum: blue;
  string: "You're cute";
  number: 0.5;
  vector: 0, 1, 2, 3;
  matrix:
    1, 0, 0, 0,
    0, 1, 0, 0,
    0, 0, 1, 0,
    0, 0, 0, 1;
  boolean: true
]
#
```

<!-- REGION Structure -->

## Structure

<!-- REGION blocks -->

<details><summary><strong>blocks</strong></summary><br/>

```
#
...
#
```

Blocks outline the properties that should be applied to a skull from a book and quill

Multiple blocks can exist on a single book to define data for multiple skulls

Text can be written outside blocks without them interfering with loading, this can be used for commenting

---

</details>

<!-- ENDREGION -->
<!-- REGION properties -->

<details><summary><strong>properties</strong></summary><br/>

```
property[...]
```

Properties are used to create modelparts or tasks inside a skull

Multiple of the same property can exist inside a block

A maximum of 5 properties, including duplicates, are allowed in a block to avoid high complexity

```
...
property[...]
property[...]
...
```

---

</details>

<!-- ENDREGION -->
<!-- REGION fields -->

<details><summary><strong>fields</strong></summary><br/>

```
key: value
```

Fields, or key-value pairs, define how the property behaves

These are separated by a ;

Field keys can only be unquoted strings

Fields without a key will assume the next number key

```
value1;
key2: value2;
value3

[1] = value1
key2 = value2
[2] = value3
```

---

</details>

<!-- ENDREGION -->

<!-- ENDREGION -->
<!-- REGION Types -->

## Types

<!-- REGION strings -->

<details><summary><strong>strings</strong></summary><br/>

Strings are used a lot for enums, support both ", and ' quotations, or none at all, and supports json and escaping with \\

Unquoted strings do not support the characters `#[]:;,` and don't support spaces or escaping

<details><summary><strong>Behavior</strong></summary><br/>

Strings can either be quoted or unquoted. Unquoted strings do not support spaces. Unquoted strings are useful for enums.

Unquoted (No space support):

```
This is a string;
This is another string

[1] = "Thisisastring"
[2] = "Thisisanotherstring"
```

Quoted (Space supported):

```
"This is a string";
'This is another string'

[1] = "This is a string"
[2] = "This is another string"
```

Strings can extend beyond a single line, but will be parsed as a single line. As such, \n is required if you want to create a new line.

Incorrect:

```
"Line 1
Line 2"

[1] = "Line 1Line 2"
```

Correct:

```
"Line 1\n
Line 2"

[1] = [[Line 1
Line 2]]
```

</details>
<details><summary><strong>Examples</strong></summary><br/>

These examples use the text property

Enum:

```
text[font: default]
```

Color:

```
text[color: #000000]
```

Quoted:

```
text["This is a quoted string\n
which spans multiple lines"]
```

JSON:

```
text['[{"text":"Line 1\n", "color": "green"},{"text":"Line 2", "color": "blue"}]']
```

JSON (Escaping):

```
text['{"text":"You\'re cute"}']
```

</details>

---

</details>

<!-- ENDREGION -->
<!-- REGION numbers -->

<details><summary><strong>numbers</strong></summary><br/>

Numbers include vectors and matrices. These are simplified to use a , to separate each part or axis

<details><summary><strong>Behavior</strong></summary><br/>

Numbers can have a singular element

```
1
```

or take multiple elements to form vectors or matrices

```
-1, 0, 1
```

</details>
<details><summary><strong>Examples</strong></summary><br/>

These examples use the model property

Number:

```
model[scale: 0.5]
```

Vector:

```
model[pivot: 0, 0, 0]
```

Matrix:

```
model[matrix:
1, 0, 0, 0,
0, 1, 0, 0,
0, 0, 1, 0,
0, 0, 0, 1
]
```

</details>

---

</details>

<!-- ENDREGION -->
<!-- REGION booleans -->

<details><summary><strong>booleans</strong></summary><br/>

Booleans include `true`, `false`, and `nil`

If a value is nil or unset, it will take the default of that key

---

</details>

<!-- ENDREGION -->

<!-- ENDREGION -->

<!-- ENDREGION -->
<!-- REGION Classes -->

## Classes

<!-- REGION Color3 -->

<details><summary><strong>Color3</strong></summary><br/>

Extends number and string. Defines a color without alpha

<details><summary><strong>Behavior</strong></summary><br/>

Can take a color name,

```
white
```

a hex code with or without the #,

(Use of # must be inside a quoted string)

```
ffffff
#ffffff
```

or 3 numbers

```
1, 1, 1
```

</details>
<details><summary><strong>Examples</strong></summary><br/>

These examples use the text property

Name:

```
text[color: white]
```

Hex:

```
text[color: ffffff]
text[color: "#ffffff"]
```

Vector:

```
text[color: 1, 1, 1]
```

</details>

---

</details>

<!-- ENDREGION -->
<!-- REGION Color4 -->

<details><summary><strong>Color4</strong></summary><br/>

Extends number and string. Defines a color with alpha

<details><summary><strong>Behavior</strong></summary><br/>

Can take a color name,

```
white
```

a hex code with or without the #,

(Use of # must be inside a quoted string)

```
ffffff
ffffffff
#ffffff
#ffffffff
```

or 3 to 4 numbers

```
1, 1, 1
1, 1, 1, 1
```

</details>
<details><summary><strong>Examples</strong></summary><br/>

These examples use the text property

Name:

```
text[color: white]
```

Hex:

```
text[color: ffffffff]
text[color: "#ffffffff"]
```

Vector:

```
text[color: 1, 1, 1, 1]
```

</details>

---

</details>

<!-- ENDREGION -->

<!-- ENDREGION -->

<!-- ENDREGION -->

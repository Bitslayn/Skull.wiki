<!-- REGION Text -->

# Text

The text property creates a text task with the given fields

`text[], t[]` – Creates a normal text task with "Text" as the default text

`emoji[], e[]` – Creates a text task, appending : to the sides of the text string, setting the default billboard field to true, and changing the default string to "fox"

## Fields

<!-- REGION Definition -->

### Definition

<!-- REGION text -->

<details><summary><strong>text</strong></summary><br/>

| Aliases   | Type   | Default |
| --------- | ------ | ------- |
| text, txt | string | "Text"  |

Sets the text displayed. Supports json strings

Assumes the first non-key field if key is omitted

```
text["You're cute"]
text[text: '[{"text": "You\'re "}, {"text": "green", "color": "green"}]']
```

---

</details>

<!-- ENDREGION -->
<!-- REGION align -->

<details><summary><strong>align</strong></summary><br/>

| Aliases    | Type               | Default  |
| ---------- | ------------------ | -------- |
| align, alg | alignment (string) | "center" |

<details><summary><strong>Alignments</strong></summary><br/>

| Name   |
| ------ |
| center |
| left   |
| right  |

</details>

Sets the text alignment mode

```
text[align: center]
```

---

</details>

<!-- ENDREGION -->
<!-- REGION back -->

<details><summary><strong>back</strong></summary><br/>

| Aliases   | Type    | Default |
| --------- | ------- | ------- |
| back, bck | boolean | false   |

Sets whether the text should render on both sides instead of being one-sided

```
text[back: true]
```

---

</details>

<!-- ENDREGION -->
<!-- REGION background -->

<details><summary><strong>background</strong></summary><br/>

| Aliases        | Type                      | Default |
| -------------- | ------------------------- | ------- |
| background, bg | [Color4](#classes) (string \| number) | nil     |

Sets the background color. Supports alpha

If the alpha channel isn't set, the alpha defaults to 0.4

```
text[background: "#00000040"]
```

---

</details>

<!-- ENDREGION -->
<!-- REGION color -->

<details><summary><strong>color</strong></summary><br/>

| Aliases    | Type                      | Default    |
| ---------- | ------------------------- | ---------- |
| color, col | [Color4](#classes) (string \| number) | 1, 1, 1, 1 |

Sets the text color. Supports alpha

Alpha doesn't work when an outline color is set

Does not currently work with json

```
text[color: "#ffffffff"]
```

---

</details>

<!-- ENDREGION -->
<!-- REGION font -->

<details><summary><strong>font</strong></summary><br/>

| Aliases   | Type          | Default |
| --------- | ------------- | ------- |
| font, fnt | font (string) | default |

<details><summary><strong>Fonts</strong></summary><br/>

| Name         | Upper             | Lower             | Number             | Symbol        |
| ------------ | ----------------- | ----------------- | ------------------ | ------------- |
| default      | ABC               | abc               | 123                | !"#           |
| smallcaps    | -                 | ᴀʙᴄ               | -                  | -             |
| mono         | ＡＢＣ            | ａｂｃ            | １２３             | ！＂＃        |
| italic       | 𝐴𝐵𝐶               | 𝑎𝑏𝑐               | -                  | -             |
| bold         | 𝗔𝗕𝗖               | 𝗮𝗯𝗰               | 𝟏𝟐𝟑                | -             |
| bold_italic  | 𝘼𝘽𝘾               | 𝙖𝙗𝙘               | -                  | -             |
| times        | 𝙰𝙱𝙲               | 𝚊𝚋𝚌               | -                  | -             |
| blackboard   | 𝔸𝔹ℂ               | 𝕒𝕓𝕔               | 𝟙𝟚𝟛                | -             |
| cursive      | 𝒜𝐵𝒞               | 𝒶𝒷𝒸               | -                  | -             |
| cursive_bold | 𝓐𝓑𝓒               | 𝓪𝓫𝓬               | -                  | -             |
| fraktur      | 𝔄𝔅ℭ               | 𝔞𝔟𝔠               | -                  | -             |
| fraktur_bold | 𝕬𝕭𝕮               | 𝖆𝖇𝖈               | -                  | -             |
| circle       | ⒶⒷⒸ               | ⓐⓑⓒ               | ①②③                | -             |
| circle2      | 🅐🅑🅒               | 🅐🅑🅒               | ❶❷❸                | -             |
| square       | 🄰🄱🄲               | 🄰🄱🄲               | -                  | -             |
| square2      | 🅰🅱🅲               | 🅰🅱🅲               | -                  | -             |
| wingdings    | ✌👌👍            | ♋♌♍            | 📂📄🗏              | -             |
| morse        | ·- -··· -·-·      | ·- -··· -·-·      | ··--- ···-- ····-- | -·-·-- ·-··-· |
| E            | ＥＥＥ            | ＥＥＥ            | ＥＥＥ             | ＥＥＥ        |
| emoji        |                   |                   |                    | -             |
| vicky        |                   |                   |                    |               |
| lorem        | Lorem Ipsum Dolor | lorem ipsum dolor | -                  | -             |

</details>

Sets the text font

Does not currently work with json

```
text[font: cursive]
```

---

</details>

<!-- ENDREGION -->
<!-- REGION outline -->

<details><summary><strong>outline</strong></summary><br/>

| Aliases      | Type                      | Default |
| ------------ | ------------------------- | ------- |
| outline, out | [Color3](#classes) (string \| number) | nil     |

Sets the text outline color

```
text[outline: "#000000"]
```

---

</details>

<!-- ENDREGION -->
<!-- REGION shadow -->

<details><summary><strong>shadow</strong></summary><br/>

| Aliases     | Type    | Default |
| ----------- | ------- | ------- |
| shadow, shd | boolean | false   |

Sets whether the text should have a shadow

```
text[shadow: true]
```

---

</details>

<!-- ENDREGION -->
<!-- REGION spacing -->

<details><summary><strong>spacing</strong></summary><br/>

| Aliases      | Type   | Default |
| ------------ | ------ | ------- |
| spacing, spc | number | 1       |

Sets the number of pixels between text lines

```
text[spacing: 0]
```

---

</details>

<!-- ENDREGION -->

<!-- ENDREGION -->
<!-- REGION Render -->

### Render

<!-- REGION light -->

<details><summary><strong>light</strong></summary><br/>

| Aliases    | Type             | Default |
| ---------- | ---------------- | ------- |
| light, lgt | Vector2 (number) | nil     |

Sets the text's light level

If not set, uses the world light level

```
text[light: 15, 15]
```

---

</details>

<!-- ENDREGION -->

<!-- ENDREGION -->
<!-- REGION Transformation -->

### Transformation

<!-- REGION matrix -->

<details><summary><strong>matrix</strong></summary><br/>

| Aliases     | Type             | Default |
| ----------- | ---------------- | ------- |
| matrix, mat | Matrix4 (number) | nil     |

Sets the transformation matrix

```
text[matrix:
1, 0, 0, 0,
0, 1, 0, 0,
0, 0, 1, 0,
0, 0, 0, 1
]
```

---

</details>

<!-- ENDREGION -->
<!-- REGION pivot -->

<details><summary><strong>pivot</strong></summary><br/>

| Aliases    | Type             | Default |
| ---------- | ---------------- | ------- |
| pivot, pvt | Vector3 (number) | 0, 0, 0 |

Takes 3 numbers and sets the offset pivot

```
text[pivot: 0, 0, 0]
```

---

</details>

<!-- ENDREGION -->
<!-- REGION position -->

<details><summary><strong>position</strong></summary><br/>

| Aliases       | Type             | Default |
| ------------- | ---------------- | ------- |
| position, pos | Vector3 (number) | 0, 0, 0 |

Sets the offset position

```
text[position: 0, 0, 0]
```

---

</details>

<!-- ENDREGION -->
<!-- REGION rotation -->

<details><summary><strong>rotation</strong></summary><br/>

| Aliases       | Type             | Default |
| ------------- | ---------------- | ------- |
| rotation, rot | Vector3 (number) | 0, 0, 0 |

Sets the rotation

```
text[rotation: 0, 0, 0]
```

---

</details>

<!-- ENDREGION -->
<!-- REGION scale -->

<details><summary><strong>scale</strong></summary><br/>

| Aliases    | Type                       | Default |
| ---------- | -------------------------- | ------- |
| scale, scl | Vector3 \| number (number) | 1       |

Sets the scale

Scales uniformly if a single number is given

```
text[scale: 1]
text[scale: 1, 1, 1]
```

---

</details>

<!-- ENDREGION -->

<!-- ENDREGION -->

<!-- ENDREGION -->
<!-- REGION Model -->

# Model

The model property displays a model from my avatar's skull model tree

`model[], m[]` – Copies a model

## Fields

<!-- REGION Definition -->

### Definition

<!-- REGION index -->

<details><summary><strong>index</strong></summary><br/>

| Aliases    | Type          | Default |
| ---------- | ------------- | ------- |
| index, dex | name (string) | nil     |

<details><summary><strong>Names</strong></summary><br/>

| Name | Description                           |
| ---- | ------------------------------------- |
| head | Player head                           |
| F14  | A fighter jet added by CommanderShiji |

</details>

Sets the name of the model to copy

Assumes the first non-key field if key is omitted

```
model["You're cute"]
model[text: '[{"text": "You\'re "}, {"text": "green", "color": "green"}]']
```

---

</details>

<!-- ENDREGION -->

<!-- ENDREGION -->
<!-- REGION Render -->

### Render

<!-- REGION example -->

<details><summary><strong>example</strong></summary><br/>

| Aliases | Type | Default |
| ------- | ---- | ------- |
| -       | -    | -       |

```
text[]
```

---

</details>

<!-- ENDREGION -->

<!-- ENDREGION -->
<!-- REGION Transformation -->

### Transformation

<!-- REGION matrix -->

<details><summary><strong>matrix</strong></summary><br/>

| Aliases     | Type             | Default |
| ----------- | ---------------- | ------- |
| matrix, mat | Matrix4 (number) | nil     |

Sets the transformation matrix

```
model[matrix:
1, 0, 0, 0,
0, 1, 0, 0,
0, 0, 1, 0,
0, 0, 0, 1
]
```

---

</details>

<!-- ENDREGION -->
<!-- REGION pivot -->

<details><summary><strong>pivot</strong></summary><br/>

| Aliases    | Type             | Default |
| ---------- | ---------------- | ------- |
| pivot, pvt | Vector3 (number) | 0, 0, 0 |

Sets the offset pivot

```
model[pivot: 0, 0, 0]
```

---

</details>

<!-- ENDREGION -->
<!-- REGION position -->

<details><summary><strong>position</strong></summary><br/>

| Aliases       | Type             | Default |
| ------------- | ---------------- | ------- |
| position, pos | Vector3 (number) | 0, 0, 0 |

Sets the offset position

```
model[position: 0, 0, 0]
```

---

</details>

<!-- ENDREGION -->
<!-- REGION rotation -->

<details><summary><strong>rotation</strong></summary><br/>

| Aliases       | Type             | Default |
| ------------- | ---------------- | ------- |
| rotation, rot | Vector3 (number) | 0, 0, 0 |

Sets the rotation

```
model[rotation: 0, 0, 0]
```

---

</details>

<!-- ENDREGION -->
<!-- REGION scale -->

<details><summary><strong>scale</strong></summary><br/>

| Aliases    | Type                       | Default |
| ---------- | -------------------------- | ------- |
| scale, scl | Vector3 \| number (number) | 1       |

Sets the scale

Scales uniformly if a single number is given

```
model[scale: 1]
model[scale: 1, 1, 1]
```

---

</details>

<!-- ENDREGION -->

<!-- ENDREGION -->

<!-- ENDREGION -->
<!-- REGION Classes -->

# Classes

<!-- REGION Color3 -->

<details><summary><strong>Color3</strong></summary><br/>

Extends number and string. Defines a color without alpha

Can take a color name,

```
white
```

a hex code with or without the #,

(Use of # must be inside a quoted string)

```
rgb
rrggbb
#rgb
#rrggbb
```

or 3 numbers

```
1, 1, 1
```

---

</details>

<!-- ENDREGION -->
<!-- REGION Color4 -->

<details><summary><strong>Color4</strong></summary><br/>

Extends number and string. Defines a color with alpha

Can take a color name,

```
white
```

a hex code with or without the #,

(Use of # must be inside a quoted string)

```
rgb
rgba
rrggbb
rrggbbaa
#rgb
#rgba
#rrggbb
#rrggbbaa
```

or 3 to 4 numbers

```
1, 1, 1
1, 1, 1, 1
```

---

</details>

<!-- ENDREGION -->

<!-- ENDREGION -->
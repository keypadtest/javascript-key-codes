# JavaScript key codes

What a web page receives when someone presses a key: `event.key`, `event.code`, `event.keyCode` and `event.location` for 105 keys, as JSON and CSV. A second table shows which character each key types in 22 keyboard layouts.

The data comes from [KeypadTest](https://keypadtest.com/keycode-finder/), a free keyboard testing site that I run. To check a key on your own keyboard, open that page and press it.

## Files

| File | What is in it |
| --- | --- |
| `keycodes.json`, `keycodes.csv` | 105 keys with the values for a US English layout |
| `layouts.json`, `layouts.csv` | Characters for the letter, digit and punctuation keys in 22 layouts, with Shift and AltGr |

## Some common keys

| Key | `event.key` | `event.code` | `event.keyCode` |
| --- | --- | --- | --- |
| Enter | `"Enter"` | `"Enter"` | 13 |
| Numpad Enter | `"Enter"` | `"NumpadEnter"` | 13 |
| Escape | `"Escape"` | `"Escape"` | 27 |
| Space | `" "` | `"Space"` | 32 |
| Tab | `"Tab"` | `"Tab"` | 9 |
| Backspace | `"Backspace"` | `"Backspace"` | 8 |
| Left arrow | `"ArrowLeft"` | `"ArrowLeft"` | 37 |
| Up arrow | `"ArrowUp"` | `"ArrowUp"` | 38 |
| Right arrow | `"ArrowRight"` | `"ArrowRight"` | 39 |
| Down arrow | `"ArrowDown"` | `"ArrowDown"` | 40 |
| A | `"a"` | `"KeyA"` | 65 |
| Semicolon | `";"` | `"Semicolon"` | 186 (59 in Firefox) |

## Which one to use

- **`event.key`** is the character or the name of the key. Use it when the character matters, such as a `/` shortcut for search.
- **`event.code`** is the position of the key. Use it when the place on the keyboard matters, such as WASD in a game.
- **`event.keyCode`** is deprecated. The numbers are here so you can read and replace old code.

The same position types different characters around the world. The key that reports `"KeyQ"` types `q` on a US keyboard and `a` on a French one:

```js
const { layouts } = require("./layouts.json");

layouts.us.keys.KeyQ.key; // "q"
layouts.fr.keys.KeyQ.key; // "a"
layouts.de.keys.Slash.key; // "-"
```

To replace an old number with a modern name:

```js
const { keys } = require("./keycodes.json");

keys.filter((k) => k.keyCode === 13).map((k) => k.code);
// ["Enter", "NumpadEnter"]
```

## Columns

**keycodes**

| JSON | CSV | Meaning |
| --- | --- | --- |
| `code` | `code` | `event.code` |
| `name` | `name` | Name of the key in plain English |
| `group` | `group` | letters, digits, punctuation, editing, navigation, modifiers, function, system or numpad |
| `key` | `key` | `event.key` without Shift. Numpad keys are listed with Num Lock on |
| `keyShift` | `key_with_shift` | `event.key` with Shift, for keys that type a character |
| `keyCode` | `keycode` | `event.keyCode` in Chrome |
| `location` | `location` | 0 standard, 1 left, 2 right, 3 numpad |
| `keyCodeFirefox` | `keycode_firefox` | `event.keyCode` in Firefox |
| `numLockOff` | `key_numlock_off`, `keycode_numlock_off` | Values with Num Lock off, where they differ |
| `note` | `note` | Exceptions |

**layouts**

| JSON | CSV | Meaning |
| --- | --- | --- |
| `key` | `key` | Character without Shift |
| `shift` | `key_with_shift` | Character with Shift |
| `altgr`, `altgrShift` | `key_with_altgr`, `key_with_altgr_shift` | Characters with AltGr, where there are any |
| `dead` | `has_dead_key` | At least one character on this key is a dead key. The browser then reports `"Dead"` and waits for the next letter |

## How the values were checked

- All 105 keys were pressed as real system key events in Google Chrome 159 on Linux, and the values were read from the `keydown` event.
- The layout tables are made from Unicode CLDR release 42. The characters with and without Shift were then compared with real key presses in each layout. They matched, except for three keys where Windows and Linux differ (Shift with the `²` key in French, `3` in Turkish and the backquote key in Polish). Those keep the Windows value. AltGr characters come from CLDR and were not compared.
- The Firefox values, and the Mac values in the notes, come from the [MDN page about keyCode](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/keyCode). They were not tested again.

## Limits

- `keyCode` also depends on the layout. The table shows US English. On a German layout, for example, the key that reports `"Semicolon"` types `ö` and gives 192.
- The layouts are the Windows versions, except Colemak, which is made from the Mac file and has no AltGr characters here. Mac layouts of the same language can differ.
- The Canadian table is the Canadian Multilingual Standard layout. The Canadian French layout puts some symbols on other keys.
- A page never receives the Fn key on most keyboards, so it is not in the table.

Found a wrong value? Please open an issue with your browser, system and keyboard layout.

## Licence

The files are free to use under the [MIT licence](LICENSE). The layout tables are made from Unicode CLDR data, which has its own [Unicode licence](LICENSE-UNICODE.txt).

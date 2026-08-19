# TextArea

Wraps an `lv_textarea` widget: an editable text field supporting single- or multi-line input, a cursor, placeholder text, password masking, character filtering, and text selection.

Also has every method on the shared Obj base — see [Widget Basics](Widget-Basics) for positioning, styling, events, and memory ownership.

## Constructor

```go
func NewTextArea(parent *Obj) *TextArea

ta := lvgl.NewTextArea(disp.ScreenActive())
```

## Types & constants

- `TextAlign uint32` — mirrors `lv_text_align_t`, passed to `SetAlign`.
  - `TextAlignAuto` — align based on the text's script/direction.
  - `TextAlignLeft` — left-align.
  - `TextAlignCenter` — center-align.
  - `TextAlignRight` — right-align.

## Methods

**Text content**

- `SetText(text string)` — replaces the text area's content.
- `Text() string` — returns the current content.
- `AddChar(c rune)` — inserts a single character (a Unicode code point) at the cursor.
- `AddText(text string)` — inserts text at the cursor.
- `DeleteChar()` — deletes the character before the cursor (backspace).
- `DeleteCharForward()` — deletes the character after the cursor (delete key).
- `SetInsertReplace(text string)` — sets a string to substitute for the next `AddText`/typed insertion (consumed after one use).

**Placeholder**

- `SetPlaceholderText(text string)` — sets the text shown when the text area is empty.
- `PlaceholderText() string` — returns the placeholder text.

**Password mode**

- `SetPasswordMode(enable bool)` — enables/disables masking entered characters.
- `PasswordMode() bool` — reports whether password masking is enabled.
- `SetPasswordBullet(bullet string)` — sets the string used to mask characters in password mode.
- `PasswordBullet() string` — returns the mask string.
- `SetPasswordShowTime(ms uint32)` — sets how long, in milliseconds, a newly typed character stays visible before masking.
- `PasswordShowTime() uint32` — returns that duration.

**Cursor**

- `SetCursorPos(pos int32)` — moves the cursor to the given character index.
- `CursorPos() uint32` — returns the cursor's current character index.
- `SetCursorClickPos(enable bool)` — enables/disables moving the cursor by clicking/tapping.
- `CursorClickPos() bool` — reports whether clicking/tapping moves the cursor.
- `CursorRight()` / `CursorLeft()` — move the cursor one character right/left.
- `CursorDown()` / `CursorUp()` — move the cursor one line down/up.
- `CurrentChar() rune` — returns the Unicode code point immediately before the cursor.

**Input constraints**

- `SetOneLine(enable bool)` — restricts the text area to a single line.
- `OneLine() bool` — reports whether restricted to one line.
- `SetAcceptedChars(list string)` — restricts input to only the characters in `list`.
- `AcceptedChars() string` — returns the accepted character set, if any was set.
- `SetMaxLength(n uint32)` — limits how many characters can be entered.
- `MaxLength() uint32` — returns the maximum character count, if one was set.

**Selection & alignment**

- `SetTextSelection(enable bool)` — enables/disables text selection (e.g. via shift+arrow or click-drag).
- `TextSelection() bool` — reports whether selection is enabled.
- `SetAlign(align TextAlign)` — sets the text's horizontal alignment.

**Internals**

- `Label() *Obj` — returns the internal label object holding the text area's text.

## Example

```go
package main

import "lvgl"

func main() {
	lvgl.Init()
	disp := lvgl.SDLWindowCreate(480, 320, "textarea")
	screen := disp.ScreenActive()

	ta := lvgl.NewTextArea(screen)
	ta.SetPlaceholderText("Enter password")
	ta.SetPasswordMode(true)
	ta.SetOneLine(true)
	ta.SetMaxLength(32)
	ta.SetSize(200, 40)
	ta.Center()

	ta.AddEventCB(lvgl.EventValueChanged, func(e *lvgl.Event) {
		println("length:", len(ta.Text()))
	})

	lvgl.Run(disp)
}
```

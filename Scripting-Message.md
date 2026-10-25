# Functions
### `Message.Fatal(message_string)`

> Displays a dialog with a fatal error message and immediately terminates the running game. Equivalent to the engine's `FatalError()` function.

**Arguments:**
- `message_string` - String containing the error message to display.

**Return value:** `null`

---
### `Message.Warning(message_string)`

> Displays a dialog with a warning message. Only visible in tool applications or in game with `con_bNoWarnings = 0`. Equivalent to the engine's `WarningMessage()` function.

**Arguments:**
- `message_string` - String containing the warning message to display.

**Return value:** `null`

---
### `Message.Info(message_string)`

> Displays a dialog with an info message. Equivalent to the engine's `InfoMessage()` function.

**Arguments:**
- `message_string` - String containing the info message to display.

**Return value:** `null`

---
### `Message.Question(message_string)`

> Displays a dialog with a yes-or-no question. Equivalent to the engine's `YesNoQuestion()` function.

**Arguments:**
- `message_string` - String containing the question to display.

**Return value:** `bool` with the answer depending on the selected dialog button.

---
### `Message.Log(message_string)`

> Prints a message in console for debugging purposes. Equivalent to the engine's `CPutString()` function.

**Arguments:**
- `message_string` - String containing the message to print.

**Return value:** `null`

## Question: "Unicode? What does that have to do with keyboard keys? 🤔"

### Technical Answer:
* Yes, the Windows API also allow you to specify Unicode "Code Points" to send Unicode Characters as if they were text input
   * Specifically, the [KEYBDINPUT](https://learn.microsoft.com/en-us/windows/win32/api/winuser/ns-winuser-keybdinput) data type, used with the [SendInput](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-sendinput) function, has a flag to pass in Unicode code points
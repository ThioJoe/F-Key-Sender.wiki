## Question: "Unicode? What does that have to do with keyboard keys? 🤔"

### Technical Answer:
* Yes, the Windows API also allow you to specify Unicode "Code Points" to send Unicode Characters as if they were text input
   * Specifically, the [KEYBDINPUT](https://learn.microsoft.com/en-us/windows/win32/api/winuser/ns-winuser-keybdinput) data type, used with the [SendInput](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-sendinput) function, has a flag to pass in Unicode code points


## How Unicode Codepoints Work

Each Unicode character is assigned a unique number called a code point. These code points are typically represented in hexadecimal format, prefixed with "U+". For example:

- U+0041 represents the Latin capital letter "A"
- U+03A9 represents the Greek capital letter "Ω" (Omega)
- U+1F600 represents the "Grinning Face" emoji 😀

Some characters, particularly certain emojis, are composed of multiple code points joined together using a special character called a "Zero-Width Joiner" (ZWJ), represented by the hex code 0x200D. More examples of this later.

# Using Unicode Codepoints in the App

 - For typical usage, enter the Unicode code point in one of the following formats:
   - With "U+" prefix: `U+1F600` (It is OK if the `U+` part is in the text box, it will be automatically be removed/ignored)
   - Without prefix: `1F600`

 - For complex characters consisting of multiple emojis combined via Zero-Width-Joiner, ideally separate the multiple code points with one of these formats:

      - By Using Spaces between them:
         - `1F468 200D 1F33E`
      - By keeping the `U+` prefix for each. Either of these would work:
         - `U+1F468 U+200D U+1F33E`
         - `U+1F468U+200DU+1F33E`
 - Edge Cases: If you don't separate the codepoints by spaces or `U+`, it _should_ still work if ALL codepoints are of the same length
      - Example: Notice with `1F468 200D 1F33E`, the ZWJ (`200D`) is only 4 characters, while the others are 5
         - Combining them as-is would NOT work: `1F468200D1F33E` (The app can't figure out where one code starts and another ends)
         - But adding a leading 0 to the ZWJ (so `200D`) to make them all 5 characters, _then_ combining, SHOULD work: `1F4680200D1F33E`
            - If spaces or U+ aren't present the app will try to parse it by checking if the string length is divisible by 5, then 4
            - It is possible for this to lead to incorrect parsing, so it is still best to keep the codepoints separated

# General Info:
### Resources for virtual key codes:
* Microsoft Learn Article: [Virtual-Key Codes](https://learn.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes)
   * The "value" column in the table is what you would use.

### Resources for scan codes:
* Microsoft Learn Article: [Keyboard Input Overview](https://learn.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes)
   * Scroll down to the table of scan codes. The column that says "Scan 1 Make" is what you would use.

## What Are Virtual Key codes vs Scan Codes
* Scan codes are the raw values sent from the keyboard. They may represent different intended keys/letters/buttons depending on the keyboard itself, such as the country and language for which it was made. Changing the language on your computer will not change the scan codes sent from your keyboard, but it will change the "resulting" value that Windows prints.
* Virtual key codes are basically codes that represent the "resulting" keypress. It is the identity of the keypress after Windows has 'translated' it from the hardware scan code to the corresponding key for the OS's current language.

## Tips for using VK Codes
* As far as I'm aware, when using `VK Code` mode, the code should only ever be two characters max (the 0x doesn't count, that just identifies it as a hex value)

## Tips for using Scan Codes
* Scan codes are mostly 1-Byte (2 characters, again ignoring the 0x), but some of them are "extended" scan codes which are two bytes and begin with `E0`.
* The app supports both regular and extended scan codes, so 
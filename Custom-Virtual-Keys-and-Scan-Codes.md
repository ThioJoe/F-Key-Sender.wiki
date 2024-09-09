# General Info:
### Resources for virtual key codes:
* Microsoft Learn Article: [Virtual-Key Codes](https://learn.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes)
   * The "value" column in the table is what you would use.

### Resources for scan codes:
* Microsoft Learn Article: [Keyboard Input Overview](https://learn.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes)
   * Scroll down to the table of scan codes. The column that says "Scan 1 Make" is what you would use.

# What Are Virtual Key codes vs Scan Codes
* Scan codes are the raw values sent from the keyboard. They may represent different intended keys/letters/buttons depending on the keyboard itself, such as the country and language for which it was made. Changing the language on your computer will not change the scan codes sent from your keyboard, but it will change the "resulting" value that Windows prints.
* Virtual key codes are basically codes that represent the "resulting" keypress. It is the identity of the keypress after Windows has 'translated' it from the hardware scan code to the corresponding key for the OS's current language.
* Sending via a Scan Code is closer to simulating actual hardware input

# Tips for using VK Codes
* As far as I'm aware, when using `VK Code` mode, the code should only ever be two characters max (the 0x doesn't count, that just identifies it as a hex value)

### Example: VK Code for 0 Key (0x30):

<img width="150" alt="image" src="https://github.com/user-attachments/assets/9d7b84ab-2916-433b-b2cb-f4abedce3d5b">

# Tips for using Scan Codes
* Scan codes are mostly 1-Byte (2 characters, again ignoring the 0x), but some of them are "extended" scan codes which are two bytes (four characters) and begin with `E0`.
  * Note: Regular, non-extended scan codes may be written with a pair of extra zero's like `0x0044` instead of `0x44`, but that is OK, both will work
* The app supports both regular and extended scan codes

### Example: Scan Code for F10 Key (0x44):
<img width="150" alt="image" src="https://github.com/user-attachments/assets/34600010-6626-4a23-9200-3db9a9d58528">
<img width="153" alt="image" src="https://github.com/user-attachments/assets/63169e10-9197-4245-b072-3471a8f36904">

### Example: Scan Code for Media Play/Pause Key (0xE022)
Note that this key uses an extended key code, as identified by the `E0` in the first part

<img width="150" alt="image" src="https://github.com/user-attachments/assets/cd102427-25fa-4104-9b2c-7b9d5f832b9c">



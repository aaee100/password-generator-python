
# Building a Password Generator with Python and Tkinter

## Introduction

The Password Generator is a desktop application built with Python and Tkinter. It creates multiple passwords according to settings selected by the user, including password length, letter case, numbers, and individual symbols.

The project started as a simple random password generator and gradually developed into a more configurable application. During development, the character-generation logic was improved to guarantee required characters, the random-generation method was changed to Python's `secrets` module, and input validation was strengthened.

This project demonstrates practical Python programming concepts, including GUI development, secure random generation, string manipulation, and error handling.

## Features

The application provides the following features:

- Generate multiple passwords in one operation
- Set the desired password length
- Choose how many passwords to generate
- Select lowercase-only, uppercase-only, or mixed-case letters
- Specify the exact number of uppercase letters in mixed-case mode
- Include or exclude letters and numbers
- Select individual symbols using checkboxes
- Guarantee that every selected symbol appears at least once
- Shuffle password characters before displaying the results
- Display each generated password on a separate line
- Validate input and display helpful error messages

Generated passwords are displayed locally in the application. They are not saved to files or sent to an external service.

## Technologies Used

### Python

Python handles the password-generation logic, input validation, and application behavior.

### Tkinter and ttk

Tkinter provides the graphical interface. The application uses labels, entry fields, radio buttons, checkboxes, buttons, and a scrollable text area.

### `secrets`

The `secrets` module provides security-focused random selection. It is used to select password characters and shuffle the completed password.

### `string`

The `string` module provides predefined character groups, including uppercase letters, lowercase letters, and digits.

All these modules are part of Python's standard library, so no external packages are required.

## How the Application Works

The user first enters the desired password length and the number of passwords to generate. They then select a letter-case mode, choose whether to include letters and numbers, and select individual symbols.

When the user clicks **Generate Passwords**, the application reads the settings and validates them before generating any results.

For each password, the program:

1. Adds any required uppercase letters in mixed-case mode.
2. Adds every selected symbol at least once.
3. Calculates how many character positions remain.
4. Fills those positions from the enabled character pool.
5. Shuffles the characters using `secrets.SystemRandom()`.
6. Joins the characters into a password and adds it to the results.

The process repeats until the requested number of passwords has been generated. The results are then displayed in the scrollable output area, with each password on its own line.

## Character Selection and Password Requirements

An important part of the project was making the character-selection settings behave consistently.

### Lowercase Only

Letters are selected from the lowercase alphabet. If numbers are enabled, digits can also be used. Every individually selected symbol is included at least once.

### Uppercase Only

Letters are selected from the uppercase alphabet. Enabled numbers and selected symbols can also appear in the password.

### Mixed Case

The user specifies the exact number of uppercase letters. The remaining positions can contain lowercase letters, enabled numbers, and selected symbols.

The selected symbols are guaranteed to appear at least once in every generated password. Numbers are available for the remaining positions when enabled, but the program does not guarantee that a digit will appear in every password.

This distinction between required characters and optional character choices is important. Required characters are added first, while the remaining positions are filled from the configured character pool.

## Secure Random Generation

The first version of the application used Python's `random` module. During development, this was replaced with the built-in `secrets` module.

The change was made because password generation requires security-focused randomness. The program now uses `secrets.choice()` to select characters and `secrets.SystemRandom().shuffle()` to shuffle the completed password.

Using `secrets` is a more appropriate choice for generating passwords than using the general-purpose `random` module.

Secure random selection is only one part of password generation, however. The program must also handle character requirements correctly and validate the user's settings.

## Input Validation

The application checks the user's settings before generating passwords.

The validation includes:

- Password length and number of passwords must be positive integers.
- In mixed-case mode, the uppercase count must be between zero and the password length.
- At least one character type must be selected.
- Uppercase letters cannot be requested when **Include Letters** is disabled.
- The required uppercase letters and selected symbols must fit within the requested password length.

If a setting is invalid, the application displays an error or warning message instead of continuing with an invalid configuration.

## Development Process and Challenges

The project began with a straightforward request: create a graphical password generator where users could choose password length, character types, and the number of passwords.

The first version used Tkinter for the interface and Python's `random` module to select characters. It provided basic checkboxes for letters, numbers, and symbols.

The next stage introduced more detailed customization. Users could choose lowercase-only, uppercase-only, or mixed-case letters, specify the number of uppercase letters in mixed mode, and select individual symbols through checkboxes.

### Guaranteeing Required Characters

One of the first problems appeared when testing the uppercase and symbol requirements. The program could add the requested characters and then shuffle and trim the password. This meant some required characters could be removed.

The generation logic was redesigned so that required characters are added first, the remaining positions are filled afterward, and the completed list is shuffled without trimming it.

This guarantees the requested uppercase count in mixed mode and at least one occurrence of every selected symbol, provided the requirements fit within the password length.

### Switching to `secrets`

Another important improvement was replacing `random` with `secrets`. During this change, an error occurred because some old `random` calls remained in the code after the import had been changed.

All password-generation and shuffling operations were then updated to use `secrets`.

### Correcting Character-Selection Behavior

Further review revealed that lowercase-only and uppercase-only modes were filling the entire password with letters. As a result, the separate number and symbol options were ignored in those modes.

The character pool was revised so that the selected letter case controls which letters are available, while enabled numbers and selected symbols can still be included.

The uppercase-count validation was also improved. The program now rejects negative values and values greater than the requested password length.

### Fixing the Output

A final issue affected how generated passwords were displayed. They appeared on one line instead of separate lines because the output string used an incorrectly escaped newline.

The output was corrected to join the results using a real newline character, making each password easier to read and select.

## Project Structure

The repository can use the following structure:

```text
password-generator-python/
├── password_generator.py
├── building-password-generator-python.md
├── screenshots/
│   └── main-window.png
├── requirements.txt
├── .gitignore
└── README.md
```

The main Python file contains the GUI and password-generation logic. The README explains how to install and use the application, while this article describes its design and development.

## Challenges and Lessons Learned

This project provided experience with several useful programming concepts:

- **GUI development:** Building a desktop interface with Tkinter.
- **Secure random generation:** Using Python's `secrets` module for password generation.
- **Input validation:** Checking numeric values and character requirements before generation.
- **String manipulation:** Combining different character groups while preserving the requested password length.
- **Error handling:** Displaying useful messages when settings are invalid.
- **Testing and debugging:** Identifying problems with character requirements, module references, and output formatting.

One important lesson was the need to distinguish between required characters and characters that are simply available for selection. Adding required characters first and filling the remaining positions afterward makes the generation process easier to reason about and test.

## Limitations and Possible Improvements

The application provides customizable password generation, but several features could be added in future versions:

- Add a button to copy a selected password to the clipboard.
- Add an option to clear the output area.
- Introduce presets for common password configurations.
- Allow users to define their own symbol sets.
- Add an option to exclude ambiguous characters.
- Provide password-strength guidance as an estimate rather than a guarantee.

## Compatibility and Dependencies

The application uses only Python's standard library and requires no external packages.

The program was tested with:

- Python 3.7.3
- Python 3.14.10

Tkinter is included with many Python installations, although some Linux distributions package it separately.

## Conclusion

The Password Generator developed from a basic graphical utility into a more configurable application with security-focused random generation and explicit character requirements.

The development process highlighted the importance of testing edge cases, validating user input, and ensuring that the interface behaves consistently with the underlying generation logic.

The result is a compact Python project that demonstrates Tkinter, the `secrets` module, input validation, and practical problem-solving.

# Password Generator

A desktop password generator built with **Python** and **Tkinter**. It creates multiple passwords using Python's built-in `secrets` module for security-focused random generation.

## Features

- Generate multiple passwords in one operation
- Choose the desired password length
- Select the number of passwords to generate
- Choose lowercase-only, uppercase-only, or mixed-case letters
- Specify the exact number of uppercase letters in mixed-case mode
- Include or exclude letters and numbers
- Select individual symbols using checkboxes
- Guarantee that every selected symbol appears at least once
- Securely shuffle generated characters
- Display each password on a separate line
- Validate input and show error messages
- Display passwords locally without saving or transmitting them

## Requirements

- Python 3.7 or newer
- Tkinter

The application uses only Python's standard library. No external packages or `pip install` step are required.

Tkinter is included with many Python installations, although some Linux distributions package it separately.

## Installation and Usage

Clone the repository:

```bash
git clone https://github.com/yourusername/password-generator-python.git
cd password-generator-python
```

Run the application:

```bash
python password_generator.py
```

## How to Use

1. Enter the desired password length.
2. Enter the number of passwords to generate.
3. Choose lowercase-only, uppercase-only, or mixed-case mode.
4. If using mixed case, enter the required number of uppercase letters.
5. Choose whether to include letters and numbers.
6. Select the individual symbols that should appear in every password.
7. Click **Generate Passwords**.

The generated passwords appear in the output area, with one password per line.

## Character-Selection Behavior

The letter-case setting controls the case of letters. It does not prevent enabled numbers or selected symbols from being included.

- **Lowercase Only:** Letters are lowercase. Enabled numbers can be used, and every selected symbol appears at least once.
- **Uppercase Only:** Letters are uppercase. Enabled numbers can be used, and every selected symbol appears at least once.
- **Mixed Case:** The specified number of uppercase letters is guaranteed. Remaining positions can contain lowercase letters, enabled numbers, and selected symbols.

**Include Letters** controls whether letters are available. **Include Numbers** adds digits to the character pool.

Every selected symbol is guaranteed to appear at least once in each password. Numbers are eligible for the remaining positions but are not guaranteed to appear in every password.

## Input Validation

The application checks that:

- Password length and password count are positive integers.
- The mixed-case uppercase count is between zero and the password length.
- At least one character type is selected.
- Letters are enabled if uppercase letters are requested.
- Required uppercase letters and selected symbols fit within the requested password length.

Invalid settings produce an error or warning message instead of generating a password.

## Secure Random Generation

The application uses Python's built-in `secrets` module instead of the general-purpose `random` module.

- `secrets.choice()` selects password characters.
- `secrets.SystemRandom().shuffle()` shuffles the completed password.

Generated passwords are displayed locally. They are not written to files or sent to an external service.

Avoid sharing generated passwords or storing them in an unprotected location.

## Example Configuration

```text
Password Length: 16
Number of Passwords: 5
Letter Case: Mixed Case
Uppercase Letters: 3
Include Letters: Yes
Include Numbers: Yes
Symbols: ! @ # $
```

Each generated password contains exactly three uppercase letters and at least one occurrence of each selected symbol. Remaining positions are filled from the enabled character pool.

## Project Structure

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

## Compatibility

The application was tested with:

- Python 3.7.3
- Python 3.14.10

It uses only the Python standard library.

## Possible Future Improvements

- Add a copy-to-clipboard button.
- Add a button to clear the output.
- Add password-generation presets.
- Allow custom symbol sets.
- Add an option to exclude ambiguous characters.
- Provide password-strength guidance.

## License

This project is available for educational and portfolio purposes.

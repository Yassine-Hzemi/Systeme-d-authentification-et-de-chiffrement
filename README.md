# Authentication and encryption toolkit

A Python command-line program built for a computer security course. It combines account sign-up and login with a few classic cryptography exercises.

## Features

- **Sign-up and login.** Checks e-mail format and enforces a strong password (8+ characters with upper case, lower case, digit and symbol).
- **SHA-256 hashing.** Hashes any word you type.
- **Dictionary attack.** Checks whether a word appears in a word list, to show why common passwords are weak.
- **Caesar cipher.** Encrypts and decrypts text with a chosen shift.
- **Data collection.** Collects a small dataset and plots it with Matplotlib.

## Run it

```bash
pip install matplotlib
python PythonDS.py
```

The menu guides you through each option. Accounts are stored in `Enregistrement.txt` and the word list in `dictionnaire.txt`.

> This is a teaching project. It stores passwords in plain text on purpose, to keep the exercise simple. Don't reuse this approach in a real application.

## Author

**Yassine Hzemi**, AI and Data Engineer. [LinkedIn](https://www.linkedin.com/in/yassine-hzemi/)

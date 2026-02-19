# Caesar Cipher in Python
[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](https://python.org)

This project is a complete implementation of the **Caesar Cipher** algorithm using Python.  
It supports both **encryption** and **decryption** through separate, clearly defined functions.

The Caesar Cipher is a classical substitution cipher where each letter in a message is shifted a fixed number of positions in the alphabet.

---

## Features

- Encrypt plain text using a shift value
- Decrypt encrypted text using the same shift
- Separate `encrypt` and `decrypt` functions for clarity
- Input validation for shift values
- Preserves non-alphabetic characters (spaces, punctuation)
- Works with uppercase and lowercase letters

---

## Project Structure

- `caesar()` – Core function that applies the cipher logic
- `encrypt()` – Encrypts a message using the Caesar Cipher
- `decrypt()` – Decrypts a message by reversing the shift

---

## How It Works

1. Each letter in the text is shifted forward or backward in the alphabet.
2. The shift value must be an integer between **1 and 25**.
3. If `encrypt=True`, the text is encrypted.
4. If `encrypt=False`, the text is decrypted.
5. Characters that are not letters are left unchanged.

---

## Example Usage

```python
encrypted_text = encrypt("Hello World", 3)
print(encrypted_text) #Khoor Zruog

decrypted_text = decrypt(encrypted_text, 3)
print(decrypted_text) #Hello World
```

---

## Input Validation

If the shift value is not an integer, the function returns an error message. If the shift value is outside the valid range of 1 to 25, the function returns an error message. This prevents invalid cipher operations.

## Technologies Used

Python 3

## Purpose of the Project

This project was created to practice Python functions, default parameters, conditional logic, and to implement a classical cryptography algorithm in a clean and readable way.

## Notes

This implementation is intended for educational purposes only and should not be used for real-world encryption or security applications.


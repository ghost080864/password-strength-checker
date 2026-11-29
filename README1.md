# 🔐 Password Strength Checker

A browser-based tool that rates how strong a password is and explains how to improve it. Everything runs locally, so the password is never sent anywhere.

## 🚀 Live Demo

**👉 [Try Password Strength Checker live](https://ghost080864.github.io/password-strength-checker/)**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Open%20App-2ea44f?style=for-the-badge)](https://ghost080864.github.io/password-strength-checker/)

> Works in any modern browser, on desktop and mobile. No installation needed.

## Features
- Live 5-level strength meter (Very weak to Very strong)
- Checklist: length, lowercase, uppercase, number, symbol
- Detects common passwords, repeated characters and simple sequences (aaa, 1234, abc)
- Entropy (bits) and estimated time to crack
- Secure password generator using `crypto.getRandomValues`
- Show/hide toggle, copy button, keyboard-friendly and mobile-friendly

## How it works
Entropy = length × log2(character pool size). The pool grows with each character type used. Common passwords and patterns reduce the score. Crack time assumes 10 billion guesses per second.

## Run it
Open `index.html` in any browser, or use GitHub Pages: `https://ghost080864.github.io/password-strength-checker/`

## Built with
HTML, CSS, vanilla JavaScript, Web Crypto API

## Future improvements
- Check against a larger breached-password list
- Passphrase generator

## Author
[@ghost080864](https://github.com/ghost080864)

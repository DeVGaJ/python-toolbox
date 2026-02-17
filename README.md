# python-toolbox
A simple but useful Python CLI tool – a password generator with optional clipboard support.

Tool: Password Generator

Generate strong random passwords with customizable length and character sets (uppercase, lowercase, digits, symbols).

```bash
Dependencies
· Standard library only – works out of the box with Python 3.
· Optional pyperclip for clipboard copy: pip install pyperclip
```
Installation & Usage

1. Clone the repository.
2. Run the script directly:
```bash
   python password_gen.py --length 16 --copy
   ```
3. Make it executable (Linux/macOS):
   ```bash
   chmod +x password_gen.py
   ./password_gen.py
   ```
Example Output

```
$ python password_gen.py -l 20 --no-symbols
aB3dE5fGhIjKlMnOpQr
```


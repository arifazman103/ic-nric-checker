# 🔐 IC Singapore NRIC / FIN Checker

A Python implementation of Singapore's official NRIC and FIN checksum algorithm, built as a coding challenge to validate national identity numbers programmatically.

---

## 📌 What It Does

Given a Singapore NRIC or FIN number (e.g. `S1234567D`), the script:

- Validates the **prefix letter** — supports `S` and `T` (citizens / PRs) and `F` and `G` (foreigners)
- Applies the **official weighted-sum modulo 11 algorithm** across the 7 numeric digits
- Maps the remainder to a **prefix-specific lookup table** to derive the expected check digit
- Returns whether the final letter is **correct**, or what it **should be** if wrong

---

## 🛠 How to Run

**Requirements:** Python 3.x — no external libraries needed.

```bash
# Open the notebook in Jupyter
jupyter notebook "IC_Python_Challenge_1_-_Arif.ipynb"
```

Or run inline:

```python
test_nric = input("Please enter NRIC: ")
result = check_nric(test_nric)
print(result)
```

**Example output:**

```
Please enter NRIC: S8765432D
Correct! Remainder is 3, The last letter is D

Please enter NRIC: S9880610F
Wrong! We have calculated it should be E
```

---

## 🔢 Algorithm Overview

| Step | Action |
|------|--------|
| 1 | Extract the 7 numeric digits (positions 2–8) |
| 2 | Multiply each digit by its weight: `(2, 7, 6, 5, 4, 3, 2)` |
| 3 | Sum all products |
| 4 | Take `sum mod 11` to get a remainder (0–10) |
| 5 | Look up the remainder in the prefix-specific table |
| 6 | Compare to the input's last letter |

**Lookup tables:**

| Prefix | Table |
|--------|-------|
| S | J A B C D E F G H I Z |
| T | G H I Z J A B C D E F |
| F | X K L M N P Q R T U W |
| G | R T U W X K L M N P Q |

---

## 📁 File Structure

```
ic-nric-checker/
├── IC_Python_Challenge_1_-_Arif.ipynb   ← Main notebook
└── README.md
```

---

## 👤 Author

**Mohamed Arif Bin Noor Azman**  
[github.com/arifazman103](https://github.com/arifazman103)

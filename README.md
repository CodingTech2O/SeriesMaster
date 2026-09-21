# SeriesMaster
*A Python library for various mathematical series operations*
 

![Python](
https://img.shields.io/badge/Python-3.6%2B-blue
)  
![License](
https://img.shields.io/badge/License-MIT-blue
)  
![Version](
https://img.shields.io/badge/Version-0.2-blue
)  

---

##  Installation  
You can install this library from PyPI using:  

```sh
pip install SeriesMaster
```

---

## Features  
- Perform mathematical operations on series  
- Includes a variety of series manipulation functions  
- Lightweight and easy to use  

---

## Usage

Every series is a class. You build it once, then ask it questions.

```python
from SeriesMaster.MathSer.ProgSer import ArthSer, GeoSer
from SeriesMaster.MathSer.BonAcci import FibSer
from SeriesMaster.MathSer.PrimeNumbers import Prime
from SeriesMaster.MathSer.PasTri import PasTri

# Arithmetic series: 10 terms, starting at 2, going up by 3
a = ArthSer(10, 2, 3)
a.FullSer()       # (2, 5, 8, 11, 14, 17, 20, 23, 26, 29)
a.Sum()           # 155
a.LastTerm()      # 29
a.PrimeNumbers()  # [2, 5, 11, 17, 23, 29]
a.IsInSer(11)     # True

# Geometric series: 6 terms, starting at 3, ratio 2
GeoSer(6, 3, 2).FullSer()   # [3, 6, 12, 24, 48, 96]

# First 10 Fibonacci numbers, and which of them are even
f = FibSer(10)
f.FullSer()       # [1, 1, 2, 3, 5, 8, 13, 21, 34, 55]
f.GetEven()       # [2, 8, 34]

# Primes up to 30, and the twin-prime pairs among them
Prime(30).TwinPrimes()      # [(3, 5), (5, 7), (11, 13), (17, 19)]

# Row 5 of Pascal's triangle
PasTri(5).FullSer()         # (1, 5, 10, 10, 5, 1)
```

Most series also share these helpers: `Sum()`, `Mean()`, `Median()`, `GetEven()`, `GetOdd()`, `PrimeNumbers()`, `IsInSer(n)`, `AddSer(x)`, `MulSeries(x)` and `Plot()` (needs matplotlib). Call `Help()` on any series to see its full list.

**Also included:** `HarmSer` (harmonic), `TribSer` (Tribonacci), `LucasSer`, `SquareSer`, `CubicSer`, `Factors`, `HardCodeMathSer` (wrap your own list), and `RepeatingPatternSer` / `GrowingPatternSer` in `SeriesMaster.PatternSer`.

---

##  Contributing  
Want to improve SeriesMaster? Feel free to open an issue or submit a pull request!  

---

## Author  
**Aditya Sharan** – Creator of SeriesMaster  
- Age: **11 years**  
- Interested in AI & Python  

---

## Contact  
For queries, open an issue on GitHub.  

---

YT link:

https://www.youtube.com/watch?v=1MNzuzmTM70&t=36s&pp=ygUMU2VyaWVzTWFzdGVy

PyPi link:

https://pypi.org/project/SeriesMaster/

GitHub link:
https://github.com/CodingTech2O/SeriesMaster.git

# Slot Machine

A simple browser-based slot machine game.

## How to Play
Open `index.html` in a web browser and click **SPIN**.

## Rules
- Each of the 3 slots independently shows **1**, **2**, or **3** with equal probability.
- **All the same numbers** (111, 222, or 333): Instant win.
- **All different numbers** (any permutation of 1, 2, 3): You roll a fair d20. You win if the result is a multiple of 3 (i.e., 3, 6, 9, 12, 15, or 18).
- Any other outcome (exactly two the same and one different): Lose.

## Odds of Winning

Total possible slot outcomes: \(3^3 = 27\), all equally likely.

- All same: 3 ways → probability \(3/27 = 1/9 \approx 11.11\%\) (instant win)
- All different: \(3! = 6\) ways → probability \(6/27 = 2/9 \approx 22.22\%\)
- Other: 18 ways → lose

Conditional probability of winning given all different (d20 multiple of 3): \(6/20 = 0.3\)

Therefore:
\[
P(\text{win}) = \frac{1}{9} + \frac{2}{9} \times \frac{3}{10} = \frac{1}{9} + \frac{1}{15} = \frac{5}{45} + \frac{3}{45} = \frac{8}{45} \approx 0.1778 \ (17.78\%)
\]

Enjoy!
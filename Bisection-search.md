Root-finding algorithm by dividing a problem in half and making guesses about the result.

- https://en.wikipedia.org/wiki/Bisection_method

Awfully similar to the binary search method; in which a finite element of items are continuously divided and have its center compared against a query. This looks to apply to continuous functions rather than a series of arbitrary, yet sorted, numbers.

This is apparently a slow algorithm, well suited for brute-force attempts.

**Example**

```python
def bisection_search(x):
    epsilon = 0.01  # Range within which an answer is accepted
    numGuesses = 0  # Tracking guesses for final report
    low = 0.0
    high = x
    ans = (high + low)/2.0

    while abs(ans**2 - x) >= epsilon:
        print('low = {:<10} high = {:<10} ans = {}'.format(low, high, ans))
        numGuesses += 1
        if ans**2 < x:
            low = ans
        else:
            high = ans
        ans = (high + low)/2.0
    print('numGuesses = ' + str(numGuesses))
    print(str(ans) + ' is close to square root of ' + str(x))

bisection_search(12)

# low = 0.0        high = 12         ans = 6.0
# low = 0.0        high = 6.0        ans = 3.0
# low = 3.0        high = 6.0        ans = 4.5
# low = 3.0        high = 4.5        ans = 3.75
# low = 3.0        high = 3.75       ans = 3.375
# low = 3.375      high = 3.75       ans = 3.5625
# low = 3.375      high = 3.5625     ans = 3.46875
# low = 3.375      high = 3.46875    ans = 3.421875
# low = 3.421875   high = 3.46875    ans = 3.4453125
# low = 3.4453125  high = 3.46875    ans = 3.45703125
# numGuesses = 10
# 3.462890625 is close to square root of 12
```
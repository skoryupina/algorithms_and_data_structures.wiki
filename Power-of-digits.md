# Techniques for Adding the Numbers 1 to 100

## Technique 1: Pair Numbers
Pairing numbers is a common approach to this problem. Instead of writing all the numbers in a single column, let’s wrap the numbers around, like this:
1  2 3 4 5
10 9 8 7 6

An interesting pattern emerges: the sum of each column is 11. As the top row increases, the bottom row decreases, so the sum stays the same.

Because 1 is paired with 10 (our n), we can say that each column has (n+1). And how many pairs do we have? Well, we have 2 equal rows, we must have n/2 pairs.

```
Sum(1 to N) = (pairs n/2)*(sum of each pair n-1)
```

## Technique 2: Use Two Rows
1  2 3 4 5 6 7 8 9 10
10 9 8 7 6 5 4 3 2 1

Notice that we have 10 pairs, and each pair adds up to 10+1.

The total of all the numbers above is pairs*sum of each pair = n(n+1).
We have 2 rows, but want only 1 - need division by 2.

```
Sum(1 to N) = (pairs n/2)*(sum of each pair n-1)
```

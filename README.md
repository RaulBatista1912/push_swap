# push_swap

A C program that sorts a list of integers using two stacks and a small set of operations, trying to use as few operations as possible. Individual project made at 42 Lausanne.

## Build and run

Requires `make` and `gcc`.

```bash
git clone https://github.com/RaulBatista1912/push_swap.git
cd push_swap
make
./push_swap 2 5 1 4 3
```

The program prints the list of operations that sorts the numbers, one per line. Numbers can be separate arguments or a single quoted string (`"2 5 1 4 3"`). If the list is already sorted, it prints nothing.

It prints `Error` for invalid characters, duplicates or numbers that are too large.

## Operations used

| Operation | Effect |
| --- | --- |
| `sa`, `sb` | Swap the first two elements of stack a or b |
| `pa`, `pb` | Move the top element to stack a or b |
| `ra`, `rb` | Rotate up: the first element becomes the last |
| `rra` | Rotate stack a down: the last element becomes the first |

## How it works

1. **Parsing:** checks the arguments and fills stack a.
2. **Indexing:** replaces each number by its rank (0 for the smallest), so negative numbers need no special case.
3. **Sorting:**
   - 2 or 3 numbers: a few direct comparisons.
   - 4 or 5 numbers: the two smallest go to stack b, the rest is sorted, then they come back.
   - More than 5: binary radix sort, bit by bit. Numbers are also filtered by their next bit on the way back from stack b, which saves operations.

## Results

| Numbers | Operations | Measured on |
| --- | --- | --- |
| 3 | 2 at most | every possible order |
| 5 | 10 at most | every possible order |
| 100 | about 856 | 100 random lists |
| 500 | about 5,740 | 20 random lists |

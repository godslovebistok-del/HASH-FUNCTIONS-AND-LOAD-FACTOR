NAME: BISHTOK GODLOVE WALSHAK 
MATRIC NUMBER: FUEP/2025/CSE/0185
COURSE: INTRODUCTION TO ADVANCE LEVEL PROGRAMING 

  Hash Functions and Load Factor

1. Properties of an Effective Hash Function

A hash function is a function that converts a key into an index in a hash table. An effective hash function should have the following properties:

- Uniform Distribution: It should distribute keys evenly across the hash table.
- Fast Computation: The hash value should be calculated quickly.
- Deterministic: The same key should always produce the same hash value.
- Minimize Collisions: It should reduce the chances of different keys producing the same index.
- Efficient Table Usage: It should make good use of all available positions in the hash table.
- Simple: It should be easy and efficient to calculate.

Example

For a hash table with 10 slots, a simple hash function can be:

h(k) = k mod 10

For a key of "27":

h(27) = 27 mod 10
     = 7

Therefore, the key "27" will be stored at index "7".

---

2. Load Factor (α)

The load factor measures how full a hash table is.

The formula is:

α = n / m

Where:

- "α" = Load factor
- "n" = Number of elements stored in the hash table
- "m" = Total number of slots in the hash table

Example

If a hash table has 10 slots and contains 6 elements:

α = 6 / 10
α = 0.6

Therefore, the load factor is:

α = 0.6 (60%)

Why is Load Factor Important?

As the load factor increases, the hash table becomes more crowded. This can lead to more collisions and may reduce the efficiency of searching, inserting, and deleting elements.

---

📌 Summary

Concept| Meaning
Hash Function| Converts a key into a table index
Collision| Occurs when two two keys have the same index
Load Factor
Measures how full the hash table is
Formula
α = n / m
Good Hash Function
Fast, deterministic, and distributes keys evenly
Conclusion
An effective hash function distributes keys evenly, is fast to calculate, and minimizes collisions. The load factor shows how full a hash table is and helps us understand its efficiency.

### Bloom Filters

A bloom filter is a space-efficient probabilistic data structure.

The basic bloom filter supports two operations: test and add.

**Test** is used to check whether a given element is in the set or not. If it returns

_false_: then the element is definitely not in the set.
_true_: then the element is probably in the set. The false positive rate is a function of the bloom filter's size and the number and independence of the hash functions used.

**Add** simply adds an element to the set. Removal is impossible without introducing false negatives, but extensions to the bloom filter are possible that allow removal.

### Applications

The classic example is using bloom filters to reduce expansive disk lookups for non-existent keys.

If the element is not in the bloom filter, then we know for sure we don't need to perform the expansive lookup. On the other hand, if it is in the bloom filter, we perform the lookup, and we can expect it to fail some proportion of the time.

example:

![bloom](https://github.com/LLiuJJ/lliujj.github.io/blob/main/photo/bloom1.png)

![bloom](https://github.com/LLiuJJ/lliujj.github.io/blob/main/photo/bloom2.png)



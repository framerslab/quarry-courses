---
id: cdab0a5c-8111-5e1b-bd26-ee4091338be6
slug: hash-tables-collisions-and-load-factor
title: Hash tables, collisions and load factor
version: "1.0.0"
contentType: lesson
publishing:
  license: CC-BY-4.0
quarry:
  id: data-structures-and-algorithms/hashing-and-sorting/hash-tables-collisions-and-load-factor
  credit:
    names:
    - Quarry School
    - Framers Lab, Inc.
    notice: Copyright 2026 Framers Lab, Inc. Licensed under CC BY 4.0.
    url: https://github.com/framerslab/quarry-courses
    licenseUrl: https://creativecommons.org/licenses/by/4.0/
  sources:
  - id: cornell-hashing
    publisher: Cornell University
    title: 'CS 2110 lecture notes: 20. Hashing'
    url: https://www.cs.cornell.edu/courses/cs2110/2026fa/lectures/lec20/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: mit-6006
    publisher: MIT OpenCourseWare
    title: "6.006 Introduction to Algorithms (Spring 2020): Recitation 4 notes"
    url: https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/bd220fb629aefdf30f416b5abf45d38d_MIT6_006S20_r04.pdf
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
    section: Hashing
  - id: sedgewick-algs4
    publisher: Princeton University
    title: 'Algorithms, 4th Edition: 3.4 Hash Tables'
    url: https://algs4.cs.princeton.edu/34hash/
    accessed: "2026-12-24"
    license: All rights reserved
  - id: morin-ods
    publisher: Athabasca University Press
    title: 'Open Data Structures (in pseudocode), 5.1: ChainedHashTable: Hashing with Chaining'
    url: https://opendatastructures.org/ods-python.pdf#page=114
    accessed: "2026-12-24"
    license: CC BY 2.5 CA
  - id: berkeley-hash-tables
    publisher: University of California, Berkeley
    title: 'CS 61B lecture notes: Lecture 21, Dictionaries'
    url: https://people.eecs.berkeley.edu/~jrs/61b/lec/21
    accessed: "2026-12-24"
    license: All rights reserved
    section: Hash Tables
  - id: erickson-hashing
    publisher: University of Illinois Urbana-Champaign
    title: 'Algorithms, Lecture 5: Hash Tables'
    url: https://jeffe.cs.illinois.edu/teaching/algorithms/notes/05-hashing.pdf
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
  - id: psf-timecomplexity
    publisher: Python Software Foundation
    title: 'Python built-ins reference: Time complexity of operations on built-in types'
    url: https://docs.python.org/3/builtins/time-complexity.html
    accessed: "2026-12-24"
    license: Python Software Foundation License Version 2
  - id: cpython-dictobject
    publisher: Python Software Foundation
    title: 'CPython 3.13 source: Objects/dictobject.c, the notes on how a dictionary is laid out'
    url: https://raw.githubusercontent.com/python/cpython/3.13/Objects/dictobject.c
    accessed: "2026-12-24"
    license: Python Software Foundation License Version 2
  - id: cpython-setobject
    publisher: Python Software Foundation
    title: 'CPython 3.13 source: Objects/setobject.c, the notes on how a set is searched'
    url: https://raw.githubusercontent.com/python/cpython/3.13/Objects/setobject.c
    accessed: "2026-12-24"
    license: Python Software Foundation License Version 2
  - id: mit-problem-session-3
    publisher: MIT OpenCourseWare
    title: "6.006 Introduction to Algorithms (Spring 2020): Problem Session 3 solutions"
    url: https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/f8b8fef7a3838b471c82c5bdcb6570f9_MIT6_006s20_prob3sol.pdf#page=4
    accessed: "2026-12-24"
    license: CC BY-NC-SA 4.0
    section: Problem 3-4 (a) and Problem 3-5 (b)
  - id: cmu-dictionaries-and-sets
    publisher: Carnegie Mellon University
    title: "15-112 (Fall 2025) lecture slides, week 8: Efficiency, Dictionaries & Sets"
    url: https://www.cs.cmu.edu/~15112q-f25/slides/week8.pdf
    accessed: "2026-12-24"
    license: All rights reserved
  - id: williams-dictionaries
    publisher: Williams College
    title: 'CS 135: Diving into the Deluge of Data (lecture notes): Lecture 19'
    url: https://www.cs.williams.edu/~cs135/f16/lectures/lecture.19.pdf
    accessed: "2026-12-24"
    license: All rights reserved
    section: Dictionaries
  - id: psf-datastructures
    publisher: Python Software Foundation
    title: 'Python 3.13 Tutorial: Dictionaries'
    url: https://docs.python.org/3.13/tutorial/datastructures.html
    accessed: "2026-12-09"
    license: Python Software Foundation License Version 2
---

# Hash tables, collisions and load factor

## In plain words

A hash table maps each key through a hash function into an integer bucket index in an array, giving O(1) expected time for lookup and delete and O(1) expected amortized time for insert under uniform hashing with a bounded load factor. These costs count hashing a key and comparing two keys as one step each, which holds for short keys. When two distinct keys map to the same slot, a collision occurs and must be resolved by separate chaining or open addressing while keeping the load factor low through resizing. [src:cornell-hashing] [src:mit-6006]

Python's `dict` and `set` rely on open-addressed hash tables under the hood, so a membership test takes O(1) time on average instead of a linear scan. [src:cpython-dictobject] [src:cpython-setobject] [src:psf-timecomplexity]

## Picture

```quarry-visual
caption: Keys 12 and 27 collide at bucket 2 under h(k) = k mod 5 and share a chain
alt: Left-to-right hash table diagram showing two colliding keys mapping to the same bucket chain and a third key mapping to a separate bucket.
text: Under h(k) = k mod 5, Key 12 and Key 27 both hash to Bucket 2 and share the chain 12 -> 27, while Key 14 hashes to Bucket 4 and stores 14.
drawing:
  kind: mermaid
  params:
    title: 'Separate chaining: h(k) = k mod 5'
    source: |-
      flowchart LR
        K1[Key 12] -->|mod 5| B2[Bucket 2]
        K2[Key 27] -->|mod 5| B2
        B2 --> C1[12 -> 27]
        K3[Key 14] -->|mod 5| B4[Bucket 4]
        B4 --> C2[14]
  alt: Left-to-right hash table diagram showing two colliding keys mapping to the same bucket chain and a third key mapping to a separate bucket.
```

![Left-to-right hash table diagram showing two colliding keys mapping to the same bucket chain and a third key mapping to a separate bucket.](./assets/diagrams/hash-tables-collisions-and-load-factor-picture-1.svg)

## Why it works

Because the space of possible keys (such as strings or arbitrary integers) is vastly larger than the number of array slots m, the pigeonhole principle says that some keys must share a slot. [src:mit-6006] Separate chaining stores a small list per bucket, so under uniform or universal hashing expected lookup time is O(1 + alpha) where load factor alpha = n / m; open addressing stores entries directly in the table and probes alternate slots (for example, linear probing) until it finds the key or an empty slot. [src:erickson-hashing] [src:sedgewick-algs4]

When alpha crosses a threshold (commonly 0.75 for chaining), growing the table by a constant factor (here, doubling m) and rehashing every entry restores short chains in O(1) expected amortized time per insert, while an individual resizing insert takes Theta(n) time. [src:cornell-hashing] A Python `dict` keeps room for entries in about two-thirds of its slots, and rebuilds the table once that room is used up; a deleted key's entry takes room until then. [src:cpython-dictobject] With a good hash function, frequency counting, deduplication, and Two Sum drop from O(n^2) to O(n) expected time. [src:mit-6006] [src:williams-dictionaries] [src:mit-problem-session-3]

## The rule

Under uniform hashing, double the table and rehash whenever the load factor n / m passes a fixed threshold: lookup, delete, and insert then take O(1) expected time, amortized for insert. [src:cornell-hashing] [src:erickson-hashing] In open addressing, keep that threshold below 1 and count tombstones in the load factor too. [src:cornell-hashing] With chaining, if all n keys land in one bucket, a lookup can take O(n) time. [src:erickson-hashing]

## How to do it

1. In production, choose a hash function that mixes all bits of the key uniformly before compressing it to `[0, m - 1]`; small teaching examples (including the worked table below) often simplify this to `key % m` so bucket indices can be checked by hand. [src:cornell-hashing] [src:mit-6006]
2. In separate chaining, scan the target bucket's chain to update an existing key or append a new `(key, value)` pair. [src:berkeley-hash-tables] [src:morin-ods]
3. In open addressing, mark deleted slots with a tombstone sentinel rather than clearing them to empty so later probes do not stop early, and leave the tombstones out when you rehash. [src:cornell-hashing]
4. Use a Python `dict` or `set` to replace inner search loops with O(1) expected complement or membership lookups. [src:cmu-dictionaries-and-sets]

## Worked example

```quarry-example
- id: data-structures-and-algorithms/hashing-and-sorting/hash-tables-collisions-and-load-factor/chained-hash-table-and-two-sum
  title: Resolve collisions by chaining and solve Two Sum with a hash table
  code: |
    class HashTable:
        def __init__(self, buckets=5):
            self.buckets = [[] for _ in range(buckets)]
            self.size = 0

        def _rehash(self):
            old_buckets = self.buckets
            new_len = len(old_buckets) * 2
            self.buckets = [[] for _ in range(new_len)]
            for chain in old_buckets:
                for k, v in chain:
                    self.buckets[k % new_len].append((k, v))

        def put(self, key, value):
            chain = self.buckets[key % len(self.buckets)]
            for i, (k, _) in enumerate(chain):
                if k == key:
                    chain[i] = (key, value)
                    return
            chain.append((key, value))
            self.size += 1
            if self.size * 4 > len(self.buckets) * 3:
                self._rehash()

        def get(self, key):
            for k, v in self.buckets[key % len(self.buckets)]:
                if k == key:
                    return v
            return None

    def two_sum(nums, target):
        seen = {}
        for i, x in enumerate(nums):
            need = target - x
            if need in seen:
                return (seen[need], i)
            seen[x] = i
        return None

    ht = HashTable(5)
    for k, v in ((12, "oak"), (27, "pine"), (14, "elm")):
        ht.put(k, v)
    print(ht.buckets[2])
    print(ht.get(27), ht.get(99))
    print(two_sum([2, 7, 11, 15], 9))
  stdin: ""
  output: |
    [(12, 'oak'), (27, 'pine')]
    pine None
    (0, 1)
  text: This small table takes integer keys only. Keys 12 and 27 both go to bucket 2 and share its chain, while the missing key 99 returns None. Once the load factor exceeds 0.75, `_rehash` doubles the bucket array and moves every entry in linear time, so the average chain stays short, although one chain can still hold all n entries if every key collides. `two_sum` looks up each complement `target - x` in `seen` in O(1) expected time, finishing in one O(n) pass.
```

## Trace

```quarry-trace
caption: Inserting (12, oak), (27, pine), and (14, elm) into a 5-bucket table
columns:
- Operation
- key % 5
- Bucket state
- Load alpha
rows:
- cells:
  - put(12, oak)
  - "2"
  - b[2] = [(12, oak)]
  - "1 / 5"
  text: Bucket 2 is empty, so (12, oak) starts its chain.
- cells:
  - put(27, pine)
  - "2"
  - b[2] = [(12, oak), (27, pine)]
  - "2 / 5"
  text: 'Collision at bucket 2: key 27 does not equal 12, so it appends to the chain.'
- cells:
  - put(14, elm)
  - "4"
  - b[4] = [(14, elm)]
  - "3 / 5"
  text: Bucket 4 takes (14, elm); load factor reaches 3/5 = 0.6.
- cells:
  - get(27)
  - "2"
  - scans 12 then 27
  - "3 / 5"
  text: Checks bucket 2, skips key 12, matches key 27, and returns pine.
```

## The trap

Do not use an object whose hash or equality can change as a dictionary key. Python rejects a `list` key with a `TypeError`. [src:psf-datastructures] An object of your own class whose hash is computed from fields that change is accepted, and after such a change a lookup can check the wrong bucket. [src:cornell-hashing] In open addressing, forgetting tombstones on delete breaks probe chains for keys stored further along the cluster. [src:cornell-hashing]

## Quick checks

```quarry-quick
- id: data-structures-and-algorithms/hashing-and-sorting/hash-tables-collisions-and-load-factor/load-factor-math
  q: A separate-chaining hash table holds 45 keys across 15 buckets. What is its load factor alpha, and what is the average chain length?
  a: Load factor alpha = 3, so the average chain length is 3 entries per bucket.
  why: By definition alpha = n / m = 45 / 15 = 3, which equals the mean number of entries per bucket.
  cite: cornell-hashing
- id: data-structures-and-algorithms/hashing-and-sorting/hash-tables-collisions-and-load-factor/worst-case-hash-lookup
  q: Why can a lookup in a separate-chaining hash table take O(n) time in the worst case even though its expected time is O(1)?
  a: If all n keys hash to the same bucket, a lookup stops early on a match but can scan up to all n entries in the worst case (such as an absent key or the last entry in the chain).
  why: Expected O(1) relies on keys spreading roughly evenly across buckets; total collision collapses the table into a linear list where searching for an absent or last-placed key checks all n entries.
  cite: mit-6006
```

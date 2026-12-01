# Capacity plan: GitGuru

Full corpus target: All reference pages, the full Pro Git book and release notes from 2.30 onwards (2,000+ pages)

<!-- generated:start -->

| Measure | Current corpus | Full corpus estimate |
|---|---:|---:|
| Pages | 966 | 2,000 |
| Tokens | 899,970 | 1,863,292 |
| Tokens per page | 932 | 932 |
| Chunks (500 tokens) | 1,800 | 3,727 |
| Embedding cost | — | Rs 35.40 |
| Vector storage | — | 14.56 MB |
| Text storage | 6.64 MB | 13.75 MB |

<!-- generated:end -->

## What I conclude

1. Embedding cost is estimated at Rs 35.40 for 1,863,292 tokens; this is a one-time estimate.
2. Compare the estimated text and vector storage above with the storage limit shown on your database dashboard.
3. The least certain number is tokens per page; measure it again after collecting a larger and more varied sample.
4. At 10 times the corpus size, tokens, chunks, embedding cost and storage will be approximately 10 times larger. Recheck database capacity and embedding budget before expanding.

## Vectors (Day 12)

<!-- vectors:start -->
Measured today: 4,871 chunks from 2,615 pages = 1.9 chunks per page, 1,442,610 tokens.

| | Today | Full target (2,000 pages) |
|---|---|---|
| Chunks | 4,871 | 3,725 |
| Vectors at 768 numbers | 15.0 MB | 11.4 MB |
| The same at 3072 numbers | 59.9 MB | 45.8 MB |
| The same at 256 numbers | 5.0 MB | 3.8 MB |
| Embedding everything once, list price | Rs 20.56 | Rs 15.72 |

Rule: memory = chunks x numbers per vector x 4 bytes. Allow the same again for the index.
For 1,000,000 chunks at 768 numbers: 3.1 GB of vectors.
<!-- vectors:end -->

# Advanced IR with PyLucene (Lectures 27–34)

This folder provides runnable demos for:
- Relevance feedback: Rocchio and pseudo relevance feedback (query expansion in VSM)
- Relevance-based language models: RM3-style feedback
- Web search: preprocessing (parsing, segmentation, deduplication via shingling/MinHash), simple crawling, link analysis (PageRank, HITS)

All examples use Docker with `coady/pylucene` and require an index with term vectors enabled (done by the advanced indexer here).

---

## Overview

- **Lectures 27–29 (Feedback & Expansion):**
  - Rocchio relevance feedback and pseudo relevance feedback
  - Query expansion in the vector space model (VSM / ClassicSimilarity)
- **Lectures 30–32 (Relevance Models):**
  - Relevance-based language model (RM3-style): build feedback model from top docs and interpolate with original query
- **Lectures 33–34 (Web Search):**
  - Preprocessing: parsing, tokenization, shingling, MinHash LSH near-duplicate detection
  - Crawling (demo)
  - Link analysis: PageRank and HITS

All demos are designed to be minimal, reproducible, and runnable with a few commands.

---

## Quick Start

> Each script prints a short context block when it finishes. Copy or screenshot that block so you always know which query/parameters produced the run you are inspecting.

### 1) Build and shell in
```bash
cd "/Users/pray/Documents/Information-Retrieval/4. Advanced IR with PyLucene"
docker-compose build
```

### 2) Index sample docs (uses term vectors)
```bash
docker-compose run --rm app \
  python3 indexer_advanced.py \
  --source "/app/../3. PyLucene/sample_docs" \
  --index /app/index_tv
```

### 3) Rocchio relevance feedback (pseudo RF)
```bash
docker-compose run --rm app \
  python3 relevance_feedback.py \
  --index /app/index_tv \
  --query "vector space model" \
  --method rocchio \
  --topk 10 \
  --prf-k 5 \
  --expand-terms 10 \
  --alpha 1.0 --beta 0.75 --gamma 0.0
```
After the run you will see `Original query`, `Expanded query`, and the reranked list with file paths. That console block is the context for this query—save it if you need to compare against other runs.

### 4) Relevance Model (RM3) feedback
```bash
docker-compose run --rm app \
  python3 relevance_model_lm.py \
  --index /app/index_tv \
  --query "language model" \
  --topk 10 \
  --fb-docs 5 \
  --fb-terms 10 \
  --mu 2000 \
  --lambda 0.6
```
The RM3 script prints `Original query`, `Expanded (RM3) query`, and the final ranked list. Use that output as the per-run context when you report or debug a query.

### 5) Web preprocessing: shingling + MinHash dedup
```bash
docker-compose run --rm app \
  python3 web_preprocess.py \
  --source "/app/../3. PyLucene/sample_docs" \
  --shingle-size 5 \
  --minhash-bands 20 \
  --minhash-rows 5 \
  --jaccard-threshold 0.8
```
It reports how many documents were read, how many LSH candidate pairs were generated, and any near-duplicate pairs with their Jaccard score—capture that summary so you remember which corpus/configuration produced the dedup results.

### 6) Link analysis (PageRank and HITS) on a toy graph
```bash
docker-compose run --rm app \
  python3 link_analysis.py --toy
```
The script prints the PageRank vector followed by HITS authority/hub scores, giving you immediate context for the graph you analyzed.

---

## Scripts
- `indexer_advanced.py`: Indexer that stores term vectors on `contents` to enable feedback and expansion.
- `relevance_feedback.py`: Rocchio method and pseudo-relevance feedback with query expansion in VSM.
- `relevance_model_lm.py`: RM3-style relevance model feedback using Dirichlet smoothing and interpolation.
- `web_preprocess.py`: HTML/text parsing, tokenization, shingling, MinHash LSH for near-duplicate detection.
- `crawler.py`: Simple breadth-first crawler (demo; network access may be restricted in some environments).
- `link_analysis.py`: PageRank and HITS on a provided or toy link graph.

---

## Indexing Details (Term Vectors)

- Feedback and expansion rely on access to document-level term statistics.
- `indexer_advanced.py` configures a `FieldType` for `contents` with:
  - `IndexOptions.DOCS_AND_FREQS_AND_POSITIONS`
  - `setStoreTermVectors(True)` and `setStoreTermVectorPositions(True)`
- Re-index your corpus with this indexer to enable all demos.
- Example to index a custom folder:
  ```bash
  docker-compose run --rm app \
    python3 indexer_advanced.py \
    --source "/app/data/my_corpus" \
    --index /app/index_tv
  ```

---

## Relevance Feedback (Rocchio) and Query Expansion

- Command (pseudo RF shown above): selects top-K results as “relevant” automatically.
- Key parameters:
  - `--topk`: number of results to retrieve (and to form non-relevant set)
  - `--prf-k`: number of top docs assumed relevant for feedback
  - `--expand-terms`: number of expansion terms to add
  - `--alpha, --beta, --gamma`: Rocchio weights for original query, relevant centroid, non-relevant centroid
- Notes:
  - Uses VSM with `ClassicSimilarity` for ranking and vector math.
  - Expansion query is built by combining original terms with high-weight feedback terms.
  - To simulate true relevance feedback, you could manually provide doc IDs to treat as relevant/non-relevant (left as an extension).

Theory recap: Rocchio comes from minimizing classification error for two Gaussian clusters in the vector space model. The update `q' = αq + β * (1/|R|) Σ_{d∈R} d - γ * (1/|N|) Σ_{d∈N} d` moves the query vector toward the relevant centroid R and away from non-relevant centroid N. Because cosine similarity depends only on direction, the highest-weighted terms are those that best align the new query with the relevant cluster. Pseudo feedback simply treats the highest-ranked documents as R, which boosts recall when the initial ranking is reasonably precise but can cause query drift if the first pass is noisy.

Example variations:
```bash
# Stronger reliance on feedback
docker-compose run --rm app python3 relevance_feedback.py \
  --index /app/index_tv --query "index compression" --method rocchio \
  --topk 20 --prf-k 8 --expand-terms 15 --alpha 0.8 --beta 1.0 --gamma 0.1
```

---

## Relevance Model (RM3)

- Builds RM1 distribution P(w|R) from top feedback docs using Dirichlet-smoothed P(w|d) and doc weights from base search.
- Interpolates with original query model:
  - `--lambda` is the weight on the original query (typical values 0.5–0.7).
- Key parameters:
  - `--fb-docs`: number of feedback docs
  - `--fb-terms`: number of feedback terms to include
  - `--mu`: Dirichlet smoothing parameter for LM
  - `--lambda`: interpolation weight on original query (RM3)

Theory recap: Relevance models treat the query tokens as samples from an unknown relevance distribution P(w|R). RM1 estimates this by `P(w|R) = Σ_d P(w|d) P(d|q)` where P(d|q) is proportional to the base retrieval score and P(w|d) is a Dirichlet-smoothed document language model `(tf(w,d) + μ P(w|C)) / (|d| + μ)`. RM3 then interpolates P(w|R) with the original unigram query model so expansion terms reinforce, rather than overwrite, the user intent. Compared to Rocchio, RM3 stays entirely in the probabilistic LM framework and tends to produce smoother, probability-ranked term lists.

Example variations:
```bash
docker-compose run --rm app python3 relevance_model_lm.py \
  --index /app/index_tv --query "neural ranking" \
  --fb-docs 10 --fb-terms 20 --mu 1500 --lambda 0.6 --topk 20
```

---

## Web Preprocessing, Shingling, and MinHash LSH

- Pipeline:
  1) Lightweight HTML stripping
  2) Lowercasing, alphanumeric tokenization
  3) k-shingles over tokens
  4) MinHash signatures with banding to generate candidate near-duplicates
  5) Exact Jaccard check to filter candidates above threshold
- Key parameters:
  - `--shingle-size`: k in k-shingles
  - `--minhash-bands`, `--minhash-rows`: LSH banding configuration (num_hashes = bands × rows)
  - `--jaccard-threshold`: final near-duplicate decision threshold

Tips:
- Larger `--shingle-size` reduces false positives but may miss short near-duplicates.
- Adjust `bands` and `rows` to trade off candidate recall vs precision.

Theory recap: Converting text to k-shingles yields a set representation whose Jaccard similarity captures structural overlap. MinHash provides an unbiased estimator of Jaccard: the probability two sets share the same minimum under a random permutation equals their Jaccard score. Locality-Sensitive Hashing groups consecutive MinHash values into bands so that documents with similarity above the target threshold collide with high probability, giving near-duplicate detection in sublinear time.

---

## Crawling (Demo)

- Minimal BFS crawler to demonstrate focused crawling constraints and link graph construction.
- Network may be restricted; in that case, test against a local HTTP server or skip crawling.
- Usage:
  ```bash
  docker-compose run --rm app \
    python3 crawler.py --seeds https://example.com --max-pages 50 --delay 0.2
  ```
- Options:
  - `--allow-offsite`: allow leaving seed host(s)
  - `--max-pages`: cap number of fetched pages
  - `--delay`: politeness delay between requests

Theory recap: Focused crawling can be viewed as a graph search over the web where nodes are URLs and edges are hyperlinks. A BFS frontier preserves layer order and, combined with host-based delay, approximates the “polite crawler” model discussed in IR courses. Although this demo omits scoring and classifiers, it highlights how even a simple traversal can produce a link graph for downstream PageRank/HITS experiments.

---

## Link Analysis: PageRank and HITS

- `link_analysis.py` runs PageRank and HITS over a small in-memory graph.
- Replace `toy_graph()` with logic to parse edges from a file if desired.
  ```bash
  docker-compose run --rm app python3 link_analysis.py --toy
  ```
- Outputs:
  - PageRank scores per node
  - HITS authority and hub scores per node

Theory recap: PageRank computes the stationary distribution of a random surfer who follows outgoing links with probability `d` and teleports uniformly otherwise; the resulting eigenvector of the stochastic matrix quantifies global importance. HITS instead factorizes authority and hub roles via iterative updates: authorities are pointed to by strong hubs and hubs point to strong authorities, effectively finding the principal eigenvectors of `AᵀA` and `AAᵀ`. Comparing both illuminates the difference between global popularity (PageRank) and mutually reinforcing endorsement structures (HITS).

---

## Troubleshooting

- Ensure the index was built with term vectors (`indexer_advanced.py`). Without term vectors, feedback scripts will not work.
- PyLucene API differences across versions:
  - Term vectors are accessed via leaf readers. This repo uses `reader.leaves()` and `leaf.reader().getTermVector(localDocId, field)` with a safe fallback.
  - Analyzer token streams must respect the TokenStream contract:
    - Always `reset()`, iterate, `end()`, and `close()` in a `finally` block.
    - `addAttribute` requires `.class_` for PyLucene bindings (e.g., `CharTermAttribute.class_`).
- If crawling fails due to no network, use local/contained HTML files and run `web_preprocess.py` instead.

---

## Notes
- These demos assume English text and use Lucene `StandardAnalyzer`.
- Term vectors are required; always index with `indexer_advanced.py`.
- Crawling may be disabled in restricted environments; use `--seed-file` for offline demos.



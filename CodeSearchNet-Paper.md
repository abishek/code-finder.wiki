CodeSearchNet is a more recent, peer-reviewed version of [[How To Create A Natural Language Semantic Search For Arbitrary Objects With Deep Learning]]. The paper is available here: [https://arxiv.org/abs/1909.09436](https://arxiv.org/abs/1909.09436). Repo is [https://github.com/github/CodeSearchNet](here).

## CodeSearchNet Corpus

* Programmatically created by scraping GitHub Repos.
* Has 2 million data points.
* The idea to pair code with docstring is often found in the literature.
* Use [libraries.io](https://libraries.io) to find all projects that are used by at least one other project and sort by popularity - stars and forks
  * Tokenise using Github's tree-sitter library.
  * Filter the data
    * Only consider corpus that has docstrings attached to it.
    * Preprocess the corpus data
    * Truncate docstring to one paragraph to make it comparable to query string
      * short docstrings, less than 3 words, are removed.
      * Short functions are removed. Typically, short functions would be getter/setters or unimplemented members
      * Functions with “test” in their name are removed.
      * Remove duplicates of a function.
    * Corpus and data extraction code are present in the repo.
    * The dataset contains about 2 million functions with docstrings and another 4 million without.
      * 80/10/10 split for train/validation/test
	
## CodeSearchNetChallenge

* Provides queries and expert annotations for likely results
* The search is limited to returning full functions as opposed to arbitrary chunks of code.
* Queries were collected from bing search engine data for high-frequency queries.
  * Manually filter for queries with clear technical terms
  * Total 99 natural language queries
  * Most result queries are generic, some are language-specific.
  * Not possible to expert annotate all collected queries.
    * Use a baseline implementation to collect 10 results per query for annotation.
    * 4026 annotations across 6 programming languages.
    * 891 query pairs had more than one annotation
    * Use Cohen’s Kappa inter-annotator agreement to estimate quality. Moderate with 0.47 as the threshold.

## Evaluation

* [https://app.wandb.ai/github/codesearchnet/benchmark](Weights & Biases leaderboard)
* Used normalised discounted cumulative gain (NDCG) as the metric
  * Two variants of NDCG
    * NDCG over subset with expert annotations
    * NDCG over the full corpus

## Joint Vector Representation

* One encoder per input - code or docstring text. map into common neural vector space
* Pre-process inputs by their semantic identifiers
  * code tokens are split into sub tokens
    * Why? apparently `isValid` is two tokens: `is` and ‘Valid`.
  * natural language tokens used byte-pair encoding (BPE)		
* Train by maximizing the inner product of code and query encodings of a pair, minimizing inner product between code and distractor snippets
  * Experimented with others like cosine similarity and max-margin approaches. Results are similar

* Four architectures
  * Neural bag of words (NBoW)
  * Bidirectional RNN models
  * 1D Convolutional neural network
  * Self-attention
* Dimensionality of embedding space is 128
* At test time, index all functions using [https://github.com/spotify/annoy](annoy) tool. It offers the fastest nearest neighbor indexing and search.
* Baseline against elastic search tool configured with defaults
* All models achieve relatively good performance with the self-attention model performing best
  * For baselines, NBoW performs best.
		
> Training data constructed from code documentation is not a good match for code search tasks!

## Open Challenges

* Can pre-training methods like BERT work better?
* Code Semantics are not used here. How can they be leveraged?
* Restricting queries to within projects may yield better results
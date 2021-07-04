The original article is here: https://towardsdatascience.com/semantic-code-search-3cd6d244a39c

## Basic Idea

Construct a Shared Vector Space for this search:
1. One for code
2. One for text
3. The shared vector space is the NLP vector space.
4. Once they are all in the same vector space, we can use cosine similarity (or other such) measurements.

## Implementation

There are 5 main steps to building this:

1) prepare the data
2) Build a model to predict doc-string from code samples
3) Build a model to understand and interpret doc strings
4) Fine tune code model to map to shared NLP vector space
5) Create a simple search

### Prepare The Data

The authors use BigQuery from Google. I am not familiar, but it seems like a way to construct SQL type queryable interface from disparate data sources. First step is to collect all data into BigQuery. There is a lot of previous work in this space. Once collected, we need to convert the data into `(code, docstring)` pairs.
			
Here, a unit of code is a top level function or method. We need to strip the code of all comments as well. I think this is to ensure the comment text will not influence the vector measurements in the NLP space (for code). Python AST module and `astor` package make this simpler. Once we have the pairs, we split them into train, validation, and test data sets. Lastly, they also collect code that doesn’t have docstrings and stored separately to be able to search these as well, later.

### Build a Seq2Seq Model to predict docstring from code samples

The concept is similar to a [Github Issue Summarizer](https://towardsdatascience.com/how-to-create-data-products-that-are-magical-using-sequence-to-sequence-models-703f86a231f8) project/article. For simplicity, here the authors treat code like natural language.

It is better to use domain specific tools like tree LSTMs for code. For architecture or pre-processing steps, refer to the Github Issue Summarizer project. I’ll be adding my notes on this project shortly.
			
We can evaluate the models using a BLEU metric. I need to understand the metrics as well. Right now I just assume that’s something we can do.

Sequence-to-Sequence models may not be only approach. Could train a GAN and use the discriminator as a feature extractor. Again, I don’t fully understand GAN or the discriminator. I’ll eventually learn what these are.
		
### Build a language model. Used as a general purpose Sentence Encoder

There are many pre-trained models for this purpose. Look for sentence embeddings. More models for this purpose are discussed in https://medium.com/huggingface/universal-word-sentence-embeddings-ce48ddc8fc3a. It is sometimes beneficial to train a model from scratch with domain specific `content, docstrings` in this case. Author uses a Neural Language Model using an AWD LSTM to generate embeddings for sentences in docstrings. `fastai` provides simple abstractions to do this.

It is important to choose a good corpus. Stackoverflow data may be a very good choice. But for simplicity, authors restrict this to docstrings alone.
			
After training the language model, we need to generate embeddings for each sentence. A common approach is concat pooling. The authors use a simpler “average” across all hidden states. This is another sentence I have just rehashed from the article. While I think I understand this, I do not know enough to explain what is happening here. I am learning some of these things on the side and will fill the gaps in the future.

### Fine tune code-encoder to map to shared NLP vector space.

After training a frozen model, we unfreeze all layers and train the model for several epochs. Then vectorize the code to build a search index. Also vectorise code that does not have docstrings. I think this is a transfer learning technique. I have basic understand on what this means, but I don’t really know, yet, if I have understood it right at the moment.

`ktext` library is used by the authors for some preprocessing steps.

### Create a simple search

A good library for nearest neighbour lookup is `nmslib`. It uses a search index. So first step is to place all the code vectors in the search index. To turn the query search string into a vector, we use the same language model as the docstring. Once we have query vector, we can search the nearest neighbours. The search index returns a list of indices of the nearest neighbours and their distances from the search vector.
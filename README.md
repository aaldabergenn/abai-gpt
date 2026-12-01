# Abai-GPT

A course project on Kazakh poetry by Bakhtiyar Abussagitov and Assel Aldabergen. We built a character-level GPT in PyTorch and trained it on poems by Abai Qunanbaiuly.

The notebook compares the transformer with a bigram baseline and tests what happens when positional embeddings or causal masking are removed. In Track B, a separate transformer discriminator learns to distinguish corpus stanzas from generated ones and reranks candidate stanzas. Its score measures how the discriminator rates a sample.

## Files

- [Abai_GPT_TrackB.ipynb](Abai_GPT_TrackB.ipynb) contains the implementation, experiments, and saved outputs.
- [samples.txt](samples.txt) contains ten model-generated stanzas selected by the discriminator. These are synthetic examples.

## Run the notebook

Open the notebook in Google Colab and select a GPU runtime, or use Jupyter with Python 3, PyTorch, NumPy, and Matplotlib. Running the full notebook requires the original UTF-8 training corpus, `abai.txt`, which is absent from this repository. Place it next to the notebook locally or upload it when prompted in Colab. You can read the saved outputs and samples without the corpus.

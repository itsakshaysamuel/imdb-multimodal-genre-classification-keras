# IMDB Film Genre Classification with Keras

Classifying film genres from posters with a CNN and from overviews with an LSTM.

## What it covers

- Poster image processing with tf.data
- Text vectorisation of film overviews
- CNN for posters
- LSTM for overviews

## Files

- `imdb_multimodal_genre_classification_keras.ipynb`: the notebook, with its saved outputs
- `requirements.txt`: Python packages it uses

## Data

Multimodal IMDB dataset, read from Google Drive.

No dataset files are included in this repository.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook imdb_multimodal_genre_classification_keras.ipynb
```

This notebook was written for Google Colab. To run it elsewhere, replace the Google Drive or upload cells and update the file paths.

The saved notebook contains error output in some cells, so run the setup cells in order before training.

## License

Released under the [Apache License 2.0](LICENSE). Datasets and other third-party material keep their own licenses.

This was a university exercise. The exercise text and any supplied starter code belong to their original authors.

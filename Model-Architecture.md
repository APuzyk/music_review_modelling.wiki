The "Wide CNN" has two components

#### CNN
The CNN is based on [Yoon Kim's Convolutional Neural Networks for Sentence Classification (2014)](https://arxiv.org/abs/1408.5882)

#### Wide
The wide part of the model is the meta data associated with the reviews including publication date information, author information, genre, etc.

#### Combining the outputs
The outputs are concatenated before being fed through a final dense layer before going through a softmax layer.  The goal is to incorporate both the text as well as the metadata about the review for predictions.
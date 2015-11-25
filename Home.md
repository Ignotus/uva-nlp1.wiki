### Data (~1 billion words, preprocessed)
http://www.statmt.org/lm-benchmark/1-billion-word-language-modeling-benchmark-r13output.tar.gz

Note: we will use subsets of this dataset for our project, as the full 1B words will be too much for us to handle.
My proposal: 
* small(1M, i.e. 0.1% of the dataset)
* medium(10M, i.e. 1.0% of the dataset) 
* large(100M), i.e., 10% of the dataset)

# References
## RNN
### Papers
* [R. Pascanu et al. (2013), On the difficulty of training recurrent neural networks](http://arxiv.org/pdf/1211.5063)
* [R. Pascanu et al. (2013), How to construct Deep Recurrent Neural Network](http://arxiv.org/abs/1312.6026)
* [T. Mikolov et al. (2010), Recurrent neural network based language model](http://www.fit.vutbr.cz/research/groups/speech/publi/2010/mikolov_interspeech2010_IS100722.pdf)
* [T. Mikolov et al. (2013), Linguistic Regularities in Continuous Space Word Representations](http://msr-waypoint.com/en-us/um/people/gzweig/Pubs/NAACL2013Regularities.pdf)
* [S. Hochreiter et al. (1997), Long Short-Term Memory](http://deeplearning.cs.cmu.edu/pdfs/Hochreiter97_lstm.pdf)

### Articles

* [A. Karpathy (2015), The Unreasonable Effectiveness of Recurrent Neural Networks](https://karpathy.github.io/2015/05/21/rnn-effectiveness/)
* [Andrew Trask (2015), Anyone can learn to code an LSTM-RNN in Python](https://iamtrask.github.io/2015/11/15/anyone-can-code-lstm/)
* [Christopher Olah (2015), Understanding LSTM Networks](https://colah.github.io/posts/2015-08-Understanding-LSTMs/)
* [Denny Britz (2015), Recurrent Neural Network Tutorial, Part 4 – Implementing a GRU/LSTM RNN with Python and Theano](http://www.wildml.com/2015/10/recurrent-neural-network-tutorial-part-4-implementing-a-grulstm-rnn-with-python-and-theano/)

* [ReLU](https://www.quora.com/What-is-special-about-rectifier-neural-units-used-in-NN-learning)

### Slides
* [R. Socher, CS224d/Deep NLP - Recurrent Neural Network](https://cs224d.stanford.edu/lectures/CS224d-Lecture7.pdf)
* [T. Mikolov (2012), Statistical Language Models Based on Neural Networks](http://www.fit.vutbr.cz/~imikolov/rnnlm/google.pdf)

### Videos
* [Nando de Freitas (2015), Deep Learning Lecture 12: Recurrent Neural Nets and LSTMs](https://www.youtube.com/watch?v=56TYLaQN4N8)
* [R. Pascanu (2013), On the difficulty of training recurrent and deep neural networks](http://research.microsoft.com/apps/video/dl.aspx?id=193913)
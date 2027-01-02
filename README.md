# See the Network

Programs from the **See the Network** videos, ready to run in your browser.
Each video works the math of a neural network by hand, shows it as matrices, and runs it in PyTorch.

## One full iteration

Watch the video: [Backpropagation by hand](https://youtu.be/3nVQwJy40I8)

A small network with 3 inputs, 3 middle nodes and 2 outputs goes through one whole round of training: forward, loss, backward, update.
The losses are 0.648, 0.559 and 0.482, the same numbers as in the video.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kittohq/see-the-network/blob/main/one_full_iteration.ipynb)

Notebook: [one_full_iteration.ipynb](one_full_iteration.ipynb)

Colab is free and needs a Google account. To run it on your own computer, install PyTorch and open the notebook in Jupyter.

**Your turn:** change the learning rate from 0.5 to 5. Write down your guess for the second loss before you run it. The answer is at the end of the notebook.

## When should you stop training?

The video is coming soon.

Two copies of one small network both name about 85% of new clothing pictures correctly, but one makes more than three times as many confident mistakes.
The notebook trains both, and writes out early stopping in a few lines of Python. The confident mistakes are 118 and 387, the same numbers as in the video.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kittohq/see-the-network/blob/main/when_to_stop.ipynb)

Notebook: [when_to_stop.ipynb](when_to_stop.ipynb)

**Your turn:** change the patience from 12 checks to 4. Write down your guess before you run it: will training still reach its lowest point? The answer is in the notebook.

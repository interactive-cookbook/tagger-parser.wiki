## Welcome to the tagger-parser wiki!

Here you can find information about how to navigate our tagger-parser repository and reproduce our analysis.

The first section of this Wiki is dedicated to our [tagger models](https://github.com/interactive-cookbook/tagger-parser/wiki/Tagger(s)), the second page to our [parser model](https://github.com/interactive-cookbook/tagger-parser/wiki/Parser).

To run our tagger and parser you need to **first** setup this environment:

1. Create a conda environment with Python 3.7
```
conda create -n allennlp python=3.7
```
2. Activate the new environment
```
conda activate allennlp
```
3. Install allennlp using pip (we use version 0.8.4)
```
pip install allennlp==0.8.4
```

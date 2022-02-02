The tagger-parser repo presents two folders dedicated to the data implied in our analysis:

1. [data](https://github.com/interactive-cookbook/tagger-parser/tree/main/data)
2. [data-conversions](https://github.com/interactive-cookbook/tagger-parser/tree/main/data-conversions)

## Our corpus

1. The [data](https://github.com/interactive-cookbook/tagger-parser/tree/main/data) folder contains our recipes corpus in [English](https://github.com/interactive-cookbook/tagger-parser/tree/main/data/English) and [German](https://github.com/interactive-cookbook/tagger-parser/tree/main/data/German).
Detailed information can be found [here](https://github.com/interactive-cookbook/tagger-parser/blob/main/data/English/README.md) for the English and [here](https://github.com/interactive-cookbook/tagger-parser/blob/main/data/German/README.md) for the German corpus.


  Independently of the language, data is always prepared differently according to the model it is fed to:

  * Data is in [CoNLL-2003](https://www.clips.uantwerpen.be/conll2003/ner/) format for the tagger ([English](https://github.com/interactive-cookbook/tagger-parser/tree/main/data/English/Tagger), [German](https://github.com/interactive-cookbook/tagger-parser/tree/main/data/German/Tagger))
  * Data is in [CoNLL-U](https://universaldependencies.org/format.html) format for the parser ([English](https://github.com/interactive-cookbook/tagger-parser/tree/main/data/English/Parser), [German](https://github.com/interactive-cookbook/tagger-parser/tree/main/data/German/Parser))

   
  Furthermore, data is always **split** into train, development and test set with proportions 80:10:10.

  | | Train | Development | Test
  :--- | :---: | :---: | :---:
  **# recipes** | 240 | 30 | 30


 **English corpus**

The recipes of the English corpus that are used to train our models come from the original Yamakata et al.'s (2020) corpus that can be found at [flowgraph](https://sites.google.com/view/yy-lab/resource/english-recipe-flowgraph) and [NER](https://sites.google.com/view/yy-lab/resource/english-recipe-ner).


 **German corpus**

The German corpus was self compiled and was annotated following [this](https://github.com/TheresaSchmidt/Recipe-Parser/blob/master/Bachelors_Thesis_Schmidt_Theresa.pdf) schema.


## Preprocessing & postprocessing

2. The [data-conversions](https://github.com/interactive-cookbook/tagger-parser/tree/main/data-conversions) folder contains  files used in order to convert the format of input/output data of our models.

[Here](https://github.com/interactive-cookbook/tagger-parser/blob/main/data-conversions/README.md) you can find all the information about these scripts.


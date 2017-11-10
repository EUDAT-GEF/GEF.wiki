## Introduction
There are at least two demo services shipped together with the GEF (Stanford syntactic parser and NLTK Part-of-speech tagger). They are meant to demonstrate how the GEF can be applied to Natural Language Processing (NLP) tasks. These services may help to understand how scientific workflows are constructed within the GEF: it includes the creation of service images, metadata formatting, job execution, etc.

### Stanford Parser
[Stanford parser](https://nlp.stanford.edu/software/lex-parser.shtml) is an open source software that allows to get a grammatical structure of a sentence. Such parsers are widely used in NLP, for example, in question answering, text classification, data linking, and in many other tasks. The GEF service based on the Stanford parser does not address any particular problem and is supposed to show the way a scientific can be transformed into a docker image format suitable for the GEF. As an input it takes a text file (with *.txt extension) containing a text in English (since this particular parser instance has only an English model), the parser processes the text by adding a syntactic annotation, the results are immediately displayed in a terminal window (they are not saved in a file and therefore the output volume remains empty).

### NLTK Part-Of-Speech Tagger
Description
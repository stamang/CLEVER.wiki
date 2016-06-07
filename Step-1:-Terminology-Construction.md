1) Format clinical notes for analysis by beginning each note with a unique note identifier followed by a tab character and the note text. 

Example: processNotes.py will transform the MIMIC notes to CCLEVER format, clever/res/corpus/testnotes.txt -> clever/res/corpus/textnotes_formatted.txt

     cd clever/src/step1/
     python processMimic.py

2) Build a word embedding model for corpus-driven term expansion.  This is described as Step 1 in the CLEVER framework, Terminology Construction.  First, compile word2vec.  

     cd clever/src/step1/word2vec
     make

*malloc.c is a non-standard header file and you may need to update the library to stdlib.c or remove it for compilation.

Then, use the clinical_phrases.sh code to normalize the corpus and learn a neural language model of the corpus.  

     cd clever/src/step1/
     ./clinical_phrases.sh

3) Use the word embedding model to enrich UMLS derived terms for clinical text analysis.  To run the model, which returns the 25 nearest neighbors to a query term in a high-dimensional vector space, based on distributional semantics

     ./distance vector-phrase.bin

Use the word embedding model to enrich UMLS derived terms for clinical text analysis.  Combine the task-specific terminology with CELVER's base terminology and place your dictionary here: clever/res/dicts
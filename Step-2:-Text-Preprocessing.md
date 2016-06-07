1) Run the CLEVER sequencer.  In your project directory, create output directories for each target class.  For example, the pqrs output directories are located here: /proj/pqrs/ and consist of "dem", "eyes", "ui" among others.  The example below targets the "DEM" class and writes annotations to the /proj/pqrs/dem output directory for further processing.  

     python sequencer.py --lexicon ../../res/dicts/clever_terminology.txt --section-headers ../../res/headers.txt --main-targets DEM --snippet-length 125 --snippets --notes ../../res/corpus/testnotes_formatted.txt --workers 2 --output /proj/pqrs/dem --left-gram-context 3 --right-gram-context 2

     python sequencer.py --lexicon ../../res/dicts/clever_terminology.txt --section-headers ../../res/headers.txt --main-targets ADVP --snippet-length 125 --snippets --notes ../../res/corpus/testnotes_formatted.txt --workers 2 --output ../../proj/test/advp --left-gram-context 3 --right-gram-context 2

     python sequencer.py --lexicon ../../res/dicts/clever_terminology.txt --section-headers ../../res/headers.txt --main-targets UI --snippet-length 125 --snippets --notes ../../res/corpus/testnotes_formatted.txt --workers 2 --output ../../proj/test/ui --left-gram-context 3 --right-gram-context 2

2) Optional: getTargets.py can be used to collect target terms for a select sample of patients and uses helperFcns.py
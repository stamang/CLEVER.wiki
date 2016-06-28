0) Create an output directory for CLEVER's annotations.  We're using the "ants" directory that we've already created and appears here:

     mkdir ../../proj/pqrs/ants


1) Run CLEVER's tagging and sequencing script.  In your project directory, create a project name for storing output. For example, the pqrs output directories are located in the "pqrs" directory here: /proj/pqrs/ants/*.  The "--output" parameter of the script is used to indicate the directory name consist.  The example below targets the "DEM", "ADVP" and "UI" word classes and writes annotations to the /proj/pqrs/dem output directory for further processing. 

     python sequencer.py --lexicon ../../res/dicts/custom/pqrs_terminology.txt --section-headers ../../res/headers.txt --main-targets DRECUR --snippet-length 125 --snippets --notes ../../res/corpus/testnotes_formatted.txt --workers 2 --output ../../proj/pqrs/ants/drecur --left-gram-context 3 --right-gram-context 2
     python sequencer.py --lexicon ../../res/dicts/custom/pqrs_terminology.txt --section-headers ../../res/headers.txt --main-targets LRECUR --snippet-length 125 --snippets --notes ../../res/corpus/testnotes_formatted.txt --workers 2 --output ../../proj/pqrs/ants/lrecur --left-gram-context 3 --right-gram-context 2
     python sequencer.py --lexicon ../../res/dicts/custom/pqrs_terminology.txt --section-headers ../../res/headers.txt --main-targets RECUR --snippet-length 125 --snippets --notes ../../res/corpus/testnotes_formatted.txt --workers 2 --output ../../proj/pqrs/ants/recur --left-gram-context 3 --right-gram-context 2
     python sequencer.py --lexicon ../../res/dicts/custom/pqrs_terminology.txt --section-headers ../../res/headers.txt --main-targets MBC --snippet-length 125 --snippets --notes ../../res/corpus/testnotes_formatted.txt --workers 2 --output ../../proj/pqrs/ants/mbc --left-gram-context 3 --right-gram-context 2
     python sequencer.py --lexicon ../../res/dicts/custom/pqrs_terminology.txt --section-headers ../../res/headers.txt --main-targets METS --snippet-length 125 --snippets --notes ../../res/corpus/testnotes_formatted.txt --workers 2 --output ../../proj/pqrs/ants/mets --left-gram-context 3 --right-gram-context 2
     python sequencer.py --lexicon ../../res/dicts/custom/pqrs_terminology.txt --section-headers ../../res/headers.txt --main-targets ADVP --snippet-length 125 --snippets --notes ../../res/corpus/testnotes_formatted.txt --workers 2 --output ../../proj/pqrs/ants/advp --left-gram-context 3 --right-gram-context 2
     python sequencer.py --lexicon ../../res/dicts/custom/pqrs_terminology.txt --section-headers ../../res/headers.txt --main-targets UI --snippet-length 125 --snippets --notes ../../res/corpus/testnotes_formatted.txt --workers 2 --output ../../proj/pqrs/ants/ui --left-gram-context 3 --right-gram-context 2
     python sequencer.py --lexicon ../../res/dicts/custom/pqrs_terminology.txt --section-headers ../../res/headers.txt --main-targets DEM --snippet-length 125 --snippets --notes ../../res/corpus/testnotes_formatted.txt --workers 2 --output ../../proj/pqrs/ants/dem --left-gram-context 3 --right-gram-context 2


Breaking down this parameters of sequencer.py:

     python sequencer.py 
          --lexicon ../../res/dicts/custom/pqrs_terminology.txt    #path of custom terminology
          --section-headers ../../res/headers.txt                  #path of CLEVER section header file
          --main-targets UI                                        #target class (one or more, comma separated)
          --snippet-length 125                                     #snippet length
          --snippets                                               #indicates you want snippets returned
          --notes ../../res/corpus/testnotes_formatted.txt         #path of formatted notes
          --workers 20                                             #number of process threads
          --output ../../proj/pqrs/ants/ui                         #output path for annotations
          --left-gram-context 3                                    #size of left n-gram context
          --right-gram-context 2                                   #size of right n-gram context

2) Optional: getTargets.py can be used to collect target terms for a select sample of patients and uses helperFcns.py
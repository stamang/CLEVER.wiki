## Patient-level Candidate Events

Now, track down the directory where you printed the annotations for your M (number of target classes) targets and cd there.

     clever/proj/[projectname]/ants/[target0]
     clever/proj/[projectname]/ants/[target1]
     clever/proj/[projectname]/ants/[target...]
     clever/proj/[projectname]/ants/[targetM]

For example, the PQRS directories for our example can be found here: 

     clever/proj/pqrs/ants/advp
     clever/proj/pqrs/ants/drecur
     clever/proj/pqrs/ants/lrecur
     ...
Make sure your annotations appear in the directories.  For example, for our "advp" target class, we see the following files in clever/proj/ants/advp.  The "extraction" files are raw annotation files:

     extraction-21891.tsv            # ants for the target class
     extraction-21892.tsv

     discover-21891.tsv	             # right and left side of snippet for further processing by Lexigram's Discover or another biomedical concept extraction tool
     discover-21892.tsv	

     context-left-21892.tsv          # for each candidate event, the LEFT context of the target as indicated in the sequencer.py script (set as trigram)
     context-left-21891.tsv
     context-left-stats.tsv          # stats on frequency of trigram, sorted by frequency
     context-right-21892.tsv	     # for each candidate event, the RIGHT context on the target as indicated in the sequencer.py script (set as bigram)
     context-right-21891.tsv
     context-right-stats.tsv         # stats on frequency of bigrams to the RIGHT of the target, sorted by frequency



If it doesn't exist, create the following directory:

     clever/proj/[pjtname]/ptseq     #the "ptseq" directory stored temporally ordered patient-level candidate events represented by the intermediate event schema

Then run getAntsXpt.py to aggregate annotations by patient into the clever/proj/[pjtname]/ants directory.

     python getAntsXPt.py [terminology] [project name]
     python getAntsXPt.py ../../res/dicts/custom/pqrs_terminology.txt pqrs

You should see the patient-level output printed here:

     clever/proj/[pjtname]/ptseq

## CLEVER Rules

Now, you are ready to create your CLEVER rule!  You execute it next.  You should create one rule execution file for each extractor, even if it must consider multiple target classes.  More on developing CLEVER rules and using them for weakly supervision the training of a statistical extractor can be found in our manuscripts.  An example of a rule execution files for extracting metastatic status for primary BC patients is here:  

     python clever/src/step4/mbcClassRule.py 

## Patient-level Event Labeling

If it doesn't exist, create the following directory for storing labeled event output:

     clever/proj/[pjtname]/labeled   #for labeled patient-level events

Create directories to store the labeled output for each not target class:

     mkdir clever/proj/[pjtname]/labeled/[target0]
     mkdir clever/proj/[pjtname]/labeled/[target1]
     mkdir clever/proj/[pjtname]/labeled/[...]
     mkdir clever/proj/[pjtname]/labeled/[targetM]

Then run your CLEVER rule.  An example metastatic breast cancer status extractor for patients with a primary breast tumor can be found here:

     python clever/src/step4/mbcClassRule.py

You should see labeled output printed here:

     clever/proj/[pjtname]/labeled/[target]/*








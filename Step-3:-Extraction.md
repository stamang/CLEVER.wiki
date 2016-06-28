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

If it doesn't exist, create the following directory:

     clever/proj/[pjtname]/ptseq     #the "ptseq" directory stored temporally ordered patient-level candidate events represented by the intermediate event schema

Then run getAntsXpt.py to aggregate annotations by patient into the clever/proj/[pjtname]/seq directory.

     python clever/src/step3/getAntsXpt.py

You should see the patient-level output printed here:

     clever/proj/[pjtname]/ptseq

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








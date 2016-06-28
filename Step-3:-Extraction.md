## Patient-level Candidate Events

Now, track down the directory where you printed the annotations for your M (number of target classes) targets and cd there.

     clever/proj/[projectname]/[target0]
     clever/proj/[projectname]/[target1]
     clever/proj/[projectname]/[target...]
     clever/proj/[projectname]/[targetM]

Mine are here: 

     clever/proj/pqrs/advp
     clever/proj/pqrs/drecur
     clever/proj/pqrs/lrecur
     ...

If they don't exist, create the following directories:

     clever/proj/[pjtname]/ptseq
     clever/proj/[pjtname]/labeled

Then run getAntsXpt.py to aggregate annotations by patient into the clever/proj/[pjtname]/seq directory.

     python clever/src/step3/getAntsXpt.py

You should see the patient-level output printed here:

     clever/proj/[pjtname]/ptseq

## Patient-level Event Labeling

Create directories for each target classes labeled output:

     mkdir clever/proj/[pjtname]/labeled/[targets]

Then run your CLEVER rule.  An example metastatic breast cancer status extractor for patients with a primary breast tumor can be found here:

     python clever/src/step4/mbcClassRule.py

You should see labeled output printed here:

     clever/proj/[pjtname]/labeled/[target]/*








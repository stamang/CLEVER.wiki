## Patient-level Sequence Extraction

Now, track down the directory where you printed the annotations and cd there.  Mine is here:

     clever/proj/pqrs/mbc

If they don't exist, create the following directories:

     clever/proj/[pjtname]/ptseq
     clever/proj/[pjtname]/labeled

Then run getAntsXpt.py to aggregate annotations by patient into the clever/proj/[pjtname]/seq directory.

     python clever/src/step3/getAntsXpt.py










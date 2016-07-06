CLEVER's demo, an application designed for quality measurement event detection, has four steps.  Since the original study data is not available for distribution, our demo works off MIMIC test notes.  However, MIMIC data is ICU-specific and our application is designed to leverage all types of note types found in modern .EHRs

##Step 1##
The first step is terminology construction.  This step involves identifying the key concepts required for detecting a clinical events that is associated with an increase in a quality measure's numerator or denominator.    Then, after using biomedical language resources (i.e., the UMLS and the SPECIALIST Lexicon) to identify a set of biomedical “seed” terms, we used a phrase embedding model to bootstrap a terminology tailored for automatically detecting our events of interest from clinical text.  

##Step 2##
In the second step, pre-processing, the clinical terminology constructed in the first step is used to tag the clinical notes and extract “features” from the text to populate an intermediate event schema.  For terms that are associated with an event of interest, the intermediate event schema provides a range of high features such as note type and low-level event features such as the character offsets of each detected term that are used for downstream analysis.   

##Step 3##
In the third step, extraction, we combined information from the intermediate event schema with each patient’s structured EHR data to build a patient-level candidate event matrix.  The candidate event matrix uses the document creation time associated with each candidate event to order each patients labeled events from, the date of their initial qualifying visit, through , where “max” is the length of the measurement observation.  

##Step 3##
In the final step, each patient’s event information is combined to calculate the measure’s event detection rate.

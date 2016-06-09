1) Based on the 2015 PQRS specifications, determine patient eligibility for each measure. The files noted below can be found in CLEVER's "ptselection" directory.  

     CLEVER/proj/pqrs/ptselection/* 

- _Measure #47 (NQF 0326): Advanced Care Plan_: Age and CPT - Eligible patients are 65 years or older with have one of the CPT codes indicated in the `advdir.cpt.denom` file
- _Measure #48: Urinary Incontinence Assessment_: Age, Gender and CPT - Eligible patients are female, 65 years or older and have one of the CPT codes indicated in the `ui.cpt.denom` file 
- _Urinary Incontinence Characterization_: same as Measure #48
- _Measure #191 (NQF 0565): 20/40 or Better Visual Acuity within 90 Days Following Cataract Surgery_: Age and CPT - Eligible patients are 18 years or older with one of the CPT codes indicated in the `eyes.cpt.denom` file 
- _Measure #280: Staging of Dementia_: CPT and ICD - Eligible patients have one of the CPT codes indicated in the `dm.cpt.denom` file AND one of the ICD codes in dm.icd.denom
- _Measure #286: Counseling Regarding Safety Concern_: same as Measure #280
- _Measure #287: Counseling Regarding Risks of Driving_: same as Measure #280
- _Measure #194: Oncology: Cancer Stage Documented_: CPT and ICD - Eligible patients have one of the CPT codes indicated in the `ca.cpt.denom` file AND one of the ICD codes in ca.icd.denom

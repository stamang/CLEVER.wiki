1) Based on the 2015 PQRS specifications, determine patient eligibility for each measure. The files noted below can be found in CLEVER's "ptselection" directory.  

     CLEVER/proj/pqrs/ptselection/* 

- Eligible patients for _Measure #47 (NQF 0326): Advanced Care Plan_ include individuals 65 years or older with have one of the CPT codes indicated in the `advdir.cpt.denom` file
- Eligible patients for Measure #48: Urinary Incontinence Assessment_ include individuals that are female, 65 years or older and have one of the CPT codes indicated in the `ui.cpt.denom` file 
- Eligible patients for Measure #50: Urinary Incontinence Characterization_ will includes the same set of individuals eligible for Measure #48
- Eligible patients for Measure #191 (NQF 0565): 20/40 or Better Visual Acuity within 90 Days Following Cataract Surgery_ include individuals 18 years or older with one of the CPT codes indicated in the `eyes.cpt.denom` file 
- Eligible patients for Measure #280: Staging of Dementia_ include individuals with one of the CPT codes indicated in the `dm.cpt.denom` file AND one of the ICD codes in dm.icd.denom
- Eligible patients for Measure #286: Counseling Regarding Safety Concern_ will includes the same set of individuals eligible for Measure #280
- Eligible patients for Measure #287: Counseling Regarding Risks of Driving_ will includes the same set of individuals eligible for Measure #280
- Eligible patients for Measure #194: Oncology: Cancer Stage Documented_ include individuals with one of the CPT codes indicated in the `ca.cpt.denom` file AND one of the ICD codes in ca.icd.denom

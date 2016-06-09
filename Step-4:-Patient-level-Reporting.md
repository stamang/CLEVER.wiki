1) Based on the 2015 PQRS specifications, determine patient eligibility for each measure. The files noted below can be found in CLEVER's "ptselection" directory.  

     CLEVER/proj/pqrs/ptselection/* 

- Measure #47: **Age and CPT** - Eligible patients are 65 years or older with have one of the CPT codes indicated in the `advdir.cpt.denom` file
- Measure #48, #50: **Age, Gender and CPT **- Eligible patients are female, 65 years or older and have one of the CPT codes indicated in the `ui.cpt.denom` file 
- Measure #191: **Age and CPT **- Eligible patients are 18 years or older with one of the CPT codes indicated in the `eyes.cpt.denom` file 
- Measure #280, #286, #287: **CPT and ICD **- Eligible patients have one of the CPT codes indicated in the `dm.cpt.denom` file AND one of the ICD codes in dm.icd.denom
- Measure #194: **CPT and ICD** - Eligible patients have one of the CPT codes indicated in the `ca.cpt.denom` file AND one of the ICD codes in ca.icd.denom

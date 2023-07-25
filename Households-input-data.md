## Households
- date: "2023-07-20"
- file location: U:\\workspace\\activitysim_inputs\\data_raw\\MAZ
- columns: ['BLDGSZ', 'HHID', 'HHT', 'NOC', 'PERSONS', 'PUMA5', 'SERIALNO', 'TAZ',
       'TENURE', 'UNITTYPE', 'VEHICL', 'bucketBin', 'h0511', 'h1215', 'h1617',
       'h1824', 'h2534', 'h3549', 'h5064', 'h6579', 'h80up', 'hNOCcat',
       'hadkids', 'hadnwst', 'hadwpst', 'hinccat1', 'hinccat2', 'hmultiunit',
       'hownrent', 'hsizecat', 'htypdwel', 'hunittype', 'hwrkrcat', 'income',
       'workers', 'MAZ', 'is_mf', 'hhagecat', 'hfamily', 'h0004', 'hwork_f',
       'hwork_p', 'huniv', 'hnwork', 'hretire', 'hpresch', 'hschpred',
       'hschdriv', 'originalPUMA']
       
### Households data dictionary
- **BLDGSZ**: Home dwelling type?
- **HHID**
- **HHT**: Household types - defined by the Census Bureau and used in ACS table B11001.
    + 0: None
    + 1: Married-couple family
    + 2: Male householder, no spouse present
    + 3: Female householder, no spouse present
    + 4: Nonfamily household, male alone
    + 5: Nonfamily household, male not alone
    + 6: Nonfamily household, female alone
    + 7: Nonfamily household, female not alone
- **NOC**: number of children
- **PERSONS**: hhsize - number of persons
- **PUMA5**
- **SERIALNO**: Housing/Group Quarters (GQ) Unit Serial Number (from urbansim\\synthesizer\\gui\\data
\\PUMS2000_Variables.csv)
- **TAZ**
- **TENURE**
- **UNITTYPE**
- **VEHICL**
- **bucketBin**
- **h0511**, **h1215**, **h1617**, **h1824**, **h2534**, **h3549**, **h5064**, **h6579**, **h80up**: Age category - number of persons in each category
- **hNOCcat**: number of children category
    + 0: no children
    + 1: has children
- **hadkids**
- **hadnwst**: student nonworker
- **hadwpst**: student worker
- **hinccat1**, **hinccat2**: Household income categorization, coarse (1-4) and detailed (1-9)
    + coarse (1-4)  
        - 1: -1 - 20000
        - 2: - 50000
        - 3: -  100000
        - 4: - 99999999999999
    + detailed (1-9)
        - 1: -1 - 10000
        - 2: - 20000
        - 3: - 30000
        - 4: - 40000
        - 5: - 50000
        - 6: - 60000
        - 7: - 75000
        - 8: - 100000
        - 9: - 99999999999999
- **hmultiunit**: multifamily units
    + 0: single family unit
    + 1: multifamily units
- **hownrent**: 
    + 1: Own
    + 2: Rent
    + 3: Other
    + 9: Missing
- **hsizecat**: Houeshold size category (1, 2, 3, 4+)
- **htypdwel**: Home dwelling type
    + 1: SFH detached
    + 2: duplex or apt
    + 3: mobile home etc)
- **hunittype**: unit type from person seed (PUMS) data
- **hwrkrcat**: Number of workers in family
- **income**: household income
- **workers**: number of workers
- **MAZ**
- **is_mf**: is multifamily units
- **hhagecat**
- **hfamily**
- **h0004**
- **hwork_f**
- **hwork_p**
- **huniv**
- **hnwork**
- **hretire**
- **hpresch**
- **hschpred**
- **hschdriv**
- **originalPUMA**
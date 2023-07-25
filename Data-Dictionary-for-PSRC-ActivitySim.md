Definitions of variables for input files
# Create ActivitySim Inputs
- data processing script location: [create_activitysim_inputs.py](https://github.com/psrc/psrc_activitysim/blob/main/scripts/data_prep/create_activitysim_inputs.py)
- data dictionary reference: [BayAreaMetro/modeling-website](https://github.com/BayAreaMetro/modeling-website/wiki/DataDictionary), [ActivitySim DataSChema](https://activitysim.github.io/activitysim/v1.2.0/howitworks.html?highlight=pagecat#data-tables)
- households
- persons
- land use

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

## Persons
- date: "2023-07-20"
- file location: U:\\workspace\\activitysim_inputs\\data_raw\\MAZ
- columns: ['PERID', 'PNUM', 'age', 'household_id', 'pemploy', 'pstudent', 'ptype',
            'sex', 'RELATE', 'ESR', 'GRADE', 'PAUG', 'DDP', 'WEEKS', 'HOURS', 'MSP',
            'POVERTY', 'EARNS', 'pagecat', 'padkid']

### Persons data dictionary

- **PERID**
- **PNUM**
- **age**
- **household_id**
- **pemploy**:
    + 1:	Paid Full-Time Worker
    + 2:	Paid Part-Time Worker
    + 3:	Not a Paid Worker
    + 4:	age < 16
- **pstudent**
    + 1: grade school
    + 2: University Student
    + 3: other people (include non-students?)
- **ptype**
    + 1: Full-Time Worker
    + 2: Part-Time Worker
    + 3: University Student
    + 4: Non-Working Adult Age <65
    + 5: Non-Working Adult Age 65+
    + 6: High School Student Age 16+
    + 7: Child Age 5-15
    + 8: Child Age 0-4
- **sex**
    + 1: Male
    + 2: Female
    + -1: Missing
- **RELATE**
- **ESR**: Employment Status Recode
- **GRADE**: School Enrollment: Grade Level Attending
- **PAUG**: Augmented Person Flag
- **DDP**: Augmented Person Flag
- **WEEKS**: Weeks Worked
- **HOURS**: Hours per Week
- **MSP'**: Married Spouse Present Recode
- **POVERTY**: Person's Poverty Status
- **EARNS**: Person's Total Earnings
- **pagecat**
- **padkid**


## Land Use
- date: "2023-07-20"
- file location: U:\\workspace\\activitysim_inputs\\data_raw\\MAZ
- columns: ['AGE0004', 'AGE0519', 'AGE2044', 'AGE4564', 'AGE65P', 'AGREMPN',
            'CIACRE', 'COLLFTE', 'COLLPTE', 'COUNTY', 'DISTRICT', 'EMPRES',
            'FPSEMPN', 'HEREMPN', 'HHINCQ1', 'HHINCQ2', 'HHINCQ3', 'HHINCQ4',
            'HHPOP', 'HSENROLL', 'MFDU', 'MWTEMPN', 'OPRKCST', 'OTHEMPN', 'PRKCST',
            'RESACRE', 'RETEMPN', 'SD', 'SFDU', 'SHPOP62P', 'TAZ', 'TERMINAL',
            'TOPOLOGY', 'TOTACRE', 'TOTEMP', 'TOTHH', 'TOTPOP', 'ZERO', 'area_type',
            'gqpop', 'hhlds', 'sftaz', 'MAZ', 'GSENROLL', 'transit_score',
            'transit_score_scaled', 'sfunits', 'mfunits', 'percent_mf',
            'mixed_use2_1', 'density_index', 'buff_density_index', 'density',
            'mixed_use3_1', 'hh_1', 'emptot_1', 'hh_2', 'emptot_2',
            'access_dist_transit']

### Land Use data dictionary
- **AGE0004**, **AGE0519**, **AGE2044**, **AGE4564**, **AGE65P**
- **AGREMPN**: construction, mining, and other - natural resources
- **FPSEMPN**: other office - financial and professional services
- **HEREMPN**: educational - health, education, and recreational/ medical - health, educational, and recreational
- **MWTEMPN**: industrial - manufacturing, wholesale trade, and transport
- **OTHEMPN**: government - other employment/ other service - other employment
- **RETEMPN**: retail trade - retail trade/ retail - retail
- **CIACRE**: commercial acreage
- **COLLFTE**: students: college FTE 
- **COLLPTE** (FIXME: all college students are full-time for now)
- **COUNTY**
- **DISTRICT**
- **EMPRES**: employed residents
- **HHINCQ1**, **HHINCQ2**, **HHINCQ3**, **HHINCQ4**: Households in the lowest income quartile (less than \$30,000 annually in \$2000)
    + 1: < 30000
    + 2: - 60000
    + 3: - 100000
    + 4: > 100000
    
- **HHPOP**
- **HSENROLL**: students - high school
- **MFDU**
- **OPRKCST**: Hourly parking rate paid by short-term parkers
- **PRKCST**: Hourly parking rate paid by long-term hours (8 hours) - take the average for all parcels (weighted by number of spaces)
- **RESACRE**: Acreage occupied by residential development
- **SD**
- **SFDU**: single family dwelling units, not used (FIXME: all -1 for now)
- **SHPOP62P**: Share of population 62 or older
- **TAZ**
- **TERMINAL**
- **TOPOLOGY**
- **TOTACRE**
- **TOTEMP**: total employment
- **TOTHH**: total households
- **TOTPOP**: Total population by TAZ
- **ZERO**
- **area_type**
- **gqpop**
- **hhlds**
- **sftaz**
- **MAZ**
- **GSENROLL**: students: grade school
- **transit_score**
- **transit_score_scaled**
- **sfunits**
- **mfunits**
- **percent_mf**
- **mixed_use2_1**
- **density_index**: Calculate density index as a check; should not be null
- **buff_density_index**
- **density**
- **mixed_use3_1**
- **hh_1**
- **emptot_1**
- **hh_2**
- **emptot_2**
- **access_dist_transit**: Distance to transit - Get closest for now

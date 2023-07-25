# Definitions of variables for input files

- data processing script location: [create_activitysim_inputs.py](https://github.com/psrc/psrc_activitysim/blob/main/scripts/data_prep/create_activitysim_inputs.py)
- data dictionary reference: [BayAreaMetro/modeling-website](https://github.com/BayAreaMetro/modeling-website/wiki/DataDictionary), [ActivitySim DataSChema](https://activitysim.github.io/activitysim/v1.2.0/howitworks.html?highlight=pagecat#data-tables)
- [Households input data](https://github.com/psrc/psrc_activitysim/wiki/Households-input-data)
- persons
- land use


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

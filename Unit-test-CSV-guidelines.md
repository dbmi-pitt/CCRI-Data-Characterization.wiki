# An example for each available test
Below is an example of a CSV covering all available PCORI DC tests in this library:

```
table, field, test
,,DC 1.01
,,DC 1.02
,,DC 1.03
,,DC 1.04
DEMOGRAPHIC,PATID,DC 1.05
LAB_RESULT_CM,RESULT_UNIT,DC 1.06
ENCOUNTER,ENCOUNTERID,DC 1.07
DIAGNOSIS,,DC 1.08
VITAL,,DC 1.09
DIAGNOSIS,ENC_TYPE,DC 1.10
CONDITION,ENCOUNTERID,DC 1.11
PROCEDURES,PROVIDERID,DC 1.12
DIAGNOSIS,,DC 1.13
VITAL,HT,DC 2.02
DIAGNOSIS,DX,DC 3.01
PROCEDURES,PX,DC 3.02
OBS_CLIN,OBSCLIN_CODE,DC 3.03
DIAGNOSIS,DX,DC 3.04
PROCEDURES,PX,DC 3.05
ENCOUNTER,ADMIT_DATE,DC 3.07
LAB_RESULT_CM,RESULT_NUM,DC 3.10
VITAL,MEASURE_DATE,DC 3.11
```

# Guidelines
- The headers of this file must be named `table, field, test`
- DC 1.05, 1.06, 1.07, 1.10, 1.11, 1.12, 2.02, 3.03, 3.04, 3.05, 3.07, 3.10, 3.11 require all 3 arguments (table, field, test).
- DC 1.08, 1.09, 1.13 take only table and test as arguments; field should be left null.
- DC 1.01, 1.02, 1.03, 1.04 take only test as an argument; table and field should be left null.
- It is recommended that this file is stored in the /inst/ subdirectory of the project and named unit_tests_41.csv (for CDM 4.1) or unit_tests_31.csv (for CDM 3.1). The exact path and naming can be modified, if necessary, in the 02-unit-tests-{rdbms}.R script.
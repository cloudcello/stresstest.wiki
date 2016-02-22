## Example 1:

This package was developed while debugging the function ES() from the PerformanceAnalytics package.
The function has multiple parameters and there are multiple functions supported by Fortran code with their own specifics. 
Sometimes an error output state is valid; however, sometimes it can be useful to know what combination of inputs can produce error states within a function.

This package allows to make sure most of the edge-case behavior of the function is known in 4 simple steps.

1) Create a register of all the options for all the arguments that need to be tested.

``` r
r <- list()
r$R                = list( pr ) # TODO: variable name as character string ?
r$p                = list( 0.95, "__MISSING__" )
r$method           = list( "modified", "gaussian", "historical", "__MISSING__" )
r$clean            = list( "none", "boudt", "geltner", "__MISSING__" )
r$portfolio_method = list( "single", "component", "__MISSING__" )
r$weights          = list( "NULL", c(1.0), "__MISSING__" )
r$mu               = list( "NULL", "__MISSING__" )
r$sigma            = list( "NULL", "__MISSING__" )
r$m3               = list( "NULL", "__MISSING__" )
r$m4               = list( "NULL", "__MISSING__" )
r$invert           = list( "TRUE", "FALSE", "__MISSING__" )
r$operational      = list( "TRUE", "FALSE", "__MISSING__" )
str(r) # visually double-check the result
```
Notes:  
'\__MISSING\__' indicates that an argument will be omitted.  
'pr' is the name of the dataset to be used.  

2) Generate all the possible combinations of argument-option pairs
``` r
generate.argset(arg_register = r)
```
the package should produce output similar to the following:
```
----------------------------------------------------------------------
Generating argset
----------------------------------------------------------------------
 logi [1:41472, 1:12] NA NA NA NA NA NA ...
 chr [1:41472] "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" "" ...
----------------------------------------------------------------------
Result: SUCCESS.
Returning test combinations of arguments within an environment
----------------------------------------------------------------------
The following objects are available within the testing environment:
[1] "arg_register"           "container_test_args"    "container_test_results" "result_slot_max"        "result_slot_next"  
```

3) Load the package of the function to be tested and data (stored as 'package data' within this package) and run the test.
``` r
require(PerformanceAnalytics)
data(ES_test_data)

# Run the test
apply.argset(FUN="ES")
```

At the end of the test, the package will print something similar to this:
```
Test results were saved in the test environment in 'container_test_results'
[1] "arg_register"           "container_test_args"    "container_test_results" "result_slot_max"        "result_slot_next"      
Test data was saved in ../Documents as StressTest_ES_2016-02-22-22-29-56.RData
```

4) Print a test summary and plot the inputs associated with error steps (if necessary)
``` r
test_summary()
plot.tests()
```

```
Stresstest: Argument-Option Combination Results
========================================================
  ARG~OPT        Arg Name        PASS    FAIL    FAIL%
--------------------------------------------------------
   1 ~  1    R                  21888   19584    47.2
   2 ~  1    p                  10944    9792    47.2
   2 ~  2    p                  10944    9792    47.2
   3 ~  1    method              4608    5760    55.6
   3 ~  2    method              4608    5760    55.6
   3 ~  3    method              8064    2304    22.2
   3 ~  4    method              4608    5760    55.6
   4 ~  1    clean               5472    4896    47.2
   4 ~  2    clean               5472    4896    47.2
   4 ~  3    clean               5472    4896    47.2
   4 ~  4    clean               5472    4896    47.2
   5 ~  1    portfolio_method    9216    4608    33.3
   5 ~  2    portfolio_method    3456   10368    75.0
   5 ~  3    portfolio_method    9216    4608    33.3
   6 ~  1    weights            10368    3456    25.0
   6 ~  2    weights             1152   12672    91.7
   6 ~  3    weights            10368    3456    25.0
   7 ~  1    mu                 10944    9792    47.2
   7 ~  2    mu                 10944    9792    47.2
   8 ~  1    sigma              10944    9792    47.2
   8 ~  2    sigma              10944    9792    47.2
   9 ~  1    m3                 10944    9792    47.2
   9 ~  2    m3                 10944    9792    47.2
  10 ~  1    m4                 10944    9792    47.2
  10 ~  2    m4                 10944    9792    47.2
  11 ~  1    invert              7296    6528    47.2
  11 ~  2    invert              7296    6528    47.2
  11 ~  3    invert              7296    6528    47.2
  12 ~  1    operational         7296    6528    47.2
  12 ~  2    operational         7296    6528    47.2
  12 ~  3    operational         7296    6528    47.2
========================================================

Stresstest: Summary
==============================================================================
      Arg Name               Failure Rate Contribution, % (Max - Min)         
------------------------------------------------------------------------------
                 R   0.0  '                                                  '
                 p   0.0  '                                                  '
            method  33.3  '*****************                                 '
             clean   0.0  '                                                  '
  portfolio_method  41.7  '*********************                             '
           weights  66.7  '*********************************                 '
                mu   0.0  '                                                  '
             sigma   0.0  '                                                  '
                m3   0.0  '                                                  '
                m4   0.0  '                                                  '
            invert   0.0  '                                                  '
       operational   0.0  '                                                  '
==============================================================================
```

```
Stresstest: Argument-Option Combination Results
========================================================
  ARG~OPT        Arg Name        PASS    FAIL    FAIL%
--------------------------------------------------------
   1 ~  1    R                     19      17    47.2
   2 ~  1    method                 4       5    55.6
   2 ~  2    method                 4       5    55.6
   2 ~  3    method                 7       2    22.2
   2 ~  4    method                 4       5    55.6
   3 ~  1    portfolio_method       8       4    33.3
   3 ~  2    portfolio_method       3       9    75.0
   3 ~  3    portfolio_method       8       4    33.3
   4 ~  1    weights                9       3    25.0
   4 ~  2    weights                1      11    91.7
   4 ~  3    weights                9       3    25.0
========================================================

Stresstest: Summary
==============================================================================
      Arg Name               Failure Rate Contribution, % (Max - Min)         
------------------------------------------------------------------------------
                 R   0.0  '                                                  '
            method  33.3  '*****************                                 '
  portfolio_method  41.7  '*********************                             '
           weights  66.7  '*********************************                 '
==============================================================================
```    


![plot.test_output](http://i.imgur.com/7iEYrCX.png)


***
``` r

    r <- list()
    r$R                = list( pr ) # TODO: variable name as character string ?
    # r$p                = list( 0.95, "__MISSING__" )
    r$method           = list( "modified", "gaussian", "historical", "__MISSING__" )
    # r$clean            = list( "none", "boudt", "geltner", "__MISSING__" )
    r$portfolio_method = list( "single", "component", "__MISSING__" )
    r$weights          = list( "NULL", c(1.0), "__MISSING__" )
    # r$mu               = list( "NULL", "__MISSING__" )
    # r$sigma            = list( "NULL", "__MISSING__" )
    # r$m3               = list( "NULL", "__MISSING__" )
    # r$m4               = list( "NULL", "__MISSING__" )
    # r$invert           = list( "TRUE", "FALSE", "__MISSING__" )
    # r$operational      = list( "TRUE", "FALSE", "__MISSING__" )
```
and check again:
```
str(r)
List of 4
 $ R               :List of 1
  ..$ :An ‘xts’ object on 2002-10-21/2002-10-31 containing:
  Data: num [1:10, 1] 0 0 0 0 0 0 0 0 0 0
 - attr(*, "dimnames")=List of 2
  ..$ : chr [1:10] "GBPUSD.DailyEndEq" "GBPUSD.DailyEndEq" "GBPUSD.DailyEndEq" "GBPUSD.DailyEndEq" ...
  ..$ : chr "GBPUSD.DailyEndEq"
  Indexed by objects of class: [Date] TZ: 
  xts Attributes:  
 NULL
 $ method          :List of 4
  ..$ : chr "modified"
  ..$ : chr "gaussian"
  ..$ : chr "historical"
  ..$ : chr "__MISSING__"
 $ portfolio_method:List of 3
  ..$ : chr "single"
  ..$ : chr "component"
  ..$ : chr "__MISSING__"
 $ weights         :List of 3
  ..$ : chr "NULL"
  ..$ : num 1
  ..$ : chr "__MISSING__"
```

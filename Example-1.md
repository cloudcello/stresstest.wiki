## Example 1:

This package was developed while debugging the function ES() from the PerformanceAnalytics package.
The function has multiple parameters and there are multiple functions supported by Fortran code with their own specifics. 
Sometimes an error output state is valid; however, sometimes it can be useful to know what combination of inputs can produce error states within a function.

To make sure most of the edge-case behavior of the function is known, this package allows to do the following:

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

3) load the package of the function to be tested and data (stored as 'package data' within this package)
``` r
require(PerformanceAnalytics)
data(ES_test_data)
```

3) Run the test
``` r
apply.argset(FUN="ES")
```

At the end of the test, the package will print something similar to this:
```
Test results were saved in the test environment in 'container_test_results'
[1] "arg_register"           "container_test_args"    "container_test_results" "result_slot_max"        "result_slot_next"      
Test data was saved in ../Documents as StressTest_ES_2016-02-22-22-29-56.RData
```

4) Print a test summary
``` r
test_summary()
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

5) Plot the input states of the function correlated with 'error' output states
``` r
plot.tests()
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

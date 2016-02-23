**Draft**

The need to assure fault tolerance usually arises in the context of time consuming operations. Such operations might include, for example, long parameter set scans using functions built upon Fortran or C code. While errors in R could be caught using try/tryCatch/etc., error states arising outside the R language environment might cause crashes and lost CPU time.

This package allows to identify arguments that cause errors. The package can also help in debugging and adjusting undesirable behavior of a function.

The testing process involves 4 simple steps:  
1) Create a register `(r)` of all the argument options to be tested.  
2) Run `generate.argset(r)` to generate all possible combinations of argument values.  
3) Run `apply.argset(FUN="function")` to run the test.  
4) Run `test_summary(); plot.tests()` to produce a test summary and plot argument combinations associated with 'error' states.  

The following example goes through this process twice: the first time -- to identify what arguments are associated with errors, and the second time -- to identify specific combinations of values for those arguments.

### Test 1: Identifying Arguments
_Do not run unless you have time for over 40K tests. Use code from 'Test 2' below (almost identical)._
``` r
# Step 1: Create an argument 'register'
r <- list()
r$R                = list( pr )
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
str(r) # To double-check the result visually

# Step 2: Generate all argument-option combinations
generate.argset(arg_register = r)

# Step 3: Load the package of the function to be tested and data (if needed) and run the test.
require(PerformanceAnalytics)
data(ES_test_data) # contains the 'pr' object used with the R argument

# Run the test
apply.argset(FUN="ES")

# Step 4: Print a test summary and plot the inputs associated with error steps (if necessary)
test_summary()
plot.tests()
```
Notes:  
'\__MISSING\__' indicates that an argument will be omitted.  
'pr' is the name of the dataset to be used.  

The code above produced the following output.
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
The summary above shows that the main arguments that might potentially explain the variability in the 'error' outcome are 3, 5, and 6. So it makes sense to make a smaller test and study each combination of arguments. This has been done just below.
***

### Test 2: Identifying Specific Combinations (Test Case Reduction)
_Run the following as an example (36 tests should take just a couple of seconds)._
``` r
# Step 1: Create an argument 'register' 
#         simply commenting out the unneeded parts of the initial 'register' from Test 1
r <- list()
r$R                = list( pr )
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

# Step 2: Generate all argument-option combinations
generate.argset(arg_register = r)

# Step 3: Load the package of the function to be tested and data (if needed) and run the test.
require(PerformanceAnalytics)
data(ES_test_data) # contains the 'pr' object used with the R argument

# Run the test
apply.argset(FUN="ES")

# Step 4: Print a test summary and plot the inputs associated with error steps (if necessary)
test_summary()
plot.tests()
```
The code above produced the following output.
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

The chart clearly shows that the middle option of the argument 'weights' has the most associated error outcomes. This was visible from the text summary as well.  
At the same time, the 3rd option of the argument 'method' is associated with fewer errors than the rest. A closer examination showed that this option ("historical") is no longer supported by the code.

### Conclusion
This small demonstration shows how one can find spots in the code that might require attention using brute force stress testing and visual analysis.

### Appendix
A log from Test 2 can be viewed [here](https://www.irccloud.com/pastebin/8JkiISjK/).  
A 'parallel plot' from Test 1 can be viewed [here](http://i.imgur.com/EMdXfTX.png).  

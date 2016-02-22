## Example 1:

This package was developed while debugging the function ES() from the PerformanceAnalytics package.
The function has multiple parameters and there are multiple functions supported by Fortran code with their own specifics. 
Sometimes an error output state is valid; however, it is useful to know what can produce those error states, especially when it is critical that such error states be avoided.

To make sure most of the edge-case behavior of the function is known, the package allows to do the following:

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
'__MISSING__' indicates that an argument will be omitted.
'pr' is the name of the dataset to be used.

2) Generate all the possible combinations of argument-option pairs
``` r
generate.argset(arg_register = r)
```

3) load the package and data
``` r
require(PerformanceAnalytics)
data(ES_test_data)
```

3) Run the test
``` r
apply.argset(FUN="ES")
```

4) Print a test summary
test_summary()
    
5) Plot the input states of the function correlated with 'error' output states
``` r
plot.tests()
```

![plot.test() output](http://imgur.com/7iEYrCX)
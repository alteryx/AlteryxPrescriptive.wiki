# Home

Welcome to the AlteryxPrescriptive wiki!

## Sensitivity Analysis
Sensitivity analysis report is only available when all the following conditions are satisfied:
- Linear programming
- All decision variables are **continuous**
- “Simplex” method is used by the solver
Thus, we won't have sensitivity analysis for 
- Mixed integer programming
- Quadratic programming

### Sensitivity analysis in Excel Solver
An example:

![sen_excel](http://imgur.com/qFduiYr)

There are two parts of the report:
* Variable Cells
* Constraints
**Variable Cells:  **Study how the change of the coefficients in objective function affects the final solution.
* *Final Value*: final solution for each decision variable, based on the original problem setup.
* *Reduced Cost* (*opportunity cost*): the unit the optimal objective will increase, if the coefficient increases by 1 unit. 
* *Objective Coefficient*: the original coefficient for each decision variable in the object function.
* *Allowable Increase*:  the maximum increase possible to maintain the same final solution.
* *Allowable Decrease*: the maximum decrease possible to maintain the same final solution.
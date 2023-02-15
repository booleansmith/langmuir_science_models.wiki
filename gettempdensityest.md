# gettempdensityest
Get Temperature and Density Estimates from Langmuir IV curve data.

## Syntax
[[t](#t---Estimated-Temperature),[n](#n---Estimated-Density)] = gettempdensityest(V,I)
[[t](#t---Estimated-Temperature),[n](#n---Estimated-Density)] = gettempdensityest(V,I,tempEst,densityEst)
[[t](#t---Estimated-Temperature),[n](#n---Estimated-Density)] = gettempdensityest(V,I,...,instrumentParams)
[[t](#t---Estimated-Temperature),[n](#n---Estimated-Density)] = gettempdensityest(V,I,...,name,value)

## Description
[t,n] = gettempdensityest(V,I) returns a scaler temperature, t, and scaler density, n, estimation for a given IV curve. V and I must be double arrays of the lame length.

[t,n] = gettempdensityest(V,I,tempEst,densityEst) bases temperature and density estimation off of an initial guess tempEst, and densityEst.

## Input Arguments
### V - Applied potential
double array

### I - Measured Return Current
double array

## Optional Input Arguments 
###

## Output Arguments
### t - Estimated Temperature
double
Estimated temperature of IV curve
### n - Estimated Density
double
Estimated density of the IV curve

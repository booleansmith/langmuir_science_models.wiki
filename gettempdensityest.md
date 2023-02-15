# gettempdensityest
Get Temperature and Density Estimates from Langmuir IV curve data.

## Syntax
[t,n] = GETTEMPDENSITYEST(V,I)
[t,n] = GETTEMPDENSITYEST(V,I,tempEst,densityEst)
[t,n] = GETTEMPDENSITYEST(V,I,...,instrumentParams)
[t,n] = GETTEMPDENSITYEST(V,I,...,name,value)

## Description
[t,n] = GETTEMPDENSITYEST(V,I) returns a scaler temperature, t, and scaler density, n, estimation for a given IV curve. V and I must be double arrays of the lame length.
<br>
[t,n] = GETTEMPDENSITYEST(V,I,tempEst,densityEst) bases temperature and density estimation off of an initial guess tempEst, and densityEst.

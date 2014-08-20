## Additional features
1. Adding a new function for better pit removal - see http://tools.crwr.utexas.edu/OptimizedPitRemoval/CRWR%20Tools%20Optimized%20Pit%20Removal.html.  This is a serial algorithm that would be good to have in parallel as part of TauDEM.
1. Add capability to work with geographic coordinates.  Requires changing internal work with grid cell sizes dx and dy to convert from latitude and longitude to distances assuming an appropriate spheroid for the earth in all computations that use dx and dy. 

## Improving efficiency
1. Improving the efficiency of the share function that swaps rows.  Yan Liu has identified an inefficiency in this that needs improving.
1. Improving the efficiency of some of the functions.  Streamnet.  D8flowdir, Dinfflowdir are slow functions that need work.
1. Changing partitioning to use tiles rather than stripes.  This would reduce the quantity of data to be exchanged across borders

## Enhancing generality
1. Change IO to use GDAL

If you would like to add to this list or comment on priorities, please make suggestions using an issue.  Also if you are working on one of these, announcing this to the project will facilitate coordination.


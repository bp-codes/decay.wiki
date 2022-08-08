# Decay

This class is written in Python and solves a modified version of the Bateman equation.  Decay data is built in to the code and the source of this data is the JEFF33-rdd_all.asc file:

******************************************************************
**             JEFF-3.3 Radioactive Decay Data File             ** 
**          Compiled for the NEA Data Bank - NOV 2017           ** 
**             Original data taken from:  ENSDF                 ** 
******************************************************************  

The equation has been extended to solve the following:

* activity of a chain of isotopes decaying from parent to daughter
* branching to multiple daughter isotopes
* an external source term for any isotope in the decay chain

It can be used to compute the activity of all isotopes at a specific time, or over a range of times.  All decay and branching data is stored in the isotopes.pz (or isotopes.p) file. 








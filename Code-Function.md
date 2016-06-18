The source code for BEM2d2.f90 with all of its external modules
in the SRC directory.   This code is a two-dimensional  version
of the three-dimensional BEM code based on SOUSSA (Luigi Morino, 1975).  
It currently has some extra stuff laying around in it that 
is only used in the three-dimensional version.  

It only works for incompressible flow at this point.  The 
effects of compressibility may seem to be included in the source
code, but note that what is included is the compressibility effect
on the three-dimensional  Green's functions and even then it is 
not quite right in this version of the code.  For incompressible
flow, the far-field can be determined from Curle's equation. Information
concerning this can be found in the paper aiaa01.ps also in this
DOC directory.

This code was developed by Trevor Wood as a tangent to his Ph.D.
research (which was the development and use of the 3D version). 
The development was funded by the Navy, Boeing, and NSERC.

Sheryl Grace
Dept. of Aero. and Mech. Eng. 
Boston University

_______________________________________________________________

To use the BEM code follow these steps:

1) create the input file of interest.  Input info is
	found in the example input file.
	a) for a steady flow run, use BEM.1example.in
		as a guide.
	b) for a vortex passing a lifting airfoil  you 
		will need both BEM.1example.in and BEM.2example.in
	c) for a passing vortex, you will need Vort.****.in
		and if you want the vortex to follow a specific
		path (not evolve freely) you will need 
		Vort.****.mstream
	d) the input file needs to be named BEM.****.in
		to be used by the code

2) If you have a specific geometry you need to create that
	geometry.
	The file should look like 
		# of airfoil elements  (i.e. 2 if there is a flap)
		# of points on first airfoil element,  1
		points (x,y) from trailing edge around top
			then bottom with trailing edge 
			repeated at the end of thelist
		# of pointon the second airfoil element, 2
		points (x,y) from trailing edge around top
                        then bottom with trailing edge
                        repeated at the end of thelist
		etc.

3) Compile the code : in SRC type     make
	The code has been developed on an SGI machine using FORTAN 90.

	You can look at the make file, some of its functionality
	has been commented out.  It is set up to optimize
	the program. For debugging, turn the deb option on 
	and the rel option off.

	The executable will be put into the dat directory under
	the SRC directory.  

	The suggestion is to move the executable file BEM2d2_rel
	to the DISTRIBUTE/bin directory and have the DISTRIBUTE/bin 
	directory in your path.

4) Run the code by typing   BEM2d2_rel 1example
	where 1example stands for the ***** in BEM.****.in.


	The output is found in BEM_data.****.bin (and Vort_*****.m
		if a passing vortex is simulated).
	 It consists of :
%The BEM output structure  contains the following data:
%
%   t       time vector
%   c       airfoil chord length
%   l       airfoil panel lengths
%   n       outward normal vectors of airfoil panels
%   Xb      airfoil nodes           [xn,yn]
%   Xc      collocation points      [xc,yc]
%   Xw      wake nodes at t(end)    [xw,yw]
%   Pb      perturbation velocity potential, phi, at (Xc_i,t_j)
%   Pbn     phi at Xb using spline inter/extrapolation
%   Pw      potential jump of wake panels
%   phidot  time derivative of phi (using 2nd order forw/cent/back)
%   vt      tangential flow velocity at Xc
%   Cp      Coefficient of pressure
%   L       lift coefficient scaled by (rho U^2 c/2)
%   M       lift moment coef about +x_2 axis scaled by (rho U^2 c^2/2)
%
The Vort output simply contains the Xvort and Yvort locations of the
vortex as it follows along its trajectory.

5) You can view the output using Matlab.  The script BEM2d_readbin.m
	loads the airfoil data into matlab.  (The scripts were genereated
	using Matlab 5.3.1).

	The path that matlab uses must be set first to coincide
	with the directory MATFILES.  To do this , create a matlab
	directory in your home directory.  The create the file startup.m
	This file should inlucde a line such as :

		addpath /project/aeracous/sgrace/BEM/DISTRIBUTE/MATFILES


	Once you have your path setup , start matlab in the 
	directory where the BEM.***.bin files reside    and type
	    D = BEM2d_readbin('1example');
	This loads into D all of the information printed out from the
	code.  A list of the variables comes up.  To check the lift
	type D.L, etc. To plot the lift type plot(D.t, D.L).

	I have also included a "movie" file that shows the wake
	as it forms. The file wakevortmovie.m needs to be editted
	to load the case of interest.  Then type  wakevortmovie at
	the matlab prompt.     


6) If you would like to run the vortex past a lifting airfoil
	then you run BEM.1example.in to get the steady lift 
	condition with the starting vortex far away. Then run 
	BEM.2example.in in the same way. 

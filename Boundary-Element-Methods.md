Boundary Element Method refers to the numerical computational method in which linear partial differential equations are solved when they can be expressed in their boundary integral form. 

In aerodynamics, methods where the surface is discretized into smaller segments for analysis are known as a panel method. Developed in the early 1960's as a means to calculated high Reynolds numbers flows around complex bodies, the method uses a surface distribution of singularities. The choice of potential flow singularities, and variation of the strengths of these singularities is seemingly dependent on the problem being considered as combinations of singularities and differences in strength variation gives improvement in accuracy for certain problems. 

The boundary integral equation to the governing partial differential equation is the foundation for the numerical solution using panel methods. The 2D Unsteady Panel method code used here is based on the SOUSSA code developed by Morino. In this code, the airfoil is discretized into panels based on a linear or cosine spacing approach. The mid-point of each panel is selected as a collocation point. In panel methods, it is at this point that the discretized integral differential equation is applied. The figure below shows the discretized surface of an airfoil along with the mid-points selected as collocation points. Note that the collocation points are also known as control points. 

<p align="center">
<img src="https://github.com/dvillafranco/BEM_Airfoil/blob/master/wiki_images/airfoil_panel.png" width = "350" height = "160">
</p>

In the code being used, the singularities defined at the collocation points are made up of a combination of sources and doublets. Influence coefficients may be defined such that the influence of all the other sources and doublets at the other collocation points on a single collocation point can be written in matrix form. In the formation of these influence coefficients, the inherent non-penetration boundary condition is imposed. This essentially governs the fluid flow around the geometry in consideration. For the flow not to 'enter' the geometry, the normal component of the velocity of the flow at the surface must be zero. This allows the flow to only travel along the geometry and not through it. In the defined matrix, the strengths of the sources and doublets in this matrix are unknown. On the right hand side of the matrix, we can impose the known potential flows which occur around geometry. As shown below in matrix form, the column vector labeled 'm' refers to the unknown strengths of the singularities. 

<p align="center">
<img src="https://github.com/dvillafranco/BEM_Airfoil/blob/master/wiki_images/matrix_steady.png" width = "350" height = "160">
</p>

Once the above matrix is solved, the obtained solution is known as the steady state solution of the panel method code. It is now of interest to solve the unsteady problem. The problem being solved in the unsteady case is known as the blade vortex interaction problem. Details can be found [here](https://github.com/dvillafranco/BEM_Airfoil/blob/master/bladevortexinteraction)
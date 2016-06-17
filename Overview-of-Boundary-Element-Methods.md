Boundary Element Method refers to the numerical computational method in which linear partial differential equations are solved when they can be expressed in their boundary integral form. 

In aerodynamics, methods where the surface is discretized into smaller segments for analysis are known as a panel method. Developed in the early 1960's as a means to calculated high Reynolds numbers flows around complex bodies, the method uses a surface distribution of singularities. The choice of potential flow singularities, and variation of the strengths of these singularities is seemingly dependent on the problem being considered as combinations of singularities and differences in strength variation gives improvement in accuracy for certain problems. 

The boundary integral equation to the governing partial differential equation is the foundation for the numerical solution using panel methods. The 2D Unsteady Panel method code used here is based on the SOUSSA code developed by Morino. In this code, the airfoil is discretized into panels based on a linear or cosine spacing approach. The mid-point of each panel is selected as a collocation point. In panel methods, it is at this point that the discretized integral differential equation is applied. The figure below shows the discretized surface of an airfoil along with the mid-points selected as collocation points. Note that the collocation points are also known as control points. 

<p align="center">
<img src="https://github.com/dvillafranco/BEM_Airfoil/blob/master/wiki_images/airfoil_panel.png" width = "350" height = "200">
</p>
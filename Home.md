Consider a constant-area cylinder undergoing heat diffusion. The ends of the rod have constant temperatures. Energy balance on a differential element of the cylinder gives
    $$u''(x) = -\alpha^2 u(x) + u_a$$  (1)
where $u(x)$ represents the temperature of the cylinder as a function of $x$. Equation 1 is a homogeneous differential equation whose exact solution can be found as a boundary value problem. Assume the solution takes the form
    $$u(x) = C \sinh{(\alpha x)} + D \cosh{(\alpha x)}.$$  (2)
The boundary conditions for each case will be used to solve for the constants $C$ and $D$. Equation 2 represents the general solution for the equation. The file `FDM_exactsolutions.py` produces the graphs for the temperatures of these solutions, which are compared later to the FDM values.
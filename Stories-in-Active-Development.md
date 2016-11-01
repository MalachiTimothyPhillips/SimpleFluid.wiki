Current Stories for Development:

 - Explore higher order accurate solutions
  *  Crank Nicholson
  *  MacCormack Method

 - Documentation
  *  Create code docs for basic project (3 pts)
  *  Create docs for user subroutine section (3 pts)

 - Expression Manager
  *  Create user subroutine expression manager (7 pts)

 - Linear solver
  *  Extend linear wave equation to 2D case (2 pts)
  
 - Boundary Condition
  *  Create 2D boundary condition base class (2 pts)
  *  Create 1D/2D boundary condition from file (3 pts)

 - Initial Condition
  *  Create 2D init condition base class (2 pts)
  *  Create 1D/2D boundary condition from file (3 pts)

- Bugs/Fixes
  * Artificial viscosity term in linear wave solver (3 pts)


Recently fixed:
  *  Discovered bug in every solver - using previous step at time (n+1) rather than n (2 pts)
    - Could lead to numerical instability, need to either fix or do analysis

   *  Fix upwind/downwind shift issue in linear wave equation solver (1 pts)

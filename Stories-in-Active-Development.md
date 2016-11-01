Current Stories for Development:

 - Programming/Speedup:
  * Replace std::vector<std::vector<double>> with a type that isn't stupid (8 pts)
    *boost::multi_array should work nicely
  * Implement boost libraries in code

 - Explore higher order accurate solutions
  *  Crank Nicholson
  *  MacCormack Method

 - Maintainability
  *  Generalize 1D case to 2D, 3D, having no issue with swapping (8pts)
    * This is simple for 2D case, where 1D is just (x,0) of 2D case (like looking at traces)
    * Not very efficient, but more plastic. Need to consider this

 - Documentation
  *  Create code docs for basic project (3 pts)
  *  Create docs for user subroutine section (3 pts)

 - Expression Manager
  *  Create user subroutine expression manager (8 pts)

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
  *  Fix upwind/downwind shift issue in linear wave equation solver (1 pts)

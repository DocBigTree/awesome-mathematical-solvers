# Awesome Mathematical Solvers

**English** · [简体中文](README.zh-CN.md)

A curated catalog of open-source mathematical optimization and numerical computing software, organized by problem type. The catalog includes **210 solvers, tools, and AI research entries** plus **28 benchmark and verification resources**. Modeling interfaces, numerical libraries, and domain-specific applications are marked separately.

## Contents

- [Linear and Mixed-Integer Programming (LP / MIP)](#lp-mip)
- [Constraint Programming, Scheduling, and Vehicle Routing](#cp-routing)
- [SAT, MaxSAT, and SMT](#sat-smt)
- [Convex, Quadratic, and Conic Optimization (QP / SOCP / SDP)](#convex)
- [Nonlinear, Least-Squares, and Derivative-Free Optimization](#nonlinear)
- [Global Optimization and Mixed-Integer Nonlinear Programming (MINLP)](#global-minlp)
- [Multiobjective, Metaheuristic, and Bayesian Optimization](#metaheuristics)
- [Numerical Linear Algebra, Sparse Systems, and Eigenproblems](#linear-algebra)
- [Differential Equations, Finite Elements, and Multiphysics](#differential-equations)
- [Root Finding, FFTs, and High-Precision Numerics](#roots-transforms)
- [Specialized Optimization: Graphs, Stochastic Programming, Power, and Finance](#domain-specific)
- [Modeling Interfaces, Solver Bindings, and Differentiable Optimization](#modeling)
- [AI-generated-solver](#ai-generated-solver)
  - [Coding-agent-assisted solver development](#coding-agent-assisted)
- [Benchmarks and Verification](#benchmarks)
- [Scope and Maintenance](#scope)

## Where to start

| Problem | Tools to try first |
| --- | --- |
| Linear or mixed-integer programming | HiGHS or SCIP; for decomposition and column generation, see GCG |
| Integer scheduling, logic, and optional tasks | OR-Tools CP-SAT or Chuffed; for Boolean or bit-vector problems, see Kissat or Z3 |
| Convex QP, conic optimization, or SDP | OSQP, Clarabel, Hypatia, or SDPA |
| Continuous constrained NLP or nonlinear least squares | Ipopt or MadNLP for NLP; Ceres Solver for nonlinear least squares |
| Nonconvex MINLP where global bounds matter | SCIP, Couenne, or Alpine; check the formulation, termination status, and backend capabilities |
| Sparse linear systems or eigenproblems | SuiteSparse or Ginkgo for linear systems; SLEPc for eigenproblems |
| Parallel PDEs or time integration | MFEM, deal.II, or PETSc for spatial problems; SUNDIALS for time integration |
| AI-generated algorithms and reproduction | FunSearch bin packing, AlphaEvolve research artifacts, or OpenEvolve circle packing |

<a name="lp-mip"></a>
## Linear and Mixed-Integer Programming (LP / MIP)

- [CBC](https://github.com/coin-or/Cbc): COIN-OR branch-and-cut solver for MILP, commonly paired with CLP.
- [CLP](https://github.com/coin-or/Clp): COIN-OR continuous linear programming solver with simplex and other algorithms.
- [DIP](https://github.com/coin-or/Dip): COIN-OR framework for decomposition-based integer programming, including experiments in column generation and branch-and-price.
- [GCG](https://github.com/scipopt/gcg): General-purpose decomposition and column-generation framework built on SCIP for structured MIPs.
- [GLPK](https://www.gnu.org/software/glpk/): GNU LP and MIP toolkit with simplex, interior-point, and branch-and-cut methods.
- [HiGHS](https://github.com/ERGO-Code/HiGHS): Solver for sparse LPs, MILPs, and continuous convex QPs.
- [QSopt_ex](https://github.com/sharpbracket/qsopt-ex): Exact rational simplex LP solver with a C API and an LP/MPS command-line interface. This fork is `GPL-3.0-or-later`.
- [Delpi](https://github.com/TendTo/delpi): Rational LP framework with a certified user-set objective gap, built with modified QSopt_ex or SoPlex. Framework code is `Apache-2.0`; the modified QSopt_ex backend is separately GPL-licensed.
- [lp_solve](https://lpsolve.sourceforge.net/5.5/): Classic LP and integer programming solver with a C API and a command-line interface.
- [PaPILO](https://github.com/scipopt/papilo): Parallel presolver for reducing MIPs; not a standalone solver backend.
- [SCIP](https://github.com/scipopt/scip): Extensible constraint integer programming framework for MIP and mixed-integer nonlinear programming.
- [SoPlex](https://github.com/scipopt/soplex): Revised simplex LP solver with support for exact rational arithmetic.
- [Symphony](https://github.com/coin-or/SYMPHONY): Extensible COIN-OR branch-and-cut framework for MILP.
- [Tulip.jl](https://github.com/ds4dm/Tulip.jl): Pure Julia interior-point LP solver that supports multiple numerical precisions.

### GPU-capable linear programming solvers

- [cuPDLP-C](https://github.com/COPT-Public/cuPDLP-C): C implementation of first-order PDLP for LP, with CPU and optional CUDA builds. Project-owned code is `MIT`; [bundled components have separate terms](https://github.com/COPT-Public/cuPDLP-C/blob/main/THIRD_PARTY_NOTICES).
- [cuPDLPx](https://github.com/MIT-Lu-Lab/cuPDLPx): NVIDIA GPU LP solver based on restarted Halpern PDHG. `Apache-2.0`.
- [H-PDLP](https://github.com/MIT-Lu-Lab/H-PDLP): First-order NVIDIA GPU solver using a homogeneous self-dual LP embedding for primal and dual infeasibility detection. Integer inputs are solved as LP relaxations. `Apache-2.0`.
- [CoolPDLP.jl](https://github.com/JuliaDecisionFocusedLearning/CoolPDLP.jl): Julia LP solver with JuMP and CPU or multiple GPU backend targets via KernelAbstractions. `MIT`.
- [HPR-LP](https://github.com/PolyU-IOR/HPR-LP): Julia linear programming solver implementing the Halpern Peaceman–Rachford method for CPU and NVIDIA GPU. `MIT`.
- [MadIPM.jl](https://github.com/madsuite-org/MadIPM.jl): Julia primal–dual interior-point solver for LP and QP. The documented GPU workflow is for LP and uses NVIDIA cuDSS. `MIT`.

<a name="cp-routing"></a>
## Constraint Programming, Scheduling, and Vehicle Routing

- [Choco Solver](https://github.com/chocoteam/choco-solver): Java constraint programming engine with propagators, search strategies, and global constraints.
- [Chuffed](https://github.com/chuffed/chuffed): Constraint solver based on lazy clause generation, callable through FlatZinc.
- [Gecode](https://github.com/Gecode/gecode): C++ constraint programming toolkit and solver with customizable search.
- [JaCoP](https://github.com/radsz/jacop): Java solver for finite-domain constraint programming.
- [OR-Tools](https://github.com/google/or-tools): Suite with CP-SAT, vehicle routing, and graph algorithms. CP-SAT suits integer constraints and discrete scheduling.
- [PyVRP](https://github.com/PyVRP/PyVRP): Heuristic vehicle routing solver with support for capacity constraints and time windows.
- [Timefold Solver](https://github.com/TimefoldAI/timefold-solver): Java and Kotlin planning and scheduling engine that uses constraint scoring and search.
- [VROOM](https://github.com/VROOM-Project/vroom): Vehicle routing heuristics for time windows, pickups and deliveries, and heterogeneous fleets.

<a name="sat-smt"></a>
## SAT, MaxSAT, and SMT

- [Bitwuzla](https://github.com/bitwuzla/bitwuzla): SMT solver for bit-vectors, floating point, arrays, and uninterpreted functions.
- [CaDiCaL](https://github.com/arminbiere/cadical): CDCL SAT solver with a callable interface.
- [CryptoMiniSat](https://github.com/msoos/cryptominisat): SAT solver with extensions such as XOR constraints.
- [cvc5](https://github.com/cvc5/cvc5): General-purpose SMT solver supporting multiple theories, proofs, and model generation.
- [Kissat](https://github.com/arminbiere/kissat): High-performance Boolean satisfiability solver.
- [MiniSat](https://github.com/niklasso/minisat): Compact CDCL SAT solver often used as a reference in algorithm research.
- [Open-WBO](https://github.com/sat-group/open-wbo): MaxSAT solver supporting weighted and partial MaxSAT.
- [Z3](https://github.com/Z3Prover/z3): Microsoft SMT solver with support for several background theories and optimization extensions.

<a name="convex"></a>
## Convex, Quadratic, and Conic Optimization (QP / SOCP / SDP)

- [Clarabel](https://github.com/oxfordcontrol/Clarabel.rs): Rust interior-point conic solver that handles convex quadratic objectives directly.
- [COSMO.jl](https://github.com/oxfordcontrol/COSMO.jl): Julia operator-splitting conic solver for convex quadratic objectives and several cone types.
- [CSDP](https://github.com/coin-or/Csdp): COIN-OR semidefinite programming solver.
- [CVXOPT](https://github.com/cvxopt/cvxopt): Python convex optimization library with built-in LP, QP, and conic solvers.
- [DAQP](https://github.com/darnstrom/daqp): Active-set QP solver suited to embedded use.
- [ECOS](https://github.com/embotech/ecos): Interior-point second-order cone solver for embedded applications; check the license before integrating it into a product.
- [HPIPM](https://github.com/giaf/hpipm): High-performance interior-point methods for structured QP and QCQP problems in control.
- [Hypatia.jl](https://github.com/jump-dev/Hypatia.jl): Julia interior-point conic solver supporting several nonstandard convex cones.
- [OSQP](https://github.com/osqp/osqp): Operator-splitting solver for convex QPs, useful when repeatedly solving problems with a similar structure.
- [PIQP](https://github.com/PREDICT-EPFL/piqp): Proximal interior-point solver for dense and sparse convex QPs.
- [ProxQP](https://github.com/Simple-Robotics/proxsuite): Proximal solver for dense and sparse convex QPs.
- [qpOASES](https://github.com/coin-or/qpOASES): Online active-set QP solver commonly used in model predictive control.
- [SCS](https://github.com/cvxgrp/scs): Operator-splitting conic solver for convex problems where scale and solution accuracy must be balanced.
- [SDPA](https://sdpa.sourceforge.net/): Interior-point software for semidefinite programming, with several implementations.
- [SDPT3](https://github.com/sqlp/sdpt3): Semidefinite, second-order cone, and linear cone programming software for MATLAB or Octave.

<a name="nonlinear"></a>
## Nonlinear, Least-Squares, and Derivative-Free Optimization

- [Ceres Solver](https://github.com/ceres-solver/ceres-solver): C++ nonlinear least-squares library used for bundle adjustment, calibration, and parameter estimation.
- [dlib](https://github.com/davisking/dlib): C++ toolkit that includes numerical optimization methods such as BOBYQA.
- [Ipopt](https://github.com/coin-or/Ipopt): Interior-point solver for large continuous constrained NLPs; typically returns a local solution.
- [MadNLP.jl](https://github.com/madsuite-org/MadNLP.jl): Julia interior-point NLP solver that can use different linear algebra backends.
- [Manopt.jl](https://github.com/JuliaManifolds/Manopt.jl): Optimization on Riemannian manifolds, such as problems with orthogonal-matrix constraints.
- [NLopt](https://github.com/stevengj/nlopt): Library of local and global nonlinear optimization methods, with and without derivatives.
- [NOMAD](https://github.com/bbopt/nomad): Mesh adaptive direct search solver for black-box problems that may include constraints.
- [Optim.jl](https://github.com/JuliaNLSolvers/Optim.jl): Julia library for continuous numerical optimization, including unconstrained and some bound-constrained problems.
- [PRIMA](https://github.com/libprima/prima): Reference implementation of Powell's derivative-free methods, including COBYLA and BOBYQA.
- [Pymanopt](https://github.com/pymanopt/pymanopt): Python manifold optimization library that can be used with automatic differentiation.
- [Uno](https://github.com/cvanaret/Uno): Unified continuous NLP framework with interchangeable relaxation, globalization, and subproblem strategies.

<a name="global-minlp"></a>
## Global Optimization and Mixed-Integer Nonlinear Programming (MINLP)

- [Alpine.jl](https://github.com/lanl-ansi/Alpine.jl): Julia global optimization solver for polynomial problems and nonconvex MINLPs; relies on subproblem solvers.
- [Bonmin](https://github.com/coin-or/Bonmin): COIN-OR MINLP solver; global optimality guarantees do not extend to general nonconvex models.
- [Couenne](https://github.com/coin-or/Couenne): Uses convex relaxations and spatial branch-and-bound to solve nonconvex MINLPs.
- [EAGO.jl](https://github.com/PSORLab/EAGO.jl): Deterministic global optimization framework in Julia based on convex relaxations and branch-and-bound.
- [IBEX](https://github.com/ibex-team/ibex-lib): Interval computation library for nonlinear constraints, equations, and bounded global optimization.
- [Juniper.jl](https://github.com/lanl-ansi/Juniper.jl): Julia MINLP heuristic; does not provide a general certificate of global optimality.
- [Pajarito.jl](https://github.com/jump-dev/Pajarito.jl): Outer-approximation solver for mixed-integer convex conic optimization, using MIP and conic backends.
- [SHOT](https://github.com/coin-or/SHOT): MINLP solver using supporting hyperplanes and related strategies, particularly for convex MINLP; requires solver backends.

<a name="metaheuristics"></a>
## Multiobjective, Metaheuristic, and Bayesian Optimization

- [BoTorch](https://github.com/meta-pytorch/botorch): PyTorch-based Bayesian optimization library for expensive black-box evaluations.
- [CMA-ES (pycma)](https://github.com/CMA-ES/pycma): Python implementation of the covariance matrix adaptation evolution strategy.
- [DEAP](https://github.com/DEAP/deap): Python evolutionary computation library with genetic algorithms, genetic programming, and multiobjective methods.
- [jMetalPy](https://github.com/jMetal/jMetalPy): Python framework for multiobjective metaheuristics and experiments.
- [Nevergrad](https://github.com/facebookresearch/nevergrad): Gradient-free black-box optimization and benchmarking toolkit.
- [Optuna](https://github.com/optuna/optuna): Hyperparameter search and pruning framework, rather than a solver for explicitly modeled constraints.
- [pagmo2](https://github.com/esa/pagmo2): C++ platform for parallel global and multiobjective optimization, with an island model.
- [pymoo](https://github.com/the-dual-space/pymoo): Python multiobjective optimization framework with algorithms including NSGA-II and NSGA-III.

<a name="linear-algebra"></a>
## Numerical Linear Algebra, Sparse Systems, and Eigenproblems

- [AMGCL](https://github.com/ddemidov/amgcl): Lightweight C++ library for algebraic multigrid and iterative linear solvers.
- [AMGX](https://github.com/NVIDIA/AMGX): GPU sparse linear solvers and algebraic multigrid; check CUDA dependencies separately.
- [ARPACK-NG](https://github.com/opencollab/arpack-ng): Iterative methods for computing selected eigenvalues and eigenvectors of large matrices.
- [Eigen](https://gitlab.com/libeigen/eigen): C++ template library for dense and sparse linear algebra, including linear and eigenvalue solvers.
- [Elemental](https://github.com/elemental/Elemental): Distributed-memory routines for dense and sparse direct linear algebra and selected optimization problems.
- [Ginkgo](https://github.com/ginkgo-project/ginkgo): CPU and GPU library for sparse iterative solvers, preconditioners, and linear algebra.
- [hypre](https://github.com/hypre-space/hypre): Parallel sparse linear solvers and preconditioners, including algebraic multigrid.
- [Krylov.jl](https://github.com/JuliaSmoothOptimizers/Krylov.jl): Julia Krylov methods for linear systems and least-squares problems.
- [LAPACK](https://github.com/Reference-LAPACK/lapack): Routines for dense and banded linear systems, least squares, eigendecomposition, and SVD.
- [LUSOL](https://github.com/nwh/lusol): Sparse LU factorization with support for factor updates.
- [MAGMA](https://github.com/icl-utk-edu/magma): High-performance numerical linear algebra for heterogeneous CPU and GPU systems.
- [MUMPS](https://mumps-solver.org/): Parallel multifrontal sparse direct solver.
- [OpenBLAS](https://github.com/OpenMathLib/OpenBLAS): Optimized BLAS implementation for basic matrix operations; not a standalone optimization solver.
- [PETSc](https://github.com/petsc/petsc): Parallel scientific computing toolkit for sparse linear systems, nonlinear equations, and time integration. This link is a GitHub mirror.
- [PyAMG](https://github.com/pyamg/pyamg): Python algebraic multigrid library for building and studying sparse-system preconditioners.
- [ScaLAPACK](https://github.com/Reference-ScaLAPACK/scalapack): Dense linear algebra routines for distributed-memory systems.
- [SLATE](https://github.com/icl-utk-edu/slate): Dense linear algebra library for distributed heterogeneous systems.
- [SLEPc](https://github.com/slepc/slepc): PETSc-based parallel library for eigenvalue problems, SVD, and related spectral problems. This link is a GitHub mirror.
- [SPRAL](https://github.com/ralna/spral): Library for sparse direct methods, scaling, and related linear algebra algorithms.
- [STRUMPACK](https://github.com/pghysels/STRUMPACK): Sparse direct solvers and preconditioning with structured compression.
- [SuiteSparse](https://github.com/DrTimothyAldenDavis/SuiteSparse): Collection of sparse direct solvers and matrix algorithms, including CHOLMOD and UMFPACK. Check each component's license.
- [SuperLU_DIST](https://github.com/xiaoyeli/superlu_dist): Distributed sparse LU factorization and linear system solver.
- [Trilinos](https://github.com/trilinos/Trilinos): Scientific computing components for Krylov methods, direct solvers, multigrid, and nonlinear problems.

#### Solver selection and dispatch

- [NeuralLinearSolve.jl](https://github.com/SciML/NeuralLinearSolve.jl): Julia selector that predicts a solver label from a sparse matrix's pattern: UMFPACK, KLU, or MKL Pardiso. The package is `MIT`; the solvers have separate licenses.
- [SmartSolve.jl](https://github.com/Smart-Solve-AI/SmartSolve.jl): Julia toolbox that benchmarks candidate numerical methods and generates dispatch rules from matrix features and measured speed–accuracy trade-offs. `MIT`.

<a name="differential-equations"></a>
## Differential Equations, Finite Elements, and Multiphysics

- [AMReX](https://github.com/AMReX-Codes/amrex): Parallel framework for block-structured adaptive mesh refinement and PDE solvers.
- [Boost.Odeint](https://github.com/boostorg/odeint): C++ numerical ODE integration component supporting different containers and compute backends.
- [Cantera](https://github.com/Cantera/cantera): Open-source kinetics, thermodynamics, and transport library for calculations such as reactors and flames.
- [Clawpack](https://github.com/clawpack/clawpack): Wave-propagation algorithms for conservation laws and hyperbolic PDEs.
- [deal.II](https://github.com/dealii/dealii): C++ finite element library for discretizing and solving PDEs, with adaptive refinement.
- [Dedalus](https://github.com/DedalusProject/dedalus): Spectral framework for solving user-defined systems of PDEs.
- [DifferentialEquations.jl](https://github.com/SciML/DifferentialEquations.jl): Unified Julia interface to ODE, DAE, SDE, and other differential equation solvers.
- [Elmer](https://github.com/ElmerCSC/elmerfem): Multiphysics finite element solver for thermal, structural, fluid, and related problems.
- [FEniCSx / DOLFINx](https://github.com/FEniCS/dolfinx): Finite element environment with automated variational formulations and PETSc-based solving.
- [FiPy](https://github.com/usnistgov/fipy): NIST's Python framework for finite-volume PDE solving.
- [Firedrake](https://github.com/firedrakeproject/firedrake): Python system for automated finite element computation using PETSc and other backends.
- [FreeFEM](https://github.com/FreeFem/FreeFem-sources): PDE solver platform with a domain-specific language for finite element problems.
- [Gridap.jl](https://github.com/gridap/Gridap.jl): Julia finite element PDE library that expresses problems in weak form.
- [GSL](https://www.gnu.org/software/gsl/): GNU numerical library with routines for ODEs, quadrature, root finding, and minimization.
- [Kratos Multiphysics](https://github.com/KratosMultiphysics/Kratos): Numerical simulation framework for structural, fluid, and coupled multiphysics problems.
- [libMesh](https://github.com/libMesh/libmesh): Parallel finite element library for unstructured meshes and adaptive solution.
- [MFEM](https://github.com/mfem/mfem): High-order finite element library that can be combined with parallel solvers for PDEs.
- [MOOSE](https://github.com/idaholab/moose): Scalable parallel finite element framework for multiphysics, built on libMesh and PETSc.
- [Nek5000](https://github.com/Nek5000/Nek5000): Spectral element fluid solver for large high-order simulations.
- [NGSolve](https://github.com/NGSolve/ngsolve): High-order finite element and multiphysics solver library.
- [OpenFOAM](https://github.com/OpenFOAM/OpenFOAM-dev): OpenFOAM Foundation development repository for its open CFD toolbox and solvers.
- [OrdinaryDiffEq.jl](https://github.com/SciML/OrdinaryDiffEq.jl): Julia ODE integration algorithms for stiff and nonstiff problems.
- [Palabos](https://gitlab.com/unigespc/palabos): Lattice Boltzmann library for fluid simulation.
- [SciPy](https://github.com/scipy/scipy): Python numerical library with optimization, integration, and sparse linear system solvers.
- [SU2](https://github.com/su2code/SU2): Toolkit for CFD, multiphysics, and adjoint-based design optimization.
- [SUNDIALS](https://github.com/LLNL/sundials): Solver suite for ODEs, DAEs, sensitivity analysis, and nonlinear equations.

<a name="roots-transforms"></a>
## Root Finding, FFTs, and High-Precision Numerics

- [FFTW](https://github.com/FFTW/fftw3): Fast Fourier transform library for different sizes and real or complex data.
- [FINUFFT](https://github.com/flatironinstitute/finufft): Nonuniform fast Fourier transforms with multiple modes and accelerated implementations.
- [FLINT](https://github.com/flintlib/flint): Number theory and computer algebra library with integer, polynomial, and Arb arbitrary-precision ball arithmetic.
- [IntervalArithmetic.jl](https://github.com/JuliaIntervals/IntervalArithmetic.jl): Julia interval arithmetic library for rigorous error bounds and verified computation.
- [MPFR](https://www.mpfr.org/): Correctly rounded arbitrary-precision floating-point library, useful for numerical verification.
- [mpmath](https://github.com/mpmath/mpmath): Pure Python arbitrary-precision library with root finding, integration, and ODE routines.
- [NLsolve.jl](https://github.com/JuliaNLSolvers/NLsolve.jl): Julia solver for nonlinear systems, including Newton-type methods.
- [NonlinearSolve.jl](https://github.com/SciML/NonlinearSolve.jl): Julia tools for nonlinear systems and nonlinear least squares.
- [SageMath](https://github.com/sagemath/sage): Open-source mathematics system combining symbolic and numerical computation through multiple backends.
- [SymPy](https://github.com/sympy/sympy): Symbolic mathematics system with algebraic equation solving and arbitrary-precision numerical interfaces.

<a name="domain-specific"></a>
## Specialized Optimization: Graphs, Stochastic Programming, Power, and Finance

- [KaHIP](https://github.com/KaHIP/KaHIP): Graph partitioning algorithms and their practical implementations.
- [LEMON](https://lemon.cs.elte.hu/trac/lemon): C++ graph optimization library including flow, matching, and shortest-path algorithms.
- [mpi-sppy](https://github.com/Pyomo/mpi-sppy): MPI-parallel scenario-based stochastic programming, using Pyomo and solver backends.
- [NetworkX](https://github.com/networkx/networkx): Python graph algorithms, useful for cross-checking small and medium flow, matching, and path instances.
- [Pandapower](https://github.com/e2nIEE/pandapower): Power-system modeling and analysis for power flow, optimal power flow, and short circuits.
- [PIPS-IPM++](https://github.com/NCKempke/PIPS-IPMpp): Parallel interior-point project for large structured linear programs.
- [PowerModels.jl](https://github.com/lanl-ansi/PowerModels.jl): Power flow and optimal power flow modeling tools for comparing network formulations.
- [PyPortfolioOpt](https://github.com/PyPortfolio/PyPortfolioOpt): Portfolio optimization modeling and algorithms that use backends such as CVXPY.
- [PyPSA](https://github.com/PyPSA/PyPSA): Power and energy system optimization framework using external LP and MIP solvers.
- [SCIP-SDP](https://github.com/scipopt/SCIP-SDP): SCIP extension for mixed-integer semidefinite programming; requires an SDP backend.
- [SDDP.jl](https://github.com/odow/SDDP.jl): Stochastic dual dynamic programming for multistage stochastic optimization; uses subproblem solvers.
- [Egret](https://github.com/grid-parity-exchange/Egret): Python/Pyomo power-system modeling framework with unit commitment formulations. Uses external solvers; the open-source-only unit commitment tests mostly cover LP relaxations. `BSD-3-Clause`.
- [GOC3Benchmark.jl](https://github.com/lanl-ansi/GOC3Benchmark.jl): Julia reference implementation for ARPA-E GO Challenge 3 AC unit commitment. Separates commitment, AC optimal power flow, and reserve allocation. The CLI defaults to Gurobi for commitment and documents a HiGHS option. `BSD-3-Clause`.
- [GTOpt](https://github.com/gtopt-community/gtopt): C++ power-system optimization framework for capacity expansion, unit commitment, dispatch, and hydrothermal SDDP. Uses solver plugins such as HiGHS and CBC/CLP. A [Claude Opus 5.5-coauthored change](https://github.com/gtopt-community/gtopt/commit/9504ef7ff17ca95696e879487221e8fb9a38c38e) adds opt-in battery reserve constraints for power headroom and energy sufficiency. [Core licensing](https://github.com/gtopt-community/gtopt/blob/v1.3.0/LICENSING.md): `AGPL-3.0-or-later` with a solver-plugin exception, or commercial.
- [UnitCommitment.jl](https://github.com/ANL-CEEESA/UnitCommitment.jl): Modeling and algorithm framework for unit commitment and SCUC, with multiple optional optimization backends. Includes an independent solution validator; [v0.4.3](https://github.com/ANL-CEEESA/UnitCommitment.jl/releases/tag/v0.4.3) fixes scenario-level load curtailment in the demand-balance check.

### Cutting Stock and Packing

- [ColumnGenerationSolver](https://github.com/fontanf/columngenerationsolver): C++ column-generation and branch-and-price framework with HiGHS or CLP backends and a bounded-knapsack pricing example for cutting stock. Used by [PackingSolver](https://github.com/fontanf/packingsolver/blob/master/extern/CMakeLists.txt). `MIT`.
- [PackingSolver](https://github.com/fontanf/packingsolver): C++ toolkit for 1D stock cutting and variable-size packing with leftovers, as well as 2D guillotine, irregular and 3D packing. CLI and Python interfaces. `MIT`. [1D documentation](https://fontanf.github.io/packingsolver/onedimensional.html)
- [0xdoublesharp/bin-packing](https://github.com/0xdoublesharp/bin-packing): Rust cutting-stock and packing library with Node.js and WebAssembly bindings. The 1D model includes multiple stock sizes, inventory caps, kerf and trim. `MIT`. [Certificate-checking scope in v0.6.2](https://github.com/0xdoublesharp/bin-packing/releases/tag/v0.6.2)
- [Kerf](https://github.com/TxsharDev/Kerf): 1D cutting-stock application with physical remnant inventory and plan provenance. It solves an integer master over generated columns with SciPy/HiGHS, checks feasibility, and can fall back to a greedy plan. Its covering model permits overproduction. `MIT`.

<a name="modeling"></a>
## Modeling Interfaces, Solver Bindings, and Differentiable Optimization

- [CasADi](https://github.com/casadi/casadi): Automatic differentiation and dynamic optimization modeling, with plugins for NLP and other solvers.
- [CVXPY](https://github.com/cvxpy/cvxpy): Python convex optimization modeling language; model support, performance, and licensing depend on the backend.
- [CVXPYlayers](https://github.com/cvxpy/cvxpylayers): Differentiable convex optimization layers for machine learning frameworks; check backends and differentiation methods separately.
- [CVXR](https://github.com/cvxgrp/CVXR): R modeling interface for disciplined convex optimization.
- [diffcp](https://github.com/cvxgrp/diffcp): Implicit differentiation of the solution map of a convex cone program.
- [JuMP](https://github.com/jump-dev/JuMP.jl): Julia mathematical optimization modeling language that connects to solvers through MathOptInterface.
- [Linopy](https://github.com/PyPSA/linopy): Builds LP, MIP, and related models with labeled multidimensional arrays.
- [MathOptInterface.jl](https://github.com/jump-dev/MathOptInterface.jl): Julia model and solver abstraction used by modeling layers such as JuMP.
- [MIPLearn](https://github.com/ANL-CEEESA/MIPLearn): Learning-augmented MIP framework that uses solved instances to propose warm starts, variable assignments, and constraints for existing solvers. [Callback support](https://anl-ceeesa.github.io/MIPLearn/0.4/tutorials/cuts-gurobipy/) depends on the backend. [Modified BSD license](https://github.com/ANL-CEEESA/MIPLearn/blob/dev/LICENSE).
- [MiniZinc Python](https://github.com/MiniZinc/minizinc-python): Python interface to the MiniZinc toolchain; it does not supply a solver engine.
- [MiniZinc](https://github.com/MiniZinc/libminizinc): Constraint modeling compiler and toolchain that calls backends through interfaces such as FlatZinc.
- [Optimization.jl](https://github.com/SciML/Optimization.jl): Unified Julia optimization interface, with algorithms provided by the selected backend.
- [PuLP](https://github.com/coin-or/pulp): Python modeling layer for LP and MILP that can call several standalone solvers.
- [Pyomo](https://github.com/Pyomo/pyomo): Python algebraic modeling framework for linear, integer, and nonlinear models; typically requires an external solver.
- [PySAT](https://github.com/pysathq/pysat): Python SAT modeling and solver interface with several backends and cardinality encodings; check each backend's license.
- [PySCIPOpt](https://github.com/scipopt/PySCIPOpt): Python interface to SCIP, with support for modeling and custom solver plugins.
- [QuadraticModels.jl](https://github.com/JuliaSmoothOptimizers/QuadraticModels.jl): Julia quadratic model data structures and interfaces for solver development and algorithm research.
- [ZIMPL](https://github.com/scipopt/zimpl): Translates algebraic model descriptions into formats that solvers can consume.

<a name="ai-generated-solver"></a>
## AI-generated-solver

This section distinguishes **published generated algorithms** from **frameworks that generate algorithms**. A specialized heuristic is not a general-purpose solver, and a reproducible result is not necessarily a proof of optimality.

### Published Generated Algorithms and Evaluation Artifacts

- [Autoresearch Sudoku](https://github.com/Rkcr7/autoresearch-sudoku): MIT-licensed Rust solver for 9×9 Sudoku that the maintainer credits Claude Code with generating and iteratively tuning. The project publishes the solver and benchmark harness; some reported benchmark sets also supplied tuning feedback. [Tuning protocol](https://github.com/Rkcr7/autoresearch-sudoku/blob/main/src/program.md)
- [FunSearch · Bin Packing](https://github.com/google-deepmind/funsearch/tree/main/bin_packing): Publishes discovered heuristics for one-dimensional online bin packing and evaluation code for reproduction. Results depend on the instance distribution; check upstream terms for code and other materials separately.
- [AlphaEvolve · Maths](https://github.com/google-deepmind/alphaevolve/tree/main/maths): Publishes initial programs, discovered results, and verification code for specific mathematical problems. These are research artifacts, not a general-purpose solver.
- [OpenEvolve · Circle Packing](https://github.com/algorithmicsuperintelligence/openevolve/blob/main/examples/circle_packing/best_program.py): Publishes an evolved candidate program for packing 26 circles, with an evaluator in the same directory. This catalog does not endorse a ranking or claim reproduction.

### Algorithm Generation Frameworks

- [FOMTools](https://github.com/stellatogrp/fomtools): Framework for generating specialized first-order LP and convex QP solvers. The paper reports Claude Opus 5.5 writing and tuning C, OpenMP, and CUDA implementations checked against fixed numerical references. The package is `Apache-2.0`; the companion archive's license is not established here. [Paper](https://arxiv.org/html/2610.26743v2#S5.SS2) · [Generated outputs](https://github.com/stellatogrp/fomtools_experiments/releases/tag/v0.1.0)

- [Evolution of Heuristics (EoH)](https://github.com/FeiLiu36/EoH): Uses LLMs to generate and evolve heuristics iteratively, with combinatorial optimization examples and evaluation workflows.
- [ReEvo](https://github.com/ai4co/reevo): Reflective evolutionary hyper-heuristic framework that generates heuristics for specified combinatorial optimization problems.
- [OpenEvolve](https://github.com/algorithmicsuperintelligence/openevolve): Open-source evolutionary code search framework with algorithm discovery examples; models and API access may have separate requirements.
- [LLM4AD](https://github.com/Optima-CityU/LLM4AD): Research framework for LLM-based algorithm design with tasks, methods, and evaluation interfaces.
- [HeurAgenix](https://github.com/microsoft/HeurAgenix): Research framework for using LLMs to generate, improve, and select combinatorial optimization heuristics.

<a name="coding-agent-assisted"></a>
### Coding-agent-assisted solver development

Entries need an explicit maintainer disclosure, release note, or co-authored implementation record. Evidence is limited to the disclosed contribution and does not establish algorithmic originality, performance, or independent reproduction. An MCP interface, agent skill, or `CLAUDE.md` alone does not qualify.

#### LP / MIP and constraint solvers

- [popso](https://github.com/gozwei/popso): From-scratch C++20 LP/MILP and convex quadratic/conic solver with Python bindings. The maintainer reports extensive coding-agent use; the [v0.15.2 core solver commit](https://github.com/gozwei/popso/commit/dd040968d749354e8654a8b2fb001da62e76abc0) credits Claude Opus 5.5. The [release notes](https://github.com/gozwei/popso/releases/tag/v0.15.2) list remaining numerical issues on large-magnitude models. `Apache-2.0`.
- [mipx](https://github.com/spoorendonk/mipx): The maintainer reports building this C++ branch-and-cut MIP solver from scratch with Claude Code. Python bindings are available; the project is still under development. `MIT`. [Development evidence](https://github.com/spoorendonk/mipx#mipx)
- [Crestline](https://github.com/asross/crestline): The maintainer reports that Claude Opus 5.5 programmed this solver with limited guidance. It ports substantial parts of HiGHS to Rust and adds graph-based large-neighborhood search; it is not a clean-sheet implementation. `MIT`. [Development evidence](https://github.com/asross/crestline#crestline)
- [clp-mip-java](https://github.com/jacob-feldman/clp-mip-java): The author reports using OpenAI Codex to add Java branch-and-bound to clp-java. Node LP relaxations still use native COIN-OR CLP. `MIT`. [Development evidence](https://www.linkedin.com/pulse/how-llm-built-another-java-mip-solver-jacob-feldman-phd-0vcjc)
- [optimizam](https://github.com/hillegass/optimizam): Pure-Rust LP/MILP, constraint, and nonlinear solver. The public initial LP/MILP implementation commit credits Claude as a co-author. `MIT / Apache-2.0`. [Development evidence](https://github.com/hillegass/optimizam/commit/81059946c0fa5d071c24fa49e13b22b08382d8d7)
- [LP-IP-craft](https://github.com/dietmarwo/LP-IP-craft): Native Rust LP/MIP solver with Python bindings. A Claude-co-authored implementation commit covers root-node policy, integer presolve, and pricing. `MIT`. [Development evidence](https://github.com/dietmarwo/LP-IP-craft/commit/0374c622582c503b567e449966cd56d35a678929)

- [SolverForge](https://github.com/SolverForge/solverforge): Rust constraint planning engine that constructs and improves schedules and routes under time or step limits. The maintainers disclose using AI in development, without naming a specific agent. `Apache-2.0`. [Development disclosure](https://github.com/SolverForge/solverforge/blob/a610739fb/README.md#contributing)
- [Sundial](https://github.com/NMitchem/Sundial): Rust/WebGPU first-order LP solver. Two commits co-authored by Claude Fable 5 implement primal-weight balancing on the unscaled matrix-free path and GPU infeasibility/unboundedness detection with CPU-side certificate checks. `MIT OR Apache-2.0`. [Weighting commit](https://github.com/NMitchem/Sundial/commit/b63dd1389934481278d929f381137ae82279d99d) · [Detection commit](https://github.com/NMitchem/Sundial/commit/e61a0b3d7b00fe2f7abe639a7b2a448fb3f2dcd1)
- [shostako/cutting-stock](https://github.com/shostako/cutting-stock): Single-stock-length 1D cutting-stock application with exact demand. Uses HiGHS arc-flow to minimize stock count, then CP-SAT to minimize distinct patterns at that count, subject to pattern enumeration and solver limits. Claude Opus 4.8 co-authored the two-stage model integration; the optimization backends are existing solvers. `MIT`. [Implementation commit](https://github.com/shostako/cutting-stock/commit/9ab70f625059aa3a60c8d694d253af773487c0e5)

#### NLP / MINLP solvers

- [discopt](https://github.com/jkitchin/discopt): MINLP modeling and solving with a Rust core and Python interface, including spatial branch-and-bound. It can also call backends such as POUNCE and HiGHS. `EPL-2.0`. [Development evidence](https://kitchingroup.cheme.cmu.edu/posts/agentic-science/index.html)
- [POUNCE](https://github.com/jkitchin/pounce): Rust interior-point solver family that began as an Ipopt port and covers NLP, convex QP, and conic optimization. `EPL-2.0`. [Development evidence](https://kitchingroup.cheme.cmu.edu/posts/agentic-science/index.html)
- [ripopt](https://github.com/jkitchin/ripopt): Rust NLP interior-point solver the author reports creating with Claude Code. Deprecated upstream in favor of POUNCE. `EPL-2.0`. [Development evidence](https://www.linkedin.com/posts/john-kitchin-6b959038_ripoptmanuscriptripoptpdf-at-main-jkitchin-activity-7444363647134576640-Ku7k)
- [SQP-craft](https://github.com/dietmarwo/SQP-craft): Rust SQP solver with Python bindings. A Claude-co-authored change covers a curvature-backend experiment; some modes use QP backends such as Clarabel. `MIT`. [Development evidence](https://github.com/dietmarwo/SQP-craft/commit/8a0a4e0b6482b691ae4ae5e5bf9b3c845661b87f)

- [opt](https://github.com/SauersML/opt): Rust nonlinear optimization library with BFGS, Newton trust-region, and adaptive cubic regularization. A Claude-co-authored commit adds an objective-based negative-curvature check. `AGPL-3.0-or-later`. [Implementation commit](https://github.com/SauersML/opt/commit/4e00eaad0ca56955f86ed02a337f5573e8ef63d0)
- [arael](https://github.com/harakas/arael): Rust nonlinear least-squares framework with symbolic differentiation and Levenberg–Marquardt. A Claude-co-authored change updates the supernodal solve in the faer backend. `MIT`; optional backends have their own terms. [Backend commit](https://github.com/harakas/arael/commit/f4ed5b94b08679503505c96e695e6818cf98a461)
- [ipax](https://github.com/wahln/ipax): Python Array API primal–dual interior-point solver for large-scale constrained nonlinear optimization. A commit co-authored by Claude Fable 5.1 adds an opt-in matrix-free feasibility restoration method; the dense method remains the default at that revision. `Apache-2.0`. [Implementation commit](https://github.com/wahln/ipax/commit/957039897037c12063c5cfa310f4f3bddc94838d)

#### Conic solvers

- [ConicIP.jl](https://github.com/MPF-Optimization-Laboratory/ConicIP.jl): Pure-Julia interior-point solver for convex quadratic objectives with polyhedral, second-order, or semidefinite cone constraints. A commit credits Claude Code for changes including strict-interiority safeguards in the line search and symbolic factorization reuse in the reduced KKT solver. `MIT`. [Implementation commit](https://github.com/MPF-Optimization-Laboratory/ConicIP.jl/commit/c887d5d4824722343bf6163ca99396b676446c2f)

#### Numerical linear algebra: components for optimization

- [FERAL](https://github.com/jkitchin/feral): Rust sparse symmetric indefinite direct linear solver used by optimization methods such as interior-point algorithms. A Claude-co-authored commit changes solver assembly. `MIT`. [Development evidence](https://github.com/jkitchin/feral/commit/0d29668ff3054e7181c94ec483e4a8574faef516)
- [ruvnet/sublinear-time-solver](https://github.com/ruvnet/sublinear-time-solver): Rust/WASM sparse linear-system toolkit. A commit co-authored by the `claude-flow` identity switches the Rust Neumann path to sparse Jacobi iterations and reports the actual residual. Work on that path scales with iterations × nonzeros; the project name is not a general runtime guarantee. `MIT`. [Implementation commit](https://github.com/ruvnet/sublinear-time-solver/commit/500998b06277d185d5870f03cd39df91e20446df)

#### SMT feasibility solvers

- [Primo](https://github.com/primo-solver/primo): C++ solver for quantifier-free linear real arithmetic (QF-LRA), using CaDiCaL through IPASIR-UP. The authors report human-supervised clean-room development with Claude Code and OpenAI Codex. Primo-owned code: `MIT`. [Development paper](https://arxiv.org/html/2609.16706)
- [Xolver](https://github.com/fuqi-jia/Xolver): C++ SMT solver with exact rational and real-algebraic theory engines and a CaDiCaL-based core. The maintainers describe AI assistance with implementation, review, and testing; UNSAT evidence coverage is partial. `Apache-2.0`. [Development disclosure](https://github.com/fuqi-jia/Xolver/blob/b98e5e4bd1ab0895eb795fa2a0e65f9888e88bb1/README.md#L130)

#### Related projects: adapters and evaluation, not new solver kernels

- [optlens](https://github.com/jjd-lab/optlens): LP/MILP diagnostics for IISs, feasibility repairs, and what-if comparisons using existing solver backends. The initial diagnostic-engine commit credits Claude; this is not a new solver kernel. `Apache-2.0`. [Implementation commit](https://github.com/jjd-lab/optlens/commit/5589e21764936b15315d35d50305fe15b004a7f0)

- [JSR 331](https://github.com/OpenRulesSupport/jsr331): Java constraint and optimization modeling API. The 3.0.0 release notes credit Codex for work on solver adapters. Not a standalone solver kernel; check module and backend licenses. [Development evidence](https://jsr331.org/release-3-0-0-of-november-2026/)
- [optopt](https://github.com/berkorbay/optopt): Research harness for agent control and evaluation of existing MIP solvers such as HiGHS and SCIP. The project discloses agent assistance in experiment design and execution. Not a new solver. `MIT`. [Development evidence](https://github.com/berkorbay/optopt#optopt)

<a name="benchmarks"></a>
## Benchmarks and Verification

This section lists benchmarks and verification tools rather than solvers. Public datasets, checkers, and their dependencies may be subject to different terms.

- [CUTEst](https://github.com/ralna/CUTEst): Collection of continuous optimization problems with a common testing environment.
- [DIMACS Challenges](https://dimacs.rutgers.edu/programs/implementation-challenges): Benchmark challenges and datasets for graph algorithms and combinatorial optimization.
- [FLARE](https://github.com/henryrobbins/flare): Uses Lean to verify certain MILP reformulations; does not solve the models.
- [FrontierOR](https://github.com/Minw913/FrontierOR): Benchmark for algorithm generation, with problem statements, instances, and feasibility checking. Some reference implementations or tasks may rely on commercial backends. The [audited research dataset](https://huggingface.co/datasets/frontieror/FrontierOR/blob/main/LICENSE.md) declares CC BY 4.0; [separate competition terms](https://frontieror-challenge.com/terms) apply to contest portal materials.
- [DCP-Bench Open v0.3.0](https://github.com/DCP-Bench/DCP-Bench-Open/releases/tag/v0.3.0): Natural-language discrete modeling benchmark with instances and reference models. [DCP Rosetta](https://github.com/DCP-Bench/DCP-Rosetta/blob/main/evaluation/README.md#what-acceptance-means) checks candidate outputs against reference models within a budget; passing does not establish model equivalence. `Apache-2.0`.
- [CFDLLMBench V2](https://github.com/NLR-Theseus/cfdllmbench): Public benchmark for CFD numerics, Python PDE solver generation with reference-error and grid-convergence checks, and workflows using existing OpenFOAM solvers. `BSD-3-Clause`.
- [MiniZinc Challenge](https://www.minizinc.org/challenge/): Constraint solver competition with instances and historical results.
- [MINLPLib](https://www.minlplib.org/): Benchmark library for mixed-integer nonlinear programming.
- [Two-Stage Steel-Tube Cutting Stock (TSCSP)](https://github.com/Dao-IntegerProgramming/TSCSP/tree/36d91509e8f1bcef9ab3608ea674ec4864dedfd4): Flexible finished lengths in two-stage 1D cutting. The authors provide 1,280 instances, including 450 generated from steel-plant data, plus reported objectives and lower bounds. [Paper](https://doi.org/10.1016/j.ejor.2026.09.017). No data reuse license verified.
- [Industrial Steel-Coil Slitting Benchmark](https://zenodo.org/records/10123916): 12 instances for steel-coil slitting on heterogeneous lines, with author reference assignments, served order weights, and reusable remnants. Dataset: `CC BY 4.0`.
- [CutNesting Benchmarks](https://github.com/technodweep/cutnesting-benchmarks/tree/v1.0.1): Versioned 1D and 2D cutting datasets, including 1D kerf, finite-stock, and reusable-offcut cases. Includes validation scripts and [single-engine 1D reference results](https://github.com/technodweep/cutnesting-benchmarks/blob/403f9c4eaea7757d2ba6106e917d4d7657675c72/results/1d/v1.0.1/README.md). `CC BY 4.0` data, `MIT` code.
- [BPPLIB](https://github.com/mdelorme2/BPPLIB): 1D bin-packing and cutting-stock benchmarks, reference algorithms, and literature. The library declares `CC BY-NC-ND 4.0`; check the terms before redistributing data or using it commercially.
- [MIPLIB](https://miplib.zib.de/): Mixed-integer programming benchmark instances with known solutions or bounds.
- [MIPLIB 2017 Infeas](https://github.com/MIT-Lu-Lab/MIPLIB2017-Infeas): Derived infeasible and unbounded models. Use the [continuous LP release](https://github.com/MIT-Lu-Lab/MIPLIB2017-Infeas/releases/tag/v1.0) for LP comparisons, or the [release restoring integrality](https://github.com/MIT-Lu-Lab/MIPLIB2017-Infeas/releases/tag/v1.1) for mixed-integer work. Data terms vary by instance.
- [MIP Competition 2027 (MIPcc27)](https://github.com/mixedinteger/MIPcc27): Public sample MIPs and the official checker for small infeasible subsystems. The solution format supports integrality as an element and optional feasibility witnesses for checking irreducibility. `CC0 1.0`. A [benchmark infrastructure commit](https://github.com/mixedinteger/MIPcc27/commit/13c111bfb9b515e524291e40b5405d4e419e11b3) co-authored by Claude Sonnet 5.5 keys cached runs to the instance hash and container image ID.
- [Mittelmann Benchmarks](https://plato.asu.edu/bench.html): Independent optimization software benchmarks; compare versions, preprocessing, and hardware before drawing conclusions.
- [Netlib LP](https://netlib.org/lp/data/): Classic linear programming test collection.
- [OR-Library](https://people.brunel.ac.uk/~mastjjb/jeb/info.html): Classic operations research instances for problems such as packing, scheduling, and set partitioning.
- [PGLib-OPF](https://github.com/power-grid-lib/pglib-opf): Benchmark networks and instances for AC optimal power flow.
- [PGLib-UC](https://github.com/power-grid-lib/pglib-uc): Unit commitment benchmarks for checking models and solution quality.
- [QPLIB](https://qplib.zib.de/): Test collection for continuous and mixed-integer quadratic optimization.
- [SAT Competition](https://satcompetition.github.io/): SAT solver evaluation, benchmark instances, and historical results.
- [SMT-COMP](https://smt-comp.github.io/2026/results/): Independent SMT solver evaluation with results by logic and track, processed data, and [participant submissions and system descriptions](https://smt-comp.github.io/2026/participants/).
- [SDPLIB](https://github.com/vsdp/SDPLIB): Classic test instances for semidefinite programming.
- [SuiteSparse Matrix Collection](https://sparse.tamu.edu/): Real-world sparse matrices for benchmarking sparse algorithms and linear system solvers.
- [TSPLIB](http://comopt.ifi.uni-heidelberg.de/software/TSPLIB95/): Instances for the traveling salesperson problem and related combinatorial problems.
- [VIPR](https://github.com/scipopt/vipr): Checks MILP certificates in exact rational arithmetic; can be used with SCIP's exact mode. CakeML also provides [cake_vipr](https://github.com/CakeML/cakeml/tree/master/examples/vipr), a formally verified VIPR proof checker (`BSD-3-Clause`).
- [pb-catcher](https://github.com/leansolving/pb-catcher) (formerly PBLean): Lean 4 checker for elaborated VeriPB pseudo-Boolean certificates. Produces theorems about OPB inputs; native checking trusts the Lean compiler. `Apache-2.0`.

<a name="scope"></a>
## Scope and Maintenance

**Inclusion.** Link to official source code or an upstream project page. Proprietary commercial solvers, free trials of closed software, and papers without open code are not included as open-source solvers. Check the terms for runtimes, optional backends, model weights, and benchmark data separately.

**Reproducibility.** Record the release or commit, input hash, hardware, thread count, random seed, tolerances, and time limit. Verify feasibility independently before comparing time to first feasible solution, objective, bound, and final gap. Historical leaderboards from different hardware or preprocessing settings are not matched experiments.

**Maintenance.** Add entries with a project name, upstream source link, problem type, and main limitations. Avoid listing multiple bindings for one project unless a binding has a distinct use. This catalog does not rank performance or claim that every project was installed and run.

The structure draws on the [Awesome maintenance guide](https://github.com/sindresorhus/awesome/blob/main/awesome.md), [Awesome Optimization](https://github.com/ebrahimpichka/awesome-optimization), [Awesome Scientific Computing](https://github.com/nschloe/awesome-scientific-computing), and [Awesome Open Source Solvers](https://github.com/shvyac/awesome-open-source-solvers). The [JuMP solver table](https://jump.dev/JuMP.jl/stable/installation/) and the [AMPL open-source solver directory](https://ampl.com/products/solvers/open-source-solvers/) are useful for discovering backends, not for ranking this catalog.

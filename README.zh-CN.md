# Awesome Mathematical Solvers

**简体中文** · [English](README.md)

按问题类型整理的开源数学优化与数值计算目录。目前收录 **210 项求解器、工具和 AI 研究项目**，以及 **28 项基准和验证资源**。建模层、底层数值库和专用应用均单独标注。

## 目录

- [线性规划与混合整数规划（LP / MIP）](#lp-mip)
- [约束规划、排程与车辆路径](#cp-routing)
- [SAT、MaxSAT 与 SMT](#sat-smt)
- [凸优化、二次规划与锥规划（QP / SOCP / SDP）](#convex)
- [非线性优化、最小二乘与无导数优化](#nonlinear)
- [全局优化与混合整数非线性规划（MINLP）](#global-minlp)
- [多目标、元启发式与贝叶斯优化](#metaheuristics)
- [数值线性代数、稀疏线性系统与特征值](#linear-algebra)
- [微分方程、有限元与多物理场](#differential-equations)
- [求根、FFT 与高精度数值计算](#roots-transforms)
- [专用优化：图、随机规划、电力与金融](#domain-specific)
- [建模接口、求解器绑定与可微优化](#modeling)
- [AI-generated-solver](#ai-generated-solver)
  - [Coding Agent 辅助开发的求解器](#coding-agent-assisted)
- [基准与验证](#benchmarks)
- [收录与维护](#scope)

## 快速选择

| 问题 | 可以先看 |
| --- | --- |
| 线性 / 混合整数规划 | HiGHS、SCIP；需要分解和列生成时看 GCG |
| 整数排程、逻辑与可选任务 | OR-Tools CP-SAT、Chuffed；布尔或位向量问题另看 Kissat、Z3 |
| 凸 QP / 锥规划 / 半定规划 | OSQP、Clarabel、Hypatia、SDPA |
| 连续约束 NLP / 非线性最小二乘 | Ipopt、MadNLP / Ceres Solver |
| 非凸 MINLP、需要探索全局界 | SCIP、Couenne、Alpine；先核实结构、终止状态和后端能力 |
| 稀疏线性系统 / 特征值 | SuiteSparse、Ginkgo / SLEPc |
| 并行 PDE、时间积分 | MFEM、deal.II、PETSc / SUNDIALS |
| AI 生成算法与复现 | FunSearch 的装箱算法、AlphaEvolve 发布工件、OpenEvolve 的圆堆积程序 |

<a name="lp-mip"></a>
## 线性规划与混合整数规划（LP / MIP）

- [CBC](https://github.com/coin-or/Cbc)：COIN-OR 的分支切割 MILP 求解器，常与 CLP 配合。
- [CLP](https://github.com/coin-or/Clp)：COIN-OR 的连续线性规划求解器，支持单纯形等算法。
- [DIP](https://github.com/coin-or/Dip)：COIN-OR 的分解型整数规划框架，可实验列生成和分支定价策略。
- [GCG](https://github.com/scipopt/gcg)：基于 SCIP 的通用分解和列生成框架，支持求解结构化 MIP。
- [GLPK](https://www.gnu.org/software/glpk/)：GNU 的 LP/MIP 工具包，含单纯形、内点与分支切割。
- [HiGHS](https://github.com/ERGO-Code/HiGHS)：稀疏 LP、MILP 与连续凸 QP；适合需要同一个求解器覆盖这些模型的项目。
- [QSopt_ex](https://github.com/sharpbracket/qsopt-ex)：精确有理数单纯形 LP 求解器，提供 C 接口和读取 LP/MPS 的命令行工具。此分支采用 `GPL-3.0-or-later`。
- [Delpi](https://github.com/TendTo/delpi)：有理数 LP 框架，可对用户设定的目标值间隙给出证明，构建时可选修改版 QSopt_ex 或 SoPlex。框架采用 `Apache-2.0`；修改版 QSopt_ex 后端另有 GPL 许可。
- [lp_solve](https://lpsolve.sourceforge.net/5.5/)：经典 LP 和整数规划求解器，提供 C API 与命令行。
- [PaPILO](https://github.com/scipopt/papilo)：并行整数规划预处理器，帮助缩减 MIP；不是独立求解后端。
- [SCIP](https://github.com/scipopt/scip)：可扩展的约束整数规划框架，支持 MIP 与混合整数非线性规划。
- [SoPlex](https://github.com/scipopt/soplex)：修正单纯形 LP 求解器，支持有理数精确求解。
- [Symphony](https://github.com/coin-or/SYMPHONY)：COIN-OR 的可扩展 MILP 分支切割框架。
- [Tulip.jl](https://github.com/ds4dm/Tulip.jl)：纯 Julia 的 LP 内点求解器，可使用不同数值精度。

### 面向 GPU 的线性规划求解器

- [cuPDLP-C](https://github.com/COPT-Public/cuPDLP-C)：一阶 PDLP 的 C 实现，用于线性规划，支持 CPU 和可选 CUDA 构建。自有代码采用 `MIT`；[随附组件的许可另计](https://github.com/COPT-Public/cuPDLP-C/blob/main/THIRD_PARTY_NOTICES)。
- [cuPDLPx](https://github.com/MIT-Lu-Lab/cuPDLPx)：用于 NVIDIA GPU 的线性规划求解器，采用带重启的 Halpern PDHG。 `Apache-2.0`。
- [H-PDLP](https://github.com/MIT-Lu-Lab/H-PDLP)：用于 NVIDIA GPU 的一阶 LP 求解器，借助齐次自对偶嵌入检测原始和对偶不可行；含整数变量的输入按 LP 松弛求解。 `Apache-2.0`。
- [CoolPDLP.jl](https://github.com/JuliaDecisionFocusedLearning/CoolPDLP.jl)：Julia 线性规划求解器，支持 JuMP，并通过 KernelAbstractions 支持 CPU 及多种 GPU 后端。 `MIT`。
- [HPR-LP](https://github.com/PolyU-IOR/HPR-LP)：Julia 线性规划求解器，在 CPU 和 NVIDIA GPU 上实现 Halpern–Peaceman–Rachford 方法。 `MIT`。
- [MadIPM.jl](https://github.com/madsuite-org/MadIPM.jl)：用于 LP 和 QP 的 Julia 原始–对偶内点求解器；文档给出的 GPU 工作流程面向 LP，使用 NVIDIA cuDSS。 `MIT`。

<a name="cp-routing"></a>
## 约束规划、排程与车辆路径

- [Choco Solver](https://github.com/chocoteam/choco-solver)：Java 约束规划引擎，包含传播器、搜索策略和全局约束。
- [Chuffed](https://github.com/chuffed/chuffed)：使用懒惰子句生成的约束规划求解器，可通过 FlatZinc 调用。
- [Gecode](https://github.com/Gecode/gecode)：C++ 约束规划工具包与求解引擎，支持自定义搜索策略。
- [JaCoP](https://github.com/radsz/jacop)：Java 有限域约束规划求解器。
- [OR-Tools](https://github.com/google/or-tools)：包含 CP-SAT、车辆路径和图算法。CP-SAT 适合整数约束与离散排程。
- [PyVRP](https://github.com/PyVRP/PyVRP)：面向车辆路径问题的启发式求解器，支持容量、时间窗等约束。
- [Timefold Solver](https://github.com/TimefoldAI/timefold-solver)：Java/Kotlin 排程与规划引擎，使用约束评分与搜索。
- [VROOM](https://github.com/VROOM-Project/vroom)：车辆路径启发式库，支持时间窗、取送货和异构车辆等场景。

<a name="sat-smt"></a>
## SAT、MaxSAT 与 SMT

- [Bitwuzla](https://github.com/bitwuzla/bitwuzla)：针对位向量、浮点数、数组和未解释函数的 SMT 求解器。
- [CaDiCaL](https://github.com/arminbiere/cadical)：带有可调用接口的 CDCL SAT 求解器。
- [CryptoMiniSat](https://github.com/msoos/cryptominisat)：支持 XOR 等扩展的 SAT 求解器。
- [cvc5](https://github.com/cvc5/cvc5)：通用 SMT 求解器，支持多种理论、证明与模型生成。
- [Kissat](https://github.com/arminbiere/kissat)：高性能布尔可满足性求解器。
- [MiniSat](https://github.com/niklasso/minisat)：小型 CDCL SAT 求解器，常作为算法研究参考。
- [Open-WBO](https://github.com/sat-group/open-wbo)：MaxSAT 求解器，支持加权和部分 MaxSAT。
- [Z3](https://github.com/Z3Prover/z3)：微软的 SMT 求解器，支持多种背景理论与优化扩展。

<a name="convex"></a>
## 凸优化、二次规划与锥规划（QP / SOCP / SDP）

- [Clarabel](https://github.com/oxfordcontrol/Clarabel.rs)：Rust 实现的内点锥规划求解器，可直接处理凸二次目标。
- [COSMO.jl](https://github.com/oxfordcontrol/COSMO.jl)：Julia 的算子分裂锥求解器，支持凸二次目标与多种锥。
- [CSDP](https://github.com/coin-or/Csdp)：COIN-OR 的半定规划求解器。
- [CVXOPT](https://github.com/cvxopt/cvxopt)：Python 凸优化库，提供 LP、QP、锥规划等内置求解功能。
- [DAQP](https://github.com/darnstrom/daqp)：适合嵌入式场景的主动集 QP 求解器。
- [ECOS](https://github.com/embotech/ecos)：面向嵌入式应用的内点二阶锥求解器；嵌入产品前应核对许可证。
- [HPIPM](https://github.com/giaf/hpipm)：面向高性能控制的结构化 QP 和 QCQP 内点方法实现。
- [Hypatia.jl](https://github.com/jump-dev/Hypatia.jl)：Julia 内点锥求解器，覆盖多种非标准凸锥。
- [OSQP](https://github.com/osqp/osqp)：基于算子分裂的凸二次规划求解器；适合重复求解结构相近的 QP。
- [PIQP](https://github.com/PREDICT-EPFL/piqp)：稠密与稀疏凸 QP 的近端内点方法实现。
- [ProxQP](https://github.com/Simple-Robotics/proxsuite)：支持稠密和稀疏形式的近端凸 QP 求解器。
- [qpOASES](https://github.com/coin-or/qpOASES)：在线主动集 QP 求解器，常用于模型预测控制。
- [SCS](https://github.com/cvxgrp/scs)：基于算子分裂的锥求解器，适合需要权衡精度与规模的凸优化问题。
- [SDPA](https://sdpa.sourceforge.net/)：半定规划（SDP）内点求解器及其多种实现。
- [SDPT3](https://github.com/sqlp/sdpt3)：用于 MATLAB/Octave 的半定、二阶锥与线性锥规划软件；运行环境另计。

<a name="nonlinear"></a>
## 非线性优化、最小二乘与无导数优化

- [Ceres Solver](https://github.com/ceres-solver/ceres-solver)：C++ 非线性最小二乘库，常用于束调整、标定与参数估计。
- [dlib](https://github.com/davisking/dlib)：C++ 工具包，含 BOBYQA 等数值优化方法。
- [Ipopt](https://github.com/coin-or/Ipopt)：面向大规模连续约束 NLP 的内点求解器，通常求局部解。
- [MadNLP.jl](https://github.com/madsuite-org/MadNLP.jl)：Julia 的非线性规划内点求解器，可搭配不同线性代数后端。
- [Manopt.jl](https://github.com/JuliaManifolds/Manopt.jl)：在黎曼流形上求解优化问题，例如正交矩阵约束。
- [NLopt](https://github.com/stevengj/nlopt)：集合多种局部与全局、梯度与无导数方法的非线性优化库。
- [NOMAD](https://github.com/bbopt/nomad)：面向黑箱、可含约束问题的网格自适应直接搜索求解器。
- [Optim.jl](https://github.com/JuliaNLSolvers/Optim.jl)：Julia 连续数值优化库，提供无约束和部分有界优化方法。
- [PRIMA](https://github.com/libprima/prima)：Powell 无导数优化算法的参考实现，包括 COBYLA、BOBYQA 等。
- [Pymanopt](https://github.com/pymanopt/pymanopt)：Python 流形优化库，可结合自动微分。
- [Uno](https://github.com/cvanaret/Uno)：用于连续非线性规划的统一算法框架，可组合松弛、全局化与子问题策略。

<a name="global-minlp"></a>
## 全局优化与混合整数非线性规划（MINLP）

- [Alpine.jl](https://github.com/lanl-ansi/Alpine.jl)：Julia 的多项式与非凸 MINLP 全局优化，实现依赖子问题求解后端。
- [Bonmin](https://github.com/coin-or/Bonmin)：COIN-OR 的混合整数非线性求解器；全局最优保证不能泛化到非凸模型。
- [Couenne](https://github.com/coin-or/Couenne)：用凸松弛和空间分支定界处理非凸 MINLP。
- [EAGO.jl](https://github.com/PSORLab/EAGO.jl)：Julia 的确定性全局优化框架，以凸松弛和分支定界为核心。
- [IBEX](https://github.com/ibex-team/ibex-lib)：区间计算库，支持非线性约束、方程以及有界全局优化。
- [Juniper.jl](https://github.com/lanl-ansi/Juniper.jl)：Julia 的启发式 MINLP 求解器；不应宣称提供全局最优证明。
- [Pajarito.jl](https://github.com/jump-dev/Pajarito.jl)：用外近似思路求解混合整数凸锥规划，依赖 MIP 和锥后端。
- [SHOT](https://github.com/coin-or/SHOT)：以支持超平面等策略求解 MINLP，尤其适合凸 MINLP；依赖后端。

<a name="metaheuristics"></a>
## 多目标、元启发式与贝叶斯优化

- [BoTorch](https://github.com/meta-pytorch/botorch)：基于 PyTorch 的贝叶斯优化库，适合高代价黑箱评估。
- [CMA-ES（pycma）](https://github.com/CMA-ES/pycma)：Python 协方差矩阵自适应演化策略实现。
- [DEAP](https://github.com/DEAP/deap)：Python 演化计算库，支持遗传算法、遗传编程和多目标方法。
- [jMetalPy](https://github.com/jMetal/jMetalPy)：Python 多目标元启发式与实验框架。
- [Nevergrad](https://github.com/facebookresearch/nevergrad)：无梯度黑箱优化与基准工具。
- [Optuna](https://github.com/optuna/optuna)：面向超参数的搜索与剪枝框架，不要求解已知显式约束模型。
- [pagmo2](https://github.com/esa/pagmo2)：C++ 并行全局和多目标优化平台，支持岛模型。
- [pymoo](https://github.com/the-dual-space/pymoo)：Python 多目标优化框架，含 NSGA-II、NSGA-III 等算法。

<a name="linear-algebra"></a>
## 数值线性代数、稀疏线性系统与特征值

- [AMGCL](https://github.com/ddemidov/amgcl)：轻量 C++ 代数多重网格和迭代求解库。
- [AMGX](https://github.com/NVIDIA/AMGX)：基于 GPU 的稀疏线性求解器与代数多重网格库；CUDA 依赖单独核查。
- [ARPACK-NG](https://github.com/opencollab/arpack-ng)：用迭代方法计算大规模矩阵的部分特征值及特征向量。
- [Eigen](https://gitlab.com/libeigen/eigen)：C++ 稠密与稀疏线性代数模板库，含线性方程组和特征值模块。
- [Elemental](https://github.com/elemental/Elemental)：分布式内存上的稠密与稀疏直接线性代数及部分优化例程。
- [Ginkgo](https://github.com/ginkgo-project/ginkgo)：面向 CPU/GPU 的稀疏迭代求解、预条件与线性代数库。
- [hypre](https://github.com/hypre-space/hypre)：并行稀疏线性求解器和预条件器，含代数多重网格。
- [Krylov.jl](https://github.com/JuliaSmoothOptimizers/Krylov.jl)：Julia 实现的 Krylov 迭代方法，覆盖线性系统和最小二乘。
- [LAPACK](https://github.com/Reference-LAPACK/lapack)：稠密与带状线性系统、最小二乘、特征值和奇异值分解的例程。
- [LUSOL](https://github.com/nwh/lusol)：稀疏 LU 分解，支持矩阵因子更新。
- [MAGMA](https://github.com/icl-utk-edu/magma)：面向异构 CPU/GPU 的高性能数值线性代数库。
- [MUMPS](https://mumps-solver.org/)：并行多波前稀疏直接求解器。
- [OpenBLAS](https://github.com/OpenMathLib/OpenBLAS)：优化的 BLAS 实现，提供基础矩阵运算；不是独立的优化求解器。
- [PETSc](https://github.com/petsc/petsc)：面向并行科学计算的稀疏线性、非线性及时间积分求解工具包；此链接为 GitHub 镜像。
- [PyAMG](https://github.com/pyamg/pyamg)：Python 代数多重网格，适合构建和研究稀疏系统预条件器。
- [ScaLAPACK](https://github.com/Reference-ScaLAPACK/scalapack)：分布式内存环境的稠密线性代数例程。
- [SLATE](https://github.com/icl-utk-edu/slate)：面向分布式异构架构的稠密线性代数库。
- [SLEPc](https://github.com/slepc/slepc)：基于 PETSc 的并行特征值、SVD 和相关谱问题求解库；此链接为 GitHub 镜像。
- [SPRAL](https://github.com/ralna/spral)：包含稀疏直接法、缩放和线性代数辅助算法的库。
- [STRUMPACK](https://github.com/pghysels/STRUMPACK)：支持结构化压缩的稀疏直接求解与预条件。
- [SuiteSparse](https://github.com/DrTimothyAldenDavis/SuiteSparse)：稀疏直接法与矩阵算法集合，包含 CHOLMOD、UMFPACK；许可证按组件核对。
- [SuperLU_DIST](https://github.com/xiaoyeli/superlu_dist)：分布式稀疏 LU 分解和线性系统求解。
- [Trilinos](https://github.com/trilinos/Trilinos)：科学计算组件集合，含 Krylov、直接法、多重网格及非线性求解。

#### 求解器选择与分派

- [NeuralLinearSolve.jl](https://github.com/SciML/NeuralLinearSolve.jl)：根据稀疏矩阵的结构预测建议使用的直接求解器，在 UMFPACK、KLU 和 MKL Pardiso 中选择。工具本身采用 `MIT`，求解器许可另计。
- [SmartSolve.jl](https://github.com/Smart-Solve-AI/SmartSolve.jl)：Julia 工具箱，对候选数值方法进行基准测试，再结合矩阵特征和实测的速度与精度权衡生成分派规则。 `MIT`。

<a name="differential-equations"></a>
## 微分方程、有限元与多物理场

- [AMReX](https://github.com/AMReX-Codes/amrex)：并行块结构自适应网格与 PDE 求解基础框架。
- [Boost.Odeint](https://github.com/boostorg/odeint)：C++ ODE 数值积分组件，支持不同容器和计算后端。
- [Cantera](https://github.com/Cantera/cantera)：化学动力学、热力学与传输的开源数值库，提供反应器和火焰计算。
- [Clawpack](https://github.com/clawpack/clawpack)：守恒律与双曲型 PDE 的波传播算法套件。
- [deal.II](https://github.com/dealii/dealii)：C++ 有限元库，用于离散化和求解 PDE，支持自适应加密。
- [Dedalus](https://github.com/DedalusProject/dedalus)：用谱方法求解所定义的偏微分方程组。
- [DifferentialEquations.jl](https://github.com/SciML/DifferentialEquations.jl)：Julia 微分方程统一入口，集成 ODE、DAE、SDE 等求解后端。
- [Elmer](https://github.com/ElmerCSC/elmerfem)：多物理场有限元求解器，覆盖热、结构、流体等。
- [FEniCSx / DOLFINx](https://github.com/FEniCS/dolfinx)：有限元计算环境，支持自动变分形式和 PETSc 求解。
- [FiPy](https://github.com/usnistgov/fipy)：NIST 的 Python 有限体积 PDE 求解框架。
- [Firedrake](https://github.com/firedrakeproject/firedrake)：面向自动化有限元计算的 Python 系统，使用 PETSc 等后端。
- [FreeFEM](https://github.com/FreeFem/FreeFem-sources)：以专用语言表达有限元问题的 PDE 求解平台。
- [Gridap.jl](https://github.com/gridap/Gridap.jl)：Julia 有限元 PDE 库，用弱形式表达问题。
- [GSL](https://www.gnu.org/software/gsl/)：GNU 数值库，含 ODE、数值积分、求根和最小化例程。
- [Kratos Multiphysics](https://github.com/KratosMultiphysics/Kratos)：多物理场数值模拟框架，涵盖结构、流体和耦合等应用。
- [libMesh](https://github.com/libMesh/libmesh)：面向非结构网格的并行有限元库，支持自适应求解。
- [MFEM](https://github.com/mfem/mfem)：高阶有限元库，可组合并行求解器处理 PDE。
- [MOOSE](https://github.com/idaholab/moose)：可扩展的并行多物理场有限元求解框架，基于 libMesh 和 PETSc。
- [Nek5000](https://github.com/Nek5000/Nek5000)：谱元法流体求解器，面向高阶大规模模拟。
- [NGSolve](https://github.com/NGSolve/ngsolve)：高阶有限元与多物理场求解库。
- [OpenFOAM](https://github.com/OpenFOAM/OpenFOAM-dev)：OpenFOAM Foundation 的开放 CFD 工具箱与求解器开发仓库。
- [OrdinaryDiffEq.jl](https://github.com/SciML/OrdinaryDiffEq.jl)：Julia 的 ODE 积分算法库，覆盖刚性与非刚性问题。
- [Palabos](https://gitlab.com/unigespc/palabos)：用格子 Boltzmann 方法求解流体问题。
- [SciPy](https://github.com/scipy/scipy)：Python 数值计算库，含优化、积分、稀疏线性系统等求解功能。
- [SU2](https://github.com/su2code/SU2)：CFD、多物理与伴随设计优化工具套件。
- [SUNDIALS](https://github.com/LLNL/sundials)：常微分方程、微分代数方程、灵敏度分析和非线性方程求解器套件。

<a name="roots-transforms"></a>
## 求根、FFT 与高精度数值计算

- [FFTW](https://github.com/FFTW/fftw3)：快速 Fourier 变换库，支持不同尺寸及实数与复数数据。
- [FINUFFT](https://github.com/flatironinstitute/finufft)：非均匀快速 Fourier 变换，支持多种配置和加速实现。
- [FLINT](https://github.com/flintlib/flint)：数论与计算代数库，含整数、多项式及 Arb 任意精度球算术。
- [IntervalArithmetic.jl](https://github.com/JuliaIntervals/IntervalArithmetic.jl)：Julia 区间算术库，可用于严格误差界与验证算法。
- [MPFR](https://www.mpfr.org/)：带正确舍入的任意精度浮点运算库，适合数值验证。
- [mpmath](https://github.com/mpmath/mpmath)：纯 Python 任意精度计算，支持求根、积分和常微分方程等。
- [NLsolve.jl](https://github.com/JuliaNLSolvers/NLsolve.jl)：Julia 的非线性方程组求解器；包含 Newton 等方法。
- [NonlinearSolve.jl](https://github.com/SciML/NonlinearSolve.jl)：Julia 的非线性方程组求根和非线性最小二乘工具。
- [SageMath](https://github.com/sagemath/sage)：整合符号和数值计算的开源数学系统；不同算法依赖各自后端。
- [SymPy](https://github.com/sympy/sympy)：符号计算系统，含代数方程求解与任意精度数值后端接口。

<a name="domain-specific"></a>
## 专用优化：图、随机规划、电力与金融

- [KaHIP](https://github.com/KaHIP/KaHIP)：多种图划分算法与工程实现。
- [LEMON](https://lemon.cs.elte.hu/trac/lemon)：C++ 图优化库，包含流、匹配和最短路等算法。
- [mpi-sppy](https://github.com/Pyomo/mpi-sppy)：以 MPI 并行求解基于情景的随机规划；依赖 Pyomo 与求解器。
- [NetworkX](https://github.com/networkx/networkx)：Python 图算法库，适合核对流、匹配和路径等问题的中小实例。
- [Pandapower](https://github.com/e2nIEE/pandapower)：电力系统建模与潮流、最优潮流、短路等计算。
- [PIPS-IPM++](https://github.com/NCKempke/PIPS-IPMpp)：面向结构化大规模 LP 的并行内点法项目。
- [PowerModels.jl](https://github.com/lanl-ansi/PowerModels.jl)：电网潮流与最优潮流建模工具，便于比较多种网络表述。
- [PyPortfolioOpt](https://github.com/PyPortfolio/PyPortfolioOpt)：投资组合优化建模与算法工具，依赖 CVXPY 等后端。
- [PyPSA](https://github.com/PyPSA/PyPSA)：电力与能源系统优化框架，使用独立 LP/MIP 后端。
- [SCIP-SDP](https://github.com/scipopt/SCIP-SDP)：基于 SCIP 的混合整数半定规划扩展，依赖 SDP 后端。
- [SDDP.jl](https://github.com/odow/SDDP.jl)：多阶段随机优化的随机对偶动态规划框架；依赖子问题后端。
- [Egret](https://github.com/grid-parity-exchange/Egret)：基于 Python/Pyomo 的电网优化建模框架，包括机组组合模型，调用外部求解器。仅使用开源求解器时，机组组合测试主要覆盖 LP 松弛。 `BSD-3-Clause`。
- [GOC3Benchmark.jl](https://github.com/lanl-ansi/GOC3Benchmark.jl)：ARPA-E GO Challenge 3 交流机组组合的 Julia 参考实现，分阶段处理机组组合、交流最优潮流和备用分配。命令行的机组组合阶段默认用 Gurobi，也提供 HiGHS 选项。 `BSD-3-Clause`。
- [GTOpt](https://github.com/gtopt-community/gtopt)：C++ 电力系统优化框架，支持容量扩展、机组组合、调度和水火电 SDDP，调用 HiGHS、CBC/CLP 等求解器插件。[Claude Opus 5.5 联署的提交](https://github.com/gtopt-community/gtopt/commit/9504ef7ff17ca95696e879487221e8fb9a38c38e) 为储能备用加入可选的功率裕度和能量充足性约束。[核心许可](https://github.com/gtopt-community/gtopt/blob/v1.3.0/LICENSING.md)：`AGPL-3.0-or-later`（附求解器插件例外），也提供商业许可。
- [UnitCommitment.jl](https://github.com/ANL-CEEESA/UnitCommitment.jl)：机组组合与 SCUC 建模及算法框架，支持对接不同优化求解器。内置独立的解验证器；[v0.4.3](https://github.com/ANL-CEEESA/UnitCommitment.jl/releases/tag/v0.4.3) 修复了供需平衡检查漏计场景级负荷削减的问题。

### 下料与装箱

- [ColumnGenerationSolver](https://github.com/fontanf/columngenerationsolver)：C++ 列生成与分支定价框架，可用 HiGHS 或 CLP 作为后端，提供以有界背包为定价子问题的下料示例，也是 [PackingSolver 的依赖](https://github.com/fontanf/packingsolver/blob/master/extern/CMakeLists.txt)。 `MIT`。
- [PackingSolver](https://github.com/fontanf/packingsolver)：C++ 工具，支持一维下料和考虑余料的多规格装箱，以及二维直切、不规则形状和三维装箱。提供命令行与 Python 接口。 `MIT`。 [一维模型文档](https://fontanf.github.io/packingsolver/onedimensional.html)
- [0xdoublesharp/bin-packing](https://github.com/0xdoublesharp/bin-packing)：Rust 下料与装箱库，提供 Node.js 和 WebAssembly 绑定。一维模型支持多种原料规格、库存上限、切缝损耗和修边。 `MIT`。 [v0.6.2 证书校验范围](https://github.com/0xdoublesharp/bin-packing/releases/tag/v0.6.2)
- [Kerf](https://github.com/TxsharDev/Kerf)：一维下料应用，管理实物余料库存并记录方案来源。用 SciPy/HiGHS 求解候选列构成的整数主问题，提供可行性检查和贪心回退。覆盖模型允许超产。 `MIT`。

<a name="modeling"></a>
## 建模接口、求解器绑定与可微优化

- [CasADi](https://github.com/casadi/casadi)：提供自动微分与动态优化建模，通过插件调用 NLP 等后端。
- [CVXPY](https://github.com/cvxpy/cvxpy)：Python 凸优化建模语言；可选求解后端决定支持的模型、速度和许可证。
- [CVXPYlayers](https://github.com/cvxpy/cvxpylayers)：可微凸优化层，面向机器学习框架；后端与求导实现另行核查。
- [CVXR](https://github.com/cvxgrp/CVXR)：R 的规则化凸优化建模接口。
- [diffcp](https://github.com/cvxgrp/diffcp)：对凸锥程序求解映射做隐式微分的工具。
- [JuMP](https://github.com/jump-dev/JuMP.jl)：Julia 数学优化建模语言，通过 MathOptInterface 接入求解后端。
- [Linopy](https://github.com/PyPSA/linopy)：使用带标签多维数组构造 LP、MIP 等模型。
- [MathOptInterface.jl](https://github.com/jump-dev/MathOptInterface.jl)：Julia 的底层模型与求解器抽象，承接 JuMP 等建模层。
- [MIPLearn](https://github.com/ANL-CEEESA/MIPLearn)：从已求解实例中学习热启动、变量赋值和约束建议的 MIP 框架，调用现有求解器。[回调支持](https://anl-ceeesa.github.io/MIPLearn/0.4/tutorials/cuts-gurobipy/)取决于后端。[修订版 BSD 许可](https://github.com/ANL-CEEESA/MIPLearn/blob/dev/LICENSE)。
- [MiniZinc Python](https://github.com/MiniZinc/minizinc-python)：Python 访问 MiniZinc 工具链的接口；不自带求解引擎。
- [MiniZinc](https://github.com/MiniZinc/libminizinc)：约束建模语言编译器和工具链，通过 FlatZinc 等接口调用后端。
- [Optimization.jl](https://github.com/SciML/Optimization.jl)：Julia 优化统一接口，具体求解算法由所选后端决定。
- [PuLP](https://github.com/coin-or/pulp)：Python LP/MILP 建模层，可调用多种独立求解器。
- [Pyomo](https://github.com/Pyomo/pyomo)：Python 代数建模框架，覆盖线性、整数与非线性模型；通常需要外部求解器。
- [PySAT](https://github.com/pysathq/pysat)：Python SAT 建模和调用工具，包含多种后端与基数编码；许可证按后端区分。
- [PySCIPOpt](https://github.com/scipopt/PySCIPOpt)：SCIP 的 Python 接口，支持建模和自定义求解插件。
- [QuadraticModels.jl](https://github.com/JuliaSmoothOptimizers/QuadraticModels.jl)：Julia 二次优化模型结构与接口，供后端和算法研究使用。
- [ZIMPL](https://github.com/scipopt/zimpl)：将代数建模描述转成可交给求解器的模型。

<a name="ai-generated-solver"></a>
## AI-generated-solver

区分开源的**生成后算法代码**和**生成框架**。专用启发式不能当通用求解器；可复现结果也不自动等于最优性证明。

### 已公开的生成算法与验证材料

- [Autoresearch Sudoku](https://github.com/Rkcr7/autoresearch-sudoku)：采用 MIT 许可的 9×9 数独 Rust 求解器。维护者披露使用 Claude Code 生成求解器并迭代调优。项目公开实现与评测工具；部分报告所用的基准集同时为调优提供了反馈。 [调优流程](https://github.com/Rkcr7/autoresearch-sudoku/blob/main/src/program.md)
- [FunSearch · Bin Packing](https://github.com/google-deepmind/funsearch/tree/main/bin_packing)：公开由 FunSearch 发现的一维在线装箱启发式，以及复现实验的评测代码。求解结果受实例分布影响；代码和材料的许可分别以上游说明为准。
- [AlphaEvolve · Maths](https://github.com/google-deepmind/alphaevolve/tree/main/maths)：公开特定数学问题的初始程序、发现结果与验证代码。收录的是已发布的研究工件，不把它当成通用求解器。
- [OpenEvolve · Circle Packing](https://github.com/algorithmicsuperintelligence/openevolve/blob/main/examples/circle_packing/best_program.py)：公开演化得到的 26 圆堆积候选程序；同目录有独立评价函数。这里不转述排名，也未运行复现。

### 求解算法生成框架

- [FOMTools](https://github.com/stellatogrp/fomtools)：面向参数化 LP 和凸 QP 的一阶求解器生成框架。论文披露用 Claude Opus 5.5 编写和调优 C、OpenMP 及 CUDA 实现，并与固定数值参考结果核对。软件包采用 `Apache-2.0`；不据此推定配套归档的许可。 [论文](https://arxiv.org/html/2610.26743v2#S5.SS2) · [生成结果](https://github.com/stellatogrp/fomtools_experiments/releases/tag/v0.1.0)

- [Evolution of Heuristics (EoH)](https://github.com/FeiLiu36/EoH)：用 LLM 迭代生成与演化启发式，提供组合优化示例及评测流程。
- [ReEvo](https://github.com/ai4co/reevo)：反思式演化超启发式框架，可为指定组合优化问题生成启发式代码。
- [OpenEvolve](https://github.com/algorithmicsuperintelligence/openevolve)：开源演化式代码搜索框架，包含算法发现示例；模型与 API 可另有依赖。
- [LLM4AD](https://github.com/Optima-CityU/LLM4AD)：LLM 算法设计研究框架，包含任务、方法及评测接口。
- [HeurAgenix](https://github.com/microsoft/HeurAgenix)：让 LLM 生成、改进和选择组合优化启发式的研究框架。

<a name="coding-agent-assisted"></a>
### Coding Agent 辅助开发的求解器

以维护者公开说明、发布记录或联署提交作为开发过程证据。证据只涵盖其明确披露的范围，不代表算法原创、性能达标或通过独立复现。单有 MCP、Agent Skill 或 `CLAUDE.md` 不够。

#### LP / MIP 与约束求解器

- [popso](https://github.com/gozwei/popso)：从零实现的 C++20 LP/MILP 与凸二次／锥优化求解器，提供 Python 接口。维护者披露广泛使用编程 Agent；[v0.15.2 核心求解器提交](https://github.com/gozwei/popso/commit/dd040968d749354e8654a8b2fb001da62e76abc0)署名 Claude Opus 5.5。[发布说明](https://github.com/gozwei/popso/releases/tag/v0.15.2)仍列有大数值量级模型的数值问题。 `Apache-2.0`。
- [mipx](https://github.com/spoorendonk/mipx)：维护者在 README 中说明由 Claude Code 从零编写。C++ 分支切割 MIP 求解器，带 Python 接口；仍在开发中。 `MIT`. [开发证据](https://github.com/spoorendonk/mipx#mipx)
- [Crestline](https://github.com/asross/crestline)：维护者说明主要由 Claude Opus 5.5 编程。它基于 HiGHS 移植到 Rust，并加入图结构大邻域搜索；不是从零独立实现。 `MIT`. [开发证据](https://github.com/asross/crestline#crestline)
- [clp-mip-java](https://github.com/jacob-feldman/clp-mip-java)：作者说明用 OpenAI Codex 为 clp-java 增加 Java 分支定界，节点 LP 仍交给原生 COIN-OR CLP。 `MIT`. [开发证据](https://www.linkedin.com/pulse/how-llm-built-another-java-mip-solver-jacob-feldman-phd-0vcjc)
- [optimizam](https://github.com/hillegass/optimizam)：纯 Rust 的 LP/MILP、约束规划和非线性求解器；公开 LP/MILP 初版提交列出 Claude 为共同作者。 `MIT / Apache-2.0`. [开发证据](https://github.com/hillegass/optimizam/commit/81059946c0fa5d071c24fa49e13b22b08382d8d7)
- [LP-IP-craft](https://github.com/dietmarwo/LP-IP-craft)：带 Python 接口的原生 Rust LP/MIP 求解器；Claude 联署的实现提交涉及根节点策略、整数预处理和定价。 `MIT`. [开发证据](https://github.com/dietmarwo/LP-IP-craft/commit/0374c622582c503b567e449966cd56d35a678929)

- [SolverForge](https://github.com/SolverForge/solverforge)：Rust 约束规划引擎，可在时间或步数限制下构建并改进排程和路径方案。维护者明确披露在开发中使用 AI，未指明具体代理。 `Apache-2.0`。 [开发声明](https://github.com/SolverForge/solverforge/blob/a610739fb/README.md#contributing)
- [Sundial](https://github.com/NMitchem/Sundial)：Rust/WebGPU 一阶线性规划求解器。两项 Claude Fable 5 联署提交分别实现未缩放、无矩阵路径的原始权重平衡，以及在 GPU 上检测不可行或无界并在 CPU 上核验证书。 `MIT OR Apache-2.0`。 [权重实现](https://github.com/NMitchem/Sundial/commit/b63dd1389934481278d929f381137ae82279d99d) · [检测实现](https://github.com/NMitchem/Sundial/commit/e61a0b3d7b00fe2f7abe639a7b2a448fb3f2dcd1)
- [shostako/cutting-stock](https://github.com/shostako/cutting-stock)：单一原料长度的一维下料应用，严格满足需求。用 HiGHS 弧流模型最小化原料根数，在该根数下用 CP-SAT 最小化切割模式种类，受模式枚举与求解限制。两阶段建模集成的提交有 Claude Opus 4.8 联署，求解后端为既有求解器。 `MIT`。 [实现提交](https://github.com/shostako/cutting-stock/commit/9ab70f625059aa3a60c8d694d253af773487c0e5)

#### NLP / MINLP 求解器

- [discopt](https://github.com/jkitchin/discopt)：以 Rust 核心和 Python 接口实现 MINLP 建模与求解，包括空间分支定界；同时可调用 POUNCE、HiGHS 等后端。 `EPL-2.0`. [开发证据](https://kitchingroup.cheme.cmu.edu/posts/agentic-science/index.html)
- [POUNCE](https://github.com/jkitchin/pounce)：源于 Ipopt 的 Rust 内点求解器系列，覆盖 NLP、凸 QP 与锥规划。 `EPL-2.0`. [开发证据](https://kitchingroup.cheme.cmu.edu/posts/agentic-science/index.html)
- [ripopt](https://github.com/jkitchin/ripopt)：作者报告用 Claude Code 创建的 Rust NLP 内点求解器；上游已弃用，建议看后继 POUNCE。 `EPL-2.0`. [开发证据](https://www.linkedin.com/posts/john-kitchin-6b959038_ripoptmanuscriptripoptpdf-at-main-jkitchin-activity-7444363647134576640-Ku7k)
- [SQP-craft](https://github.com/dietmarwo/SQP-craft)：Rust/Python 顺序二次规划求解器；Claude 联署的改动覆盖曲率后端实验，部分模式使用 Clarabel 等 QP 后端。 `MIT`. [开发证据](https://github.com/dietmarwo/SQP-craft/commit/8a0a4e0b6482b691ae4ae5e5bf9b3c845661b87f)

- [opt](https://github.com/SauersML/opt)：Rust 非线性优化库，提供 BFGS、牛顿信赖域及自适应三次正则化。Claude 联署的提交加入基于目标函数的负曲率检查。 `AGPL-3.0-or-later`。 [实现提交](https://github.com/SauersML/opt/commit/4e00eaad0ca56955f86ed02a337f5573e8ef63d0)
- [arael](https://github.com/harakas/arael)：Rust 非线性最小二乘框架，支持符号微分和 Levenberg–Marquardt。Claude 联署的提交修改了 faer 后端的超节点求解。 `MIT`；可选后端另有许可。 [后端提交](https://github.com/harakas/arael/commit/f4ed5b94b08679503505c96e695e6818cf98a461)
- [ipax](https://github.com/wahln/ipax)：兼容 Python Array API 的原始–对偶内点求解器，面向大规模约束非线性优化。Claude Fable 5.1 联署的提交新增可选的矩阵无关可行性恢复方法；该版本仍默认使用稠密方法。 `Apache-2.0`。 [实现提交](https://github.com/wahln/ipax/commit/957039897037c12063c5cfa310f4f3bddc94838d)

#### 锥规划求解器

- [ConicIP.jl](https://github.com/MPF-Optimization-Laboratory/ConicIP.jl)：纯 Julia 内点求解器，支持带多面锥、二阶锥或半正定锥约束的凸二次目标。注明 Claude Code 辅助的提交包括线搜索的严格内点保护，以及约化 KKT 求解器的符号分解复用。 `MIT`。 [实现提交](https://github.com/MPF-Optimization-Laboratory/ConicIP.jl/commit/c887d5d4824722343bf6163ca99396b676446c2f)

#### 数值线性代数：优化内核的组成部分

- [FERAL](https://github.com/jkitchin/feral)：Rust 稀疏对称不定直接线性求解器，供内点法等使用；Claude 联署提交涉及求解器组装。 `MIT`. [开发证据](https://github.com/jkitchin/feral/commit/0d29668ff3054e7181c94ec483e4a8574faef516)
- [ruvnet/sublinear-time-solver](https://github.com/ruvnet/sublinear-time-solver)：Rust/WASM 稀疏线性方程组工具。署名 `claude-flow` 的联署提交将 Rust 的 Neumann 路径改为稀疏 Jacobi 迭代，并报告实际残差。该路径的计算量随迭代次数与非零元数的乘积增长，项目名称不代表通用时间复杂度保证。 `MIT`。 [实现提交](https://github.com/ruvnet/sublinear-time-solver/commit/500998b06277d185d5870f03cd39df91e20446df)

#### SMT 可满足性求解器

- [Primo](https://github.com/primo-solver/primo)：用于无量词线性实数算术（QF-LRA）的 C++ 求解器，通过 IPASIR-UP 调用 CaDiCaL。作者披露在人工监督下用 Claude Code 和 OpenAI Codex 进行净室开发。Primo 自有代码采用 `MIT`。 [开发论文](https://arxiv.org/html/2609.16706)
- [Xolver](https://github.com/fuqi-jia/Xolver)：C++ SMT 求解器，具备精确有理数和实代数数理论求解模块，核心使用 CaDiCaL。维护者披露 AI 辅助实现、审查和测试；不可满足（UNSAT）证据尚未覆盖所有情况。 `Apache-2.0`。 [开发声明](https://github.com/fuqi-jia/Xolver/blob/b98e5e4bd1ab0895eb795fa2a0e65f9888e88bb1/README.md#L130)

#### 相邻项目：适配器与评测，不是新内核

- [optlens](https://github.com/jjd-lab/optlens)：LP/MILP 诊断工具，通过现有求解后端查找 IIS、修复不可行模型并做情景对比。诊断引擎初始提交有 Claude 联署，不是新的求解器内核。 `Apache-2.0`。 [实现提交](https://github.com/jjd-lab/optlens/commit/5589e21764936b15315d35d50305fe15b004a7f0)

- [JSR 331](https://github.com/OpenRulesSupport/jsr331)：Java 约束和优化建模 API；3.0.0 的发布说明确认 Codex 辅助新增和更新适配器。它不是独立的求解内核；按模块和后端查看许可。 [开发证据](https://jsr331.org/release-3-0-0-of-november-2026/)
- [optopt](https://github.com/berkorbay/optopt)：用代理控制和评测 HiGHS、SCIP 等现有 MIP 求解器的研究工具；作者披露代理参与实验设计与执行。不是新求解器。 `MIT`. [开发证据](https://github.com/berkorbay/optopt#optopt)

<a name="benchmarks"></a>
## 基准与验证

这一节不是求解器清单。公开数据、检查器和依赖后端的授权可能不同。

- [CUTEst](https://github.com/ralna/CUTEst)：连续优化问题库与统一测试环境。
- [DIMACS Challenges](https://dimacs.rutgers.edu/programs/implementation-challenges)：图与组合优化基准挑战及数据入口。
- [FLARE](https://github.com/henryrobbins/flare)：以 Lean 验证部分 MILP 等价改写；不负责求解。
- [FrontierOR](https://github.com/Minw913/FrontierOR)：算法生成评测基准，提供问题、实例和可行性检查机制；不是 AI 生成求解器。参考实现或部分任务可能依赖商业后端。[审计版研究数据集](https://huggingface.co/datasets/frontieror/FrontierOR/blob/main/LICENSE.md)声明采用 CC BY 4.0；竞赛平台材料适用[单独的竞赛条款](https://frontieror-challenge.com/terms)。
- [DCP-Bench Open v0.3.0](https://github.com/DCP-Bench/DCP-Bench-Open/releases/tag/v0.3.0)：离散问题的自然语言建模基准，提供数据实例和参考模型。[DCP Rosetta](https://github.com/DCP-Bench/DCP-Rosetta/blob/main/evaluation/README.md#what-acceptance-means) 在给定预算内对照参考模型核验候选输出；通过不等于模型等价。 `Apache-2.0`。
- [CFDLLMBench V2](https://github.com/NLR-Theseus/cfdllmbench)：公开基准，分别评估 CFD 数值知识、Python PDE 求解器生成（与参考解对比并核验网格收敛）和使用现有 OpenFOAM 求解器的工作流。 `BSD-3-Clause`。
- [MiniZinc Challenge](https://www.minizinc.org/challenge/)：约束求解器比赛、实例和历史赛果。
- [MINLPLib](https://www.minlplib.org/)：混合整数非线性规划实例库。
- [两阶段钢管下料基准（TSCSP）](https://github.com/Dao-IntegerProgramming/TSCSP/tree/36d91509e8f1bcef9ab3608ea674ec4864dedfd4)：成品长度可在区间内选择的两阶段一维下料。作者提供 1,280 个算例（其中 450 个基于钢厂数据生成），以及报告的目标值和下界。[论文](https://doi.org/10.1016/j.ejor.2026.09.017)。数据再利用许可未核实。
- [工业钢卷分条基准](https://zenodo.org/records/10123916)：异构产线钢卷分条的 12 个算例，附作者提供的参考分配、订单交付重量和可用余料明细。数据许可：`CC BY 4.0`。
- [CutNesting Benchmarks](https://github.com/technodweep/cutnesting-benchmarks/tree/v1.0.1)：版本化的一维和二维下料数据集；一维用例涵盖锯缝、有限库存和可复用余料。提供校验脚本及[单引擎一维参考结果](https://github.com/technodweep/cutnesting-benchmarks/blob/403f9c4eaea7757d2ba6106e917d4d7657675c72/results/1d/v1.0.1/README.md)。数据为 `CC BY 4.0`，代码为 `MIT`。
- [BPPLIB](https://github.com/mdelorme2/BPPLIB)：一维装箱和下料的基准、参考算法与文献。库声明采用 `CC BY-NC-ND 4.0`，再分发或商用前请核对许可。
- [MIPLIB](https://miplib.zib.de/)：用于比较 MIP 求解器的实例与已知解。
- [MIPLIB 2017 Infeas](https://github.com/MIT-Lu-Lab/MIPLIB2017-Infeas)：从 MIPLIB 2017 派生的不可行和无界模型。LP 对比用[连续版本](https://github.com/MIT-Lu-Lab/MIPLIB2017-Infeas/releases/tag/v1.0)，需要整数约束时用[恢复整数类型的版本](https://github.com/MIT-Lu-Lab/MIPLIB2017-Infeas/releases/tag/v1.1)。数据许可按实例核对。
- [MIP Competition 2027（MIPcc27）](https://github.com/mixedinteger/MIPcc27)：公开 MIP 样例和小型不可行子系统的官方检查器。解格式支持将整数性作为独立元素，并可提供可行解见证来验证不可约性。 `CC0 1.0`。 一项 Claude Sonnet 5.5 联署的[评测工具提交](https://github.com/mixedinteger/MIPcc27/commit/13c111bfb9b515e524291e40b5405d4e419e11b3)按实例哈希和容器镜像 ID 校验缓存复用。
- [Mittelmann Benchmarks](https://plato.asu.edu/bench.html)：独立优化软件基准；比较前注意版本、预处理和硬件口径。
- [Netlib LP](https://netlib.org/lp/data/)：经典 LP 测试集。
- [OR-Library](https://people.brunel.ac.uk/~mastjjb/jeb/info.html)：包含装箱、排程、集合划分等经典运筹实例。
- [PGLib-OPF](https://github.com/power-grid-lib/pglib-opf)：交流最优潮流基准网络与实例。
- [PGLib-UC](https://github.com/power-grid-lib/pglib-uc)：机组组合问题基准，用于核对模型与求解质量。
- [QPLIB](https://qplib.zib.de/)：连续和混合整数二次优化测试集。
- [SAT Competition](https://satcompetition.github.io/)：SAT 求解评测、基准和赛果入口。
- [SMT-COMP](https://smt-comp.github.io/2026/results/)：独立 SMT 求解器评测，按逻辑与赛道公布结果及处理后的数据，并提供[参赛工件与系统说明](https://smt-comp.github.io/2026/participants/)。
- [SDPLIB](https://github.com/vsdp/SDPLIB)：半定规划经典基准实例集合。
- [SuiteSparse Matrix Collection](https://sparse.tamu.edu/)：真实稀疏矩阵集合，用于稀疏算法和线性系统基准。
- [TSPLIB](http://comopt.ifi.uni-heidelberg.de/software/TSPLIB95/)：旅行商与相关组合问题实例。
- [VIPR](https://github.com/scipopt/vipr)：用有理数精确算术检查 MILP 证书；与 SCIP 的精确模式配合。 CakeML 的 [cake_vipr](https://github.com/CakeML/cakeml/tree/master/examples/vipr) 提供形式化验证的 VIPR 证书检查器（`BSD-3-Clause`）。
- [pb-catcher](https://github.com/leansolving/pb-catcher)（原 PBLean）：在 Lean 4 中检查已展开的 VeriPB 伪布尔证书，并对 OPB 输入实例生成定理。原生校验以 Lean 编译器可信为前提。 `Apache-2.0`。

<a name="scope"></a>
## 收录与维护

**收录门槛：**主目录链接到官方源码或项目维护页。闭源商业产品、仅有免费试用的产品、没有开放代码的论文不放入开源求解器列表；运行框架、可选后端、模型权重和基准数据的授权另行核对。

**复现口径：**保留版本或提交、输入哈希、硬件、线程、随机种子、容差与时限。先用独立检查器验证可行性，再比较首次可行解时间、目标值、界和最终 gap。不同硬件或经不同预处理的历史榜单不能直接当成同条件实测。

**维护：**按 `项目名 + 官方源码链接 + 问题类型 + 主要限制` 补充条目。默认不重复列同一项目的各语言绑定；接口确有独立用途时放建模分类。此目录不包含性能排名，也未逐项安装运行。

结构参考 [Awesome 的维护指南](https://github.com/sindresorhus/awesome/blob/main/awesome.md)、[Awesome Optimization](https://github.com/ebrahimpichka/awesome-optimization)、[Awesome Scientific Computing](https://github.com/nschloe/awesome-scientific-computing) 与 [Awesome Open Source Solvers](https://github.com/shvyac/awesome-open-source-solvers)。查找后端可参阅 [JuMP 支持表](https://jump.dev/JuMP.jl/stable/installation/) 与 [AMPL 开源后端目录](https://ampl.com/products/solvers/open-source-solvers/)；它们并非本清单的排名来源。

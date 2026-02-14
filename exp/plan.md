# Revised Experimental Plan: Towards SCI Q1 Publication

## 1. Objectives
- **Demonstrate Scalability**: Prove the framework handles datasets with $10^5+$ samples via kernelization.
- **Optimality & Robustness**: Verify the framework consistently finds global optima faster than state-of-the-art (SOTA) exact solvers.
- **Fairness & Interpretability**: Evaluate performance on high-stakes datasets (COMPAS, FICO, German Credit).

## 2. Experimental Setup
### 2.1 Datasets (Expanded Suite: 20+ Datasets)
- **Classic UCI Binary**: Tic-Tac-Toe, Monk-1/2/3, Car Evaluation, Kr-vs-Kp, Mushroom.
- **Large-Scale**: Adult (full), Bank Marketing, Census Income.
- **Fairness/Risk**: COMPAS, FICO, German Credit.
- **Synthetic**: Scalability test by varying $N \in [10^3, 10^6]$ and $M \in [10, 100]$.

### 2.2 Symbolic Models
- **Optimal Decision Sets (ODS)**: Our primary focus.
- **Optimal Decision Trees (ODT)**: As a secondary demonstration (using kernel + standard ODT solver).

### 2.3 SOTA Comparison Baselines
- **Exact Solvers**: 
    - **CORELS**: (Optimal Rule Lists)
    - **GOSDT / MurTree**: (Optimal Decision Trees) - we must compare our rule-set performance against these established exact tree solvers.
- **Heuristics**:
    - **RIPPER (JRip)**: Standard heuristic for rule sets.
    - **CART / Random Forest**: To compare accuracy/simplicity trade-offs.
- **Ablation**:
    - Pure CP-SAT (Without Kernel)
    - Pure Kernel (Without Iterative Refinement)

### 2.4 Research Questions (RQs)
- **RQ1 (Efficiency)**: Does the hybrid framework achieve significant speedup against pure solvers and SOTA exact methods?
- **RQ2 (Scalability)**: How does the kernel size $n_k$ and solve time scale with dataset size $N$ and features $M$?
- **RQ3 (Interpretability)**: Does the framework produce simpler models than heuristics with comparable accuracy?
- **RQ4 (Kernel Effectiveness)**: What is the compression ratio $n_k/N$ across different data distributions (Entropy analysis)?

## 3. Implementation Roadmap
1. **Enhanced Data Loader**: Support for COMPAS/FICO and automated binarization pipeline.
2. **Advanced FPT Kernel**: Implementation of the full $(k, \delta)$-representative set computation with optimization.
3. **Statistical Analysis**: Implement Wilcoxon signed-rank and Cactus plot generation.

## 4. SCI Q1 Publication Targets
- **Knowledge-Based Systems (KBS)**
- **Expert Systems with Applications (ESWA)**
- **Artificial Intelligence (AIJ)**
- **IEEE TNNLS**

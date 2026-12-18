# MTD Framework
This document briefly summarizes the multi-component **MTD (Moving Target Defense) Framework** that has been developed by ZHAW as part of the _NATWORK_ project. In addition, the individual GitHub repositories of the related components are also listed here.

In the scope of the project, the MTD Framework provides the "AI-based MTD" service and is evaluated under _Use Case 4.5_.
The framework consists of the following components:
- MTD Controller
- MTD Strategy Optimizer
- MTD Explainer
- MTDFed

Below, each component is explained separately.


## MTD Controller ##

This is the component that performs the end-to-end pipeline for live resource (e.g., container) migration operations. These operations can utilize both low-level container migration (e.g., runc) or high-level pod migration (e.g., Kubernetes).

Below are the repositories related to the MTD Controller component:
- **ContMTD** for low-level container migrations on the runc time: https://github.com/wsoussi/contmtd
- **CubeMig** for high-level Kubernetes pod migrations: https://github.com/wsoussi/CubeMig


## MTD Strategy Optimizer ##

This component comprises the main decision mechanism of the framework, determining when and how to perform migration operations.

**OptSFC** is the related codebase for this component: https://github.com/wsoussi/OptSFC


## MTD Explainer ##

This component empowers the MTD Framework with XAI (Explainable AI) capability such that the actions determined by the MTD Strategy Optimizer are given interpretable reasoning.


## MTDFed ##

By leveraging the concept of FL (Federated Learning), the MTDFed component distributes the computational burden of training the MTD Strategy Optimizer across multiple parties in a privacy-preserving manner.

Below are the repositories related to the MTDFed component:
- **FL-SPDZ** for the main logic that integrates MTD training with FL pipeline (in collaboration with ELTE): https://github.com/elte-cybersec/FL-SPDZ/tree/zhaw
- **FedSynthesis** for making the FL process carbon-aware, contributing to the sustainability/net-zero goals of the project: https://github.com/gokcantali/fed-synthesis

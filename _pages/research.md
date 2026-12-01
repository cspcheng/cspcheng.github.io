---
permalink: /research/
title: "Research"
author_profile: true
classes: wide
---

## Topics

I am interested in Data Management in Spatial Intelligence and LLM, with a particular focus on Vector Retrieval, Spatial Perception, and Spatial Crowdsourcing.

## Code


I try to publish code promptly. You are welcome to contribute to the projects and cooperate with us.


- [VSAG](https://github.com/antgroup/vsag): VSAG is a vector indexing library used for similarity search. The indexing algorithm allows users to search through various sizes of vector sets, especially those that cannot fit in memory. The library also provides methods for generating parameters based on vector dimensions and data scale, allowing developers to use it without understanding the algorithm’s principles. VSAG is written in C++ and provides a Python wrapper package called [pyvsag](https://pypi.org/project/pyvsag/). We publish a VLDB 2025 paper in industrial track to introduce the VSAG library: VSAG: An Optimized Search Framework for Graph-based Approximate Nearest Neighbor Search.
- [SINDI](https://github.com/Roxanne0321/vsag/tree/sparse): SINDI is an efficient algorithm for Approximate Maximum Inner Product Search (AMIPS) on sparse vectors. It was proposed in the ICDE 2026 paper "SINDI: An Efficient Index for Sparse Vector Approximate Maximum Inner Product Search". The SINDI index has been fully integrated into the VSAG framework, which provides a production-grade implementation with ongoing maintenance, cross-version compatibility, and Python/C++ APIs. For benchmarking, testing, or performance evaluation of SINDI algorithm, please use the `` sparse `` brach of [SINDI](https://github.com/Roxanne0321/vsag/tree/sparse) repository, since the main VSAG repository has accumulated a large amount of business logic and is now considerably slower than earlier versions on sparse vector retrieval.
<!-- - [Latex Template](https://github.com/haidaoxiaofei/cs-latex-template) for CS papers: a simple latex template of cs papers for junior PG students. Many other useful materials are also put in the repository. -->
- [gMission](http://gmission.github.io): a general spatial crowdsourcing platform.
- [Spatial Crowdsourcing Dataset Generator](https://github.com/gmission/SCDataGenerator): a toolbox to generate the synthetic datasets for spatial crowdsourcing applications.
- [Benchmark for Task Assignment in Spatial Crowdsourcing](https://github.com/gmission/SpatialCrowdsourcingAssignmentAlgorithms): a benchmark to test the representitive algorithms for task assignment in spatial crowdsourcing. Details in our VLDB 2018 experiment analyses paper: An Experimental Evaluation of Task Assignment in Spatial Crowdsourcing.
<!-- - [Queueing-Theoretic Framework for online Car-hailing](https://github.com/haidaoxiaofei/queueing-car-hailing): a framework to maximize the served requests of online car-hailing platforms using a queueing theoretic framework with DNN spatiotemporal prediction models. Details in our ICDE 2019 short paper: A Queueing-Theoretic Framework for Vehicle Dispatching in Dynamic Car-Hailing. An updated and enhanced framework for our VLDB 2021 full paper can be found [here](https://github.com/inabao/queue-based-order-dispatching)! -->
- [Demand-Aware Route Planning for Shared Mobility Services](https://github.com/dominatorX/DAIF): a framework to maximize the overall uitility of online ridesharing platforms using a demand-aware insertion route planning basic operator. Details in our VLDB 2020 paper: Demand-Aware Route Planning for Shared Mobility Services. 
- [GridTuner](https://github.com/inabao/region_division_code): a out-of-box tool to tune the size of grids for spatiotemporal prediction models to maximize the utility of the applications. Details in our ICDE 2022 paper: GridTuner: Reinvestigate Grid Size Selection for Spatiotemporal Prediction Models.
- [Efficient K-clique Listing](https://github.com/zer0y/k-clique-listing): source code of our ICDE 2022 paper: Efficient k-clique Listing with Set Intersection Speedup.
- [Efficient Non-Learning Similar Substrajectory Search](https://github.com/inabao/trajcSimilar): source code of our VLDB 2023 paper: Efficient Non-Learning Similar Subtrajectory Search, which proposes a novel algorithm to search for the exact most-similar subtrajectory from a set of data trajectory for the given query trajectory under most widely used distance functions.
  
See the licensing terms within each project's codebase for the requisite legal details.

<!-- ## Funding

### Current

 **Project:**      
**Period:**      
**Amount:**      
**Founder:**      
**Role:**      
**Details:**      -->




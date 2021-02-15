This page provides replicability material for the draft 
- [Automated and Distributed Statistical Analysis of Economic Agent Based Models](https://arxiv.org/abs/2102.05405)
- by Andrea Vandin, Daniele Giachini, Francesco Lamperti, Francesca Chiaromonte.

We provide two compressed folders, one for each of the two cases studies in the draft
1. [Section 6](https://alumnisssup-my.sharepoint.com/:u:/g/personal/andrea_vandin_santannapisa_it/Efxuuka4629ImoYYNSzOQwQBTY7vcqklkXZ4hsOiMDVDbA?e=hZC4q6)<br/>
The folder contains
   - howToRunAnalysis.txt: a readme on how to perform the analysis presented in Section 6.2
   - howToPerformTTest: a readme on how to perform the t-tests presented in Section 6.3
   - distr: a folder containing MultiVeStA integrated with JMAB, and in particular with the considered benchmark model
   - Model: a folder with a number of configuration files for the model

2. [Sections 7, 8](https://alumnisssup-my.sharepoint.com/:u:/g/personal/andrea_vandin_santannapisa_it/EYmZGsAnNEVPtpFnUduAip8BGy0Kmr2-a5VCE6DgPy6lsg?e=ZIXYVV)<br/>
The folder contains
   - README_Sec7.txt: a readme on how to perform the experiments in Section 7
   - README_Sec8.txt: a readme on how to perform the experiments in Section 8
   - mvMarket.jar: a Java executable containing MultiVeStA integrated with the model considered in the sections
   - *.multiquatex: _queries_, or properties, written in the query language of MultiVeStA
   - Ketsetal_wrongP.m: an octave script to generate Figure 12 left
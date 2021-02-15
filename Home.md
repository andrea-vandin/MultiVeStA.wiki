_Simulation-based analysis made easy_
<img src="https://github.com/andrea-vandin/MultiVeStA/raw/master/wiki/multivesta.jpg" width="1000" alt="The MultiVeStA approach to automated simulation-based analysis">


## Summary
MultiVeStA is an efficient statistical analysis tool which 
- can be easily integrated with existing discrete-event simulators and agent-based models
- enriching them with automated statistical analysis techniques from the family of Statistical Model Checking
- allows to distribute simulations in the cores of a machine or in a network _for free_
<img src="https://github.com/andrea-vandin/MultiVeStA/raw/master/wiki/extensibleParallelArchitecture.jpg" width="700" alt="The extensible parallel architecture of MultiVeStA">

## Supported Analysis
1. **Transient analysis**: _what is the expected value of a model's property at a given point in time /as time progresses?_
2. **Counterfactual analysis**: _do the model dynamics change significantly across different parametrizations?_
<img src="https://github.com/andrea-vandin/MultiVeStA/raw/master/wiki/transientAndCounterfactual.jpg" width="850" alt="Statistically reliable transient and counterfactual analysis"><br/>
   - We perform a transient analysis of the average number of bankruptcies in each of the first 400 time points (quarters) of a large macro ABM from [Caiani et al. (2016)](https://www.sciencedirect.com/science/article/abs/pii/S0165188915301020)
   - We compare the results obtained for two analysis configurations: 
     - Left column: analysis using the common choice of __100 simulations__ for all time points
     - Right column: analysis using the __correct number of simulations__ for each time point
   - First row: confidence bands for the properties studied for 2 different parametrizations (green/red) 
     - __No significant significant differences in the two columns__
   - Second row: T-test _do the results significantly differe across the red/green parametrizations_? 
     - __The use of a correct number of simulations allows to better distinguish the two parametrizations__
   - Third row: Power of the T-tests - 
     - __Using 100 simulations leads to power below any acceptable threshold ([Secchi and Seri, 2017](https://link.springer.com/article/10.1007/s10588-016-9218-0))__ 
     - __Using the correct number of simulations gives power above the commonly accepted threshold of 0.8 ([Secchi and Seri, 2017](https://link.springer.com/article/10.1007/s10588-016-9218-0))__

3. **Steady-state analysis**: _what is the expected value of a model's property on the long run / after it stabilizes?_
4. **Ergodicity diagnosis**: _does the model actually has a steady-state? / does it make sense at all to perform a steady-state analysis?_


## History
### Development
- MultiVeStA has been created in 2012, focusing on transient analysis [find more info here](https://sysma.imtlucca.it/tools/multivesta/)
- It has been recently deeply refactored in 2021, adding a number of analysis techniques [as discussed here](https://arxiv.org/abs/2102.05405)
- It supports any simulator written in Java, C++, Python, R, or developed within the [JMAB framework](https://sites.google.com/view/alessandro-caiani/java-macro-ab-simulation-toolkit)

### Examples of Considered models/simulatiors
MultiVeStA has been successfully applied in a wide range of domains including, e.g., 
- [economical agent-based models](https://arxiv.org/abs/2102.05405), 
- [engineering of highly-configurable systems](https://ieeexplore.ieee.org/document/8405597/), 
- public transportation systems in smart cities [example 1](https://link.springer.com/chapter/10.1007%2F978-3-319-66845-1_10), [example 2](https://link.springer.com/chapter/10.1007%2F978-3-319-47166-2_46), [example 3](https://link.springer.com/chapter/10.1007%2F978-3-319-10181-1_5)
- [biological systems](https://link.springer.com/chapter/10.1007%2F978-3-319-66845-1_10)
- robotic scenarios with planning capabilities [example 1](https://link.springer.com/chapter/10.1007/978-3-319-28934-2_1), [example 2](https://link.springer.com/chapter/10.1007%2F978-3-642-54624-2_10)
- [crowd steering scenarios](https://ieeexplore.ieee.org/document/6903715)


## Contacts
Please [conact us](andrea.vandin@santannapisa.it) for information on 
- how to get MultiVeStA and 
- how to integrate it with your simulator <br/>
We will reply shortly


---

### Replicability 
Please use the menu on the right to access the replicability material for the paper 
- [Automated and Distributed Statistical Analysis of Economic Agent-Based Models](https://arxiv.org/abs/2102.05405), Vandin, Giachini, Lamperti, Chiaromonte

_Simulation-based analysis made easy_

## Summary
MultiVeStA is an efficient statistical analysis tool which 
- can be easily integrated with existing discrete-event simulators and agent-based models
- enriching them with automated and distributed statistical analysis techniques from the family of Statistical Model Checking.

## Details
### Supported Analysis
- **Transient analysis**: _what is the expected value of a model's property at a given point in time /as time progresses?_
- **Counterfactual analysis**: _do the model dynamics change significantly across different parametrizations?_
- **Steady-state analysis**: _what is the expected value of a model's property on the long run / after it stabilizes?_
- **Ergodicity diagnosis**: _does the model actually has a steady-state? / does it make sense at all to perform a steady-state analysis?_

![Statistically reliable counterfactual analysis](https://github.com/andrea-vandin/MultiVeStA/raw/master/wiki/counterfactual.pdf)

### History
- MultiVeStA has been created in 2012, focusing on transient analysis [find more info here](https://sysma.imtlucca.it/tools/multivesta/)
- It has been recently deeply refactored in 2021, adding a number of analysis techniques [as discussed here](https://arxiv.org/abs/2102.05405)
- It supports any simulator written in Java, C++, Python, R, or developed within the [JMAB framework](https://sites.google.com/view/alessandro-caiani/java-macro-ab-simulation-toolkit)

### Examples of Considered models
MultiVeStA has been successfully applied in a wide range of domains including, e.g., 
- [economical agent-based models](https://arxiv.org/abs/2102.05405), 
- [engineering of highly-configurable systems](https://ieeexplore.ieee.org/document/8405597/), 
- public transportation systems in smart cities [example 1](https://link.springer.com/chapter/10.1007%2F978-3-319-66845-1_10), [example 2](https://link.springer.com/chapter/10.1007%2F978-3-319-47166-2_46), [example 3](https://link.springer.com/chapter/10.1007%2F978-3-319-10181-1_5)
- [biological systems](https://link.springer.com/chapter/10.1007%2F978-3-319-66845-1_10)
- robotic scenarios with planning capabilities [example 1](https://link.springer.com/chapter/10.1007/978-3-319-28934-2_1), [example 2](https://link.springer.com/chapter/10.1007%2F978-3-642-54624-2_10)
- [crowd steering scenarios](https://ieeexplore.ieee.org/document/6903715)


### Contacts
Please [conact us](andrea.vandin@santannapisa.it) for information on 
- how to get MultiVeStA and 
- how to integrate it with your simulator <br/>
We will reply shortly


---

### Replicability 
Please use the menu on the right to access the replicability material for the paper 
- [Automated and Distributed Statistical Analysis of Economic Agent-Based Models](https://arxiv.org/abs/2102.05405), Vandin, Giachini, Lamperti, Chiaromonte

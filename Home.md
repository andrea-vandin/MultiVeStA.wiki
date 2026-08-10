_Simulation-based analysis made easy and reliable_
<img src="https://github.com/andrea-vandin/MultiVeStA/raw/master/wiki/multivesta.jpg" width="1000" alt="The MultiVeStA approach to automated simulation-based analysis">

## Summary
MultiVeStA is an efficient statistical analysis tool which 
- can be easily integrated with existing discrete-event simulators and agent-based models
- enriching them with automated statistical analysis techniques from the family of Statistical Model Checking
- allows to distribute simulations in the cores of a machine or in a network _for free_
<img src="https://github.com/andrea-vandin/MultiVeStA/raw/master/wiki/Architecture.png" width="700" alt="The extensible parallel architecture of MultiVeStA">

### Please find details in our recent paper presenting the novel MultiVeStA developments (see replicability page on the left menu 

## Supported Analysis
1. **Transient analysis**: _what is the expected value of a model's property at a given point in time/as time progresses?_
2. **Counterfactual analysis**: _do the model dynamics change significantly across different parametrizations?_
<img src="https://github.com/andrea-vandin/MultiVeStA/raw/master/wiki/transientAndCounterfactual.jpg" width="850" alt="Statistically reliable transient and counterfactual analysis"><br/>
   - We perform a transient analysis of the average number of bankruptcies in each of the first 400 time points (quarters) of a large macro ABM from [Caiani et al. (2016)](https://www.sciencedirect.com/science/article/abs/pii/S0165188915301020)
   - We compare the results obtained for two analysis configurations: 
     - Left column: analysis using the common choice of __100 simulations__ for all time points
     - Right column: analysis using the __correct number of simulations__ for each time point
   - First row: confidence bands for the properties studied for 2 different parametrizations (green/red) 
     - __No significant differences in the two columns__
   - Second row: T-test _do the results significantly differ across the red/green parametrizations_? 
     - __The use of a correct number of simulations allows to better distinguish the two parametrizations__
   - Third row: Power of the T-tests
     - Using __100 simulations__ leads to __power below acceptable thresholds__ ([Secchi and Seri, 2017](https://link.springer.com/article/10.1007/s10588-016-9218-0))
     - Using the __correct number of simulations__ gives __power above the commonly accepted threshold__ of 0.8 ([Secchi and Seri, 2017](https://link.springer.com/article/10.1007/s10588-016-9218-0))

3. **Steady-state analysis**: _what is the expected value of a model's property on the long run / after it stabilizes?_
<img src="https://github.com/andrea-vandin/MultiVeStA/raw/master/wiki/steadystate.jpg" width="850" alt="Statistically reliable steady-state analysis"><br/>
   - We perform a steady-state analysis of the agents' wealth and market price in an ABM model of market selection with 3 agents [(Kets et al. 2014)](https://dl.acm.org/doi/10.5555/2893873.2893987)
   - We compare the results obtained for two analysis configurations, using as _ground truth_ the analytical solutions to the model by [Bottazzi and Giachini (2019)](https://dl.acm.org/doi/10.5555/2893873.2893987) 
     - Left column: a __manual__ procedure followed by [Kets et al. (2014)](https://dl.acm.org/doi/10.5555/2893873.2893987) using an __arbitrarily chosen warmup__ estimation
     - Right column: an __automated__ analysis by MultiVeStA applying advanced statistical procedures to estimate the warmup period and the steady-state properties
   - First row: each bar denotes the agents' wealth share at steady state for different value of the parameter given in the x-axis
     - Kets et al. (2014) __erroneously__ conclude that there exist configurations for which __all three agents survive__
     - MultiVeStA __correctly__ shows that no model configuration leads to the survival of all agents
   - Second row: we study how the steady-state market price changes through different parametrizations, comparing it with the parameter
     - Kets et al. (2014) __erroneously__ conclude that it is __never possible to distinguish__ the market price from the parameter
     - MultiVeStA __correctly__ estimates that the two quantities __almost never coincide__.

4. **Ergodicity diagnosis**: _does the model actually has a steady-state? / does it make sense at all to perform a steady-state analysis?_
<img src="https://github.com/andrea-vandin/MultiVeStA/raw/master/wiki/ergodicitydiagnosis.jpg" width="1000" alt="The MultiVeStA methodology for ergodicity diagnosis"><br/>
   - Not all models and properties admit a steady-state analysis, simply because not all have a steady-state value.
   - MultiVeStA offers a methodology based on two complementary automated steady-state analysis techniques (autoRD and autoBM) to perform ergodicity diagnosis, informing the modeller on whether it makes sense at all to perform a steady-state analysis

## History
### Development
- MultiVeStA has been created in 2012, focusing on transient analysis [find more info here](https://sysma.imtlucca.it/tools/tool_multivesta/)
- It has been recently deeply refactored in 2021, adding a number of analysis techniques (as discussed in the draft available in the replicability page of our right-menu
- It supports any simulator written 
  - in Java, C++, Python, R,
  - or developed within several frameworks, including [NetLogo](https://ccl.northwestern.edu/netlogo/) [JMAB](https://sites.google.com/view/alessandro-caiani/java-macro-ab-simulation-toolkit), [DESMO-J](http://desmoj.sourceforge.net/home.html), [PMaude](https://alumnisssup-my.sharepoint.com/:u:/g/personal/andrea_vandin_santannapisa_it/EShosT_Ph4BAhHs9PmBf07MBBzeBIKNuVyrlJtiNLDvNZA?e=9nCH6P), [DEUS](https://github.com/dsg-unipr/deus/), [QFLAN](https://github.com/qflanTeam/QFLan), [RisQFLan](https://github.com/RisQFLan/RisQFLan/wiki), [ERODE](https://www.erode.eu/), [BioPEPA](http://homepages.inf.ed.ac.uk/jeh/Bio-PEPA/biopepa.html), [ONE](http://dl.acm.org/citation.cfm?id=2837039)

### Examples of Considered models/simulators
MultiVeStA has been successfully applied in a wide range of domains including, e.g., 
- economical agent-based models (see the replicability page in the right-menu), 
- [engineering of highly-configurable systems](https://ieeexplore.ieee.org/document/8405597/), 
- public transportation systems in smart cities [example 1](https://link.springer.com/chapter/10.1007%2F978-3-319-66845-1_10), [example 2](https://link.springer.com/chapter/10.1007%2F978-3-319-47166-2_46), [example 3](https://link.springer.com/chapter/10.1007%2F978-3-319-10181-1_5)
- [biological systems](https://link.springer.com/chapter/10.1007%2F978-3-319-66845-1_10)
- robotic scenarios with planning capabilities [example 1](https://link.springer.com/chapter/10.1007/978-3-319-28934-2_1), [example 2](https://link.springer.com/chapter/10.1007%2F978-3-642-54624-2_10)
- [crowd steering scenarios](https://ieeexplore.ieee.org/document/6903715)
- [middleware for reliable distributed systems](https://tcs.unica.it/news/acontract-orientedmiddleware)

## Contacts
Please [contact us](mailto:andrea.vandin@santannapisa.it) for information on 
- how to get MultiVeStA and 
- how to integrate it with your simulator 
  - we added a page on how to integrated python simulators.

**We will reply shortly**

## License

MultiVeStA is distributed in binary form for non-commercial research and educational use under the **MultiVeStA Research Use Binary License**.

MultiVeStA extends PVeStA and contains portions derived from VESTA/PVeStA. Distribution of those portions is made with permission from the relevant rights holders.

The license permits use of MultiVeStA for research, education, and other non-commercial scholarly purposes.

See the `License` folder included with the MultiVeStA distribution [and in this website](https://github.com/andrea-vandin/MultiVeStA/tree/master/license) for the complete terms.



---

### Replicability 
Please use the menu on the right to access the replicability material for recent papers



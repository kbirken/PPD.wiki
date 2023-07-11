Physical Product Developer - A Platform for MPS Trainings

This repository is not only a nice example of integrating a simulation backend in an MPS tool.
It is also useful as a platform for trainings of JetBrains MPS and the open-source platforms
itemis is providing. The repository incorporates a plethora of features from MPS and these
open-source platforms. Additionally, there are a couple of branches in the folder `training_unit`.
Each of these branches is demonstrating one specific framework or platform feature.

# Training Units

## product_as_test_item

IETS3 Open-Source comes with a framework for building domain-specific test suites. 
This test framework can be used for all extensions of KernelF expressions.

This training unit branch shows how to use the test framework to build tests
for PPD `Product` nodes. The test suite `TestProducts` ([node URL](http://127.0.0.1:63320/node?ref=r%3Ab7ba6e38-7e65-4679-8099-e407d8bcbc28%28test.org.itemis.phydev.test%40tests%29%2F7859688920400458630))
provides examples of domain-specific tests for the `Product` concept.

## shadow_model_transformations

This training unit branch shows how to use the Shadow Models incremental transformation engine.

Remember: The shadow models engine has to be activated by "Tools > Shadow Models > Activate Shadow Repository".

## iets3_variability

This training unit demonstrates how to apply the IETS3 Variability framework. 

Note: As IETS3 Variability is part of the non-open-source IETS3.core package, the branch can only be built
by users with proper credentials on the itemis Nexus artifact server.

## advanced_tables

This branch demonstrates how to use slisson.tables to build some nice looking tables.

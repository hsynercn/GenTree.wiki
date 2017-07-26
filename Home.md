# Genetic Tree
GenTree aims to create a simple platform for genetic programming applications. Current state of the design covers the regression problems. Function tree is used for genetic material, It provides single numeric output for each tree.

## Functionality and Genetic Process
Genetic material contains two types of sub components; function nodes and terminal nodes. This concept is the basis of genetic programming. Modelling a problem with genetic programming requires some assumptions. Firstly our genetic material should be capable of solving the problem, or satisfying the expectations. We need to chose functions and terminals for our problem, like logic operators for binary problems or environment variables for our robotic problem. In some cases we can't predict a totally valid function and terminal set for our problem, in this condition we can only approach the solution.

Our programming model is going to use function and terminal set to compose individual models for our problem and we are going to forge our population for a better solution iteration by iteration.

GenTree's design separates the genetic material and genetic set. Genetic material is a symbolic expression of one possible model, in the other hand model functionality is another subject. If we do not merge this two responsibility we can easily create new functions and terminals for new problems. Also manipulating only the genetic material in separated components is relatively easy. Thus we have two classes for our populations, SetPool for functioning terminals and functions, GenePool for symbolic genetic operations.

## Next
Currently code is in an early stage. Population iteration cycles are not completed yet, you can mess with units tests i think. 
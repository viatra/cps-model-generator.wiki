## Installation guide:
Follow the README.md in https://github.com/viatra/VIATRA-Generator and set up your workspace.
You also need to install M2E, YAKINDU Statechart Tools and CPS Metamodel. 

**Install CPS Metamodel:**
<p>
VIATRA CPS metamodel - https://hudson.eclipse.org/viatra/job/viatra-examples-cps/lastSuccessfulBuild/artifact/cps/releng/org.eclipse.viatra.examples.cps.update/target/repository/


**Install VIATRA Query Test Framework Developer Resources:**
<p>
VIATRA - https://hudson.eclipse.org/viatra/job/viatra-master/lastSuccessfulBuild/artifact/releng/org.eclipse.viatra.update/target/repository/

## Usage of the Pattern Mutator:
A PatternMutator is instantiated in the Run.xtend class found in src/org/eclipse/viatra/dslreasoner/patternmutator. You can call the _mutate_ method via this instance. _You can find a more in-depth description of the mutate method in its JavaDoc._

Ensure the following: 
* The EPackage of the metamodel must be registered before using patterns within the same domain.
* The URIs of the needed imports must be provided as a set of strings(without quotation marks).

The correctness of the the provided save-path, URIs, and package declaration is not checked.

## Usage of the Generator:
To generate instance models, run the _Run.xtend_ class as a Java Application found in src/cpsgen.

You have to provide an initial model which location is stored in the _initialModelsLocation_ variable. The generated models will be saved in _outputModelsLocation_. 

**Warning: The contents of the provided _outputModelsLocation_ folder will be deleted upon starting the generation.**

More information on the helper classes, and how to use the _generate_ method is contained by their JavaDocs.

## Usage of the Coverage Test:

The coverage test is implemented by PatternCoverageTestsWithGeneratedInstances.Xtend found in src/cpsgen.

Add the models (by providing their location) and patterns (as their QuerySpecification.instance) to their containers in the _testData()_ method.
During the test each pattern is called on each model. 
The coverage report is saved in the project's folder as _coverage.html_.




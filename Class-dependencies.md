### Content
- [1. Core (from grayBoxes)](#1-core-from-grayboxes)
  - [1.1. Models](#11-models)
  - [1.2. Operations](#12-operations)
- [2. Properties and matter](#2-properties-and-matter)
  - [2.1. Class Parameter](#21-class-parameter)
  - [2.2. Class Property](#22-class-property)
  - [2.3. Class Matter](#23-class-matter)
***

### 1. Core (from grayBoxes)

An overwiew of the core class dependency is given in [Figure 1](#figure-1--class-dependency). All modules contain test code.

- Module _plotArrays_ in the _grayboxes_ main path is only required for executing the examples implemented in the test part of the modules. 

- The functionality for parallel execution of method _Model.predict()_ is isolated in module _parallel_. 

- _Operation_ is a convenience class for calling the operations implemented in _Forward_, _Sensitivity_, _Optimum_ and _Inverse_ in a unified way. 

<br>

#### 1.1. Models

    Models: (Theoretical, Empirical, Hybrid)
    --------------------------------------------------------------------------
              Base
                ^
                |
              Loop
                ^
                |
              Move   <==aggregation== xyz
                ^
                |
              Model
              ^   ^
              |   |
    -----------   ---------
    Theoretical   Empirical  <==aggregation== Neural
    -----------   ---------
                                                              .
                                                              .
              Model
                ^
                |
             ======                     -----------  ---------
             Hybrid   <==aggregation==  Theoretical, Empirical
             ======                     -----------  ---------
###### Figure 1 : Class dependency 

<br>

#### 1.2. Operations

    Operations: (Forward, Sensitivity, Optimum, Inverse)
    --------------------------------------------------------------------------
              Base
                ^
                |                       -----------  ---------  ======
             Forward  <==aggregation==  Theoretical, Empirical, Hybrid
              ^   ^                     -----------  ---------  ======
              |   |
    Sensitivity   Optimum
                     ^
                     |
                  Inverse


    Convenience class:
    --------------------------------------------------------------------------
              Base
                ^
                |
            =========
            Operation  <==aggregation== Forward, Sensitivity, Optimum, Inverse
            =========

###### Figure 2 : Class dependency

<br>

### 2 Properties and matter

#### 2.1 Class Parameter

Defines a parameter with:
- actual value,
- reference value,
- absolute/relative flag,
- unit,
- range (operational and certified values),
- identifiers (raw string and and latex version),
- accuracy (absolute, relative to reading '%', rel. to full scale '%FS'),
- repeatability,
- sampling rate,
- rate-of-change (d(Parameter)/dt)

<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div> 

#### 2.2 Class Property

Adds temperature and pressure Parameter to a Parameter and provides call of
Property value as function of temperature, pressure etc.

    class Property(Parameter):
        def __init__(self, identifier='Property', ... )
            super().__init__(identifier=identifier, ... )
            self.T = Parameter(identifier='T', unit='K', absolute=True)
            self.p = Parameter(identifier='p', unit='Pa', absolute=True)


<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

#### 2.3 Class Matter 

    Metal, NonMetal, Liquid, Gas and Mixture:
    -----------------------------------------------------------------------
    
                               Parameter
                                   ^
                                   |
                                Property  <==aggregation=== Parameter
                                   ^
                                   |
                              GenericMatter
                               ^         ^
                               |         |
                             Solid     Fluid
                             ^   ^     ^   ^
                             |   |     |   |
      -----------------------    |     |   |
     |                -----------      |    -------------------------
     |              |                  |                |            |         
    Metal          NonMetal           Liquid           Gas          Mixture
     ^              ^                  ^                ^            ^
     |- Copper      |- R4_230NA        |- Water         |-Air        |
     |- AISI304     :                  |- Diesel        :            :
     :              :                  :                :            :
       

    Convenience class:
    --------------------------------------------------------------------------

              Base
                ^
                |
             ======
             Matter  <==aggregation== [Air, Copper, Diesel, ..., Water]
             ======                    (all children of: Metal, NonMetal, 
                                        Liquid, Gas and Mixture) 

###### Figure 3 : Class dependency


<div align="right"><a href="https://github.com/dwweiss/grayboxes/wiki/Home/#grayboxes">Home</a></div>

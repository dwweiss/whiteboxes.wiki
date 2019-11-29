### Content
- [1 Core (from _grayboxes_)](#1-core-from-grayboxes)
  - [1.1 Models](#11-models)
  - [1.2 Operations](#12-operations)
- [2 Properties and matter](#2-properties-and-matter)
  - [2.1 Class Parameter](#21-class-parameter)
  - [2.2 Class Property](#22-class-property)
  - [2.3 Class Matter](#23-class-matter)
***

### 1 Core (from [grayboxes](/dwweiss/grayboxes/wiki))

An overwiew of the core class dependency is given in [Fig. 1](#figure-1--class-dependency). All modules contain example code.

- Module _plot_ in the _grayboxes_ main path is only required for executing the examples in the _tests_ folder. 

- The functionality for parallel execution of method _Model.predict_() is isolated in module _parallel_. 

<br>

#### 1.1 Models

    Models:
    --------------------------------------------------------------------------

             Base
               ^
               |
             Loop
               ^
               |
             Move   <==composition== xyz




             Base
               ^
               |
             Model
               ^
               |
      +--------+----------+----------+-----------+
      |        |          |          |           |
    -----  ---------      |          |         -----
    White  LightGray      |          |         Black   <==composition== Neural
    -----  ---------      |          |         -----
                          |       --------
                          |       DarkGray   <==composition== Black
                          |       --------
                      ----------
                      MediumGray   <==composition== Black
                      ----------

###### Figure 1 : Class dependency 

<br>

#### 1.2 Operations

    Operations: (Forward, Sensitivity, Optimum, Inverse)
    --------------------------------------------------------------------------
              Base
                ^
                |                       
             Forward <==aggregation== White, LightGray, MediumGray, 
              ^   ^                                     DarkGray, Black
              |   |
    Sensitivity   Optimum
                     ^
                     |
                  Inverse

###### Figure 2 : Class dependency

***

<div align="right"><a href="Home">Home</a></div> 

### 2 Properties and matter

#### 2.1 Class Parameter

Defines a parameter with:
- identifier (raw string and and latex version),
- actual value,
- reference value,
- absolute/relative flag,
- unit,
- operational range,
- tolerated range,
- expected range,
- accuracy (absolute, relative to reading '%', rel. to full scale '%FS'),
- repeatability (absolute, rel. to full scale '%FS'),
- sampling rate,
- rate-of-change (d(Parameter)/dt)

<br>

#### 2.2 Class Property

Adds temperature and pressure _Parameter_ to a _Parameter_ object and provides call of
actual value as function of temperature, pressure etc.

    class Property(Parameter):
        def __init__(self, identifier='Property', ... )
            super().__init__(identifier=identifier, ... )
            self.T = Parameter(identifier='T', unit='K', absolute=True)
            self.p = Parameter(identifier='p', unit='Pa', absolute=True)

<br>

#### 2.3 Class Matter 

    Modules: ferrous, nonferrous, nonmetals, liquids, gases
    -----------------------------------------------------------------------
    
                               Parameter  <==composition== Range
                                   ^
                                   |
                                Property  <==composition== Parameter
                                   ^
                                   |
                                 Generic
                              ^  ^  ^  ^  ^
                              |  |  |  |  |
                              |  |  |  |  |
       -----------------------   |  |  |
      |               -----------   |   -----------------
      |               |             |           |        |         
    ferrous        nonmetal       liquids     gases    Mixtures
    nonferrous        ^              ^           ^        ^
      ^               |             |           |        |
      |- Copper       |- R4_230NA   |- Water    |-Air    |
      |- AISI304      :             |- Diesel   :        :
      :               :             :           :        :
       

    Convenience class:
    --------------------------------------------------------------------------

             ======
             Matter  <==composition== [Air, Copper, Diesel, ..., Water]
             ======                    (all children of classes: Ferrous, 
                                       NonFerrous, NonMetal, 
                                       Liquid, Gas and Mixture) 

###### Figure 3 : Class dependency


<div align="right"><a href="Home">Home</a></div>

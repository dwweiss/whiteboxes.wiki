### Content
- [1 Core (from _grayboxes_)](#1-core-from-grayboxes)
  - [1.1 Models](#11-models)
  - [1.2 Operations](#12-operations)
- [2 Properties and matter](#2-properties-and-matter)
  - [2.1 Class Range](#21-class-range)
  - [2.2 Class Parameter](#22-class-parameter)
  - [2.3 Class Property](#23-class-property)
  - [2.4 Class Matter](#24-class-matter)
***

### 1 Core (from [grayboxes](/dwweiss/grayboxes/wiki))

An overview of the core class dependency is given in [Fig. 1](#figure-1--class-dependency).

- Module _plot_ in the _grayboxes_ main path is only required for executing the examples in the _test_ folder. 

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

Properties of matter etc are based on 
- [Ranges](#21-class-range) between lower and upper bound, bounds can be absolute, relative to reading or relative to the full scale range  
- [Parameters](#22-class-parameter) comprising values, references and multiple ranges 
- [Properties](#23-class-property) comprising the range of a generic variable dependent on a temperature range, a pressure range and a spare variable range
- a generic matter class holding generic properties of matter


#### 2.1 Class range

Defines a range [*lo*, *up*] with a distribution *distr* out of (*'gauss', 'continous'*). The class simulates data according to *distr* within the range [*lo*, *up*]. Argument *size* of *simulate*() can be any size valid for Numpy arrays.
 

    
                              y ^    simulate():
                                |
         up  -----   - - - - -  7.   x    x     
          ^  | R |              |      x      x    x
          |  | a |              |          x    x 
          |  | n |              |            x    x
          |  | g |              |        x       x  x
          v  | e |              |   x       x
         lo  -----   - - - - -  3.             x 
                                |
                                ---------------------> t


        rng = Range(lo=3., up=7., distr='gauss')        
        y = rng.simulate(size=15)

###### Figure 2 : Range class

The functions *in_range*(*x*, *range*) and *in_range_full_scale*(*x*, *range*, *full_scale_range*) of Module [range](https://github.com/dwweiss/coloredlids/blob/master/coloredlids/property/range.py) return *False* if *x* is out of range. *x*. The bounds of *range* are given as absolute values or as percentages relative to *full_scal_range*.  


#### 2.2 Class Parameter

Defines a parameter with
- identifier (raw string and and latex version),
- actual value,
- reference value,
- absolute/relative flag,
- unit,
- calibrated range,
- operational range,
- expected range,
- tolerated range,
- accuracy (absolute, relative to reading '%', or relative to full scale '%FS'),
- repeatability,
- sampling rate,
- rate-of-change (d(Parameter)/dt)

The ranges are differentiated into ranges related to 
- a difference (e.g. delta between value *Parameter.val* and reference *Parameter.ref*), see left-hand side of [Fig.4](#figure-4--parameter-class-with-ranges) 
- a value (e.g. *Parameter.val*), see right-hand side of [Fig.4](#figure-4--parameter-class-with-ranges) 

and into ranges with bounds 

- which are absolute, defined as scalars (e.g. range: [-0.12, 0.34) or as percentages relative to a given full-scale range (e.g. ['-1%FS', '2%FS'] of full-scale range [-12, 34] &rarr; converted to range:[-0.12, 0.68])
 - relative to the value of *Parameter.val* (e.g. '-1%')

Bounds can be mixed, e.g. one bound can be a percentage of the full-scale range and one can be relative to the actual value. 
<br>
<br>
 

                             identifier [unit] 
                                   ^    
                                   |
       <-- error related ranges--> | <--- VAL related ranges ---->
           (VAL<->REF relation)    |     (no relation to REF) 
       --------------------------- | -----------------------------
         ('expected', 'tolerated') | ('calibrated', 'operational')
                                   |
                                   | -----------------
                                   |                ^
                                   | -----------    |
           ....................... |          ^     | 
            ^   .................. |          |     | 
            :    e ^               |          | c   | o
            t    x :          ~~~~ * VAL      | a   | p
            o    p :     delta ^   |          | l   | e
            l    e :   between :   |          | i   | r
            r    c :   VAL and :   |          | b   | a
            a    t :       REF v   |          | r   | t
            t    e :          ~~~~ o          | a   | i
            e    d v               |          | t   | o
            d   .................. |          | e   | n
            :                      |          v d   | a 
            v                      | -----------    | l
           ....................... |                |  
                                   |                v
                                   | -----------------
                                   |

###### Figure 4 : Parameter class with ranges

<br>

#### 2.3 Class Property

Adds temperature and pressure _Parameter_ to a _Parameter_ object and provides call of
actual value as function of temperature, pressure etc.

    class Property(Parameter):
        def __init__(self, identifier='Property', ... )
            super().__init__(identifier=identifier, ... )
            self.T = Parameter(identifier='T', unit='K', absolute=True)
            self.p = Parameter(identifier='p', unit='Pa', absolute=True)

<br>

#### 2.4 Class Matter 

    Modules: ferrous, nonferrous, nonmetals, liquids, gases
    -----------------------------------------------------------------------
    
                               Parameter  <==composition== Range
                                  ^
                                  |
                                Property  <==composition== Parameter
                                  ^
                                  |
                                Matter
                                 ^  ^  
                                 |  |
                    -------------    --------
                   |                         |
                 Solid                     Fluid
                  ^  ^                      ^  ^
                  |  |                      |  |
            ------    ---               ----    ----
           |             |             |            |                         
         metal         nonmetal      liquid        gas    
          ^  ^            ^            ^           ^ ^
          |  |            |            |           | |        
          |  |            |            |           |  -------   
          |  |            |            |           |         |   
    ferrous  nonferrous   |            |           |       mixture 
      ^           ^       |            |           |         ^
      |- AISI304  |- Cu   |- R4_230NA  |- Water    |-H2      |-humid air
      |- Fe       |- Al   :            |- Diesel   |-CO2     |-dry air
      :           :                    :           :         :
       

    Convenience class:
    --------------------------------------------------------------------------

             ======
             Matter  <==composition== [Air, Copper, Diesel, ..., Water]
             ======                    (children of classes:  
                                        Ferrous, NonFerrous, NonMetal, 
                                        Liquid, Gas and Mixture) 

###### Figure 5 : Class dependency


<div align="right"><a href="Home">Home</a></div>

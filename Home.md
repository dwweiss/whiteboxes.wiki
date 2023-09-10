<img src="/dwweiss/coloredlids/blob/master/doc/logo/logo.png"
alt="IMAGE ALT TEXT HERE" width="50" height="50" border="10" />
<em><b><font size="30"></font></b></em>
&nbsp;  &nbsp; <em><b><font size="20"> whiteboxes </font></b></em>

Models of heat & mass transfer and fluid flow

***

### Abstract

This package provides tools for the extension of the [_grayboxes_](https://github.com/dwweiss/grayBoxes/wiki) package with user-defined theoretical submodels _f_(_x_).  Usually an instance of class _grayboxes.Base_, _grayboxes.Loop_ or _grayboxes.Move_ will serve as the parent class for defining of such sub-model. Complex theoretical functions can be structured by implementation as a tree of submodels which are connected in [follower/cooperator](https://github.com/dwweiss/grayboxes/wiki/A.-Model-distribution#2-followers-versus-cooperators) relationships, see [Fig. 1](#figure-1-gray-box-model-comprising-theoretical-and-empirical-submodels). 

<br>

![](/dwweiss/coloredlids/blob/master/doc/fig/colored_boxes_top.png)

##### Figure 1: Gray box model comprising theoretical and empirical submodels

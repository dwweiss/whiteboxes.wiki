### Content

- [Transient heat transfer in pipe wall](#transient-heat-transfer-in-pipe-wall)

***

<!-- ==================================================================================== -->

## Transient heat transfer in pipe wall

This example demonstrates the 
<!-- 1. Use of the grayboxes.base._Base_ class -->
1. Discretization of a 1D transient heat conduction problem with Robin boundary conditions without a heat source
2. Finding the minimum number of grid points ensuring grid-independence of the numerical solution

#### Problem

A liquid with initial temperature _T_<sub>in,0</sub>&nbsp;=&nbsp;_T_<sub>out</sub> flows trough a pipe with initial wall temperature _T_<sub>wal,0</sub>&nbsp;=&nbsp;_T_<sub>out</sub> . The liquid temperature jumps from _T_(_x_<sub>in</sub> , _t_ = 0)&nbsp;=&nbsp;_T_<sub>out</sub> to T(_x_<sub>in</sub> , _t_ > 0) = _T_<sub>in</sub> . The transient response of the wall temperature is measured with a thermocouple on the outer wall surface. Wanted is an estimate of the time when the difference between outer surface temperature _T_<sub>wal,out</sub> and liquid temperature _T_<sub>in</sub> is less a given limit. 

#### Modeling

The heat transfer from the flowing liquid to the inner surface is considered by a Robin boundary condition. The inner heat transfer coefficient is estimated from the Nusselt number formula by Dittus-Boelter. The outer heat transfer by natural convection is also considered by a Robin boundary condition. This outer heat transfer coefficient is assumed to be constant.

From the conservation of energy follows:

            q_dot_in = q_dot_wal = q_dot_out

At inner surface:

            q_dot_in = alpha_in * (T_in - T_wal_in)
            q_dot_in = -lambda_wal * dT/dx_in
            dT/dx_in ~ (T[1] - T[0]) / (X[1] - X[0])

At outer surface:

            q_dot_out = alpha_out * (T_out - T_wal_out)
            q_dot_out = lambda_wal * dT/dx_out
            dT/dx_out ~ (T[-1] - T[-2]) / (X[-1] - X[-2])
            ([-1] is index of last element and [-2] of second last one)


           flowing
        <--liquid---> <-----------wall----------> <----gas---->
                     |///////////////////////////|
                     |///////////////////////////|
              forced |///  heat conduction  /////| natural
          convection |///////////////////////////| convection
                     |///////////////////////////|
            q_dot_in | q_dot_wal=-lambda*dT/dx   | q_dot_out
            -------> | ------>                   | -------->
                T_in | T_wal_in                  | T_out
            alpha_in | dT/dx_in=(T1-T0)/(X1-X0)  | alpha_out
                     |///////////////////////////|
                     |///////////////////////////|
               X[0]     X[1]              X[-2]     X[-1]
        +---------+--|--+---------------------+--|--+---------> x
                     |                           |
                   x_in                        x_out



    Discretisation:
        Explicit time discretisation in 1D space by means of finite
        differences. Discretisation for both cylindrical and Cartesian
        coordinates.

    # space step size
    dx = X[1] - X[0]

    # surface temperatures are mean of the values close to the surface,
    # [-1] is index of last array element and [-2] of second last element
    T_wal_in = (T_old[1] + T_old[0]) * 0.5
    T_wal_out = (T_old[-1] + T_old[-2]) * 0.5

    # heat flux density by convection from liquid or gas to inner or outer face
    q_dot_in = alpha_in * (T_in - T_wal_in)
    q_dot_out = alpha_out * (T_out - T_wal_out)

    # updates the old temperatures in the nodes outside the wall
    #   -heat flux by convective heat transfer equals heat flux by conduction
    #   -in wall: q_dot_in = alpha * (T - T_wal) = lambda_wal * dT/dx_wal
    T_old[0] = T_old[1] + q_dot_in * dx / lambda_wal
    T_old[-1] = T_old[-2] + q_dot_out * dx / lambda_wal
    for i in range(1, X.size-1):
        if not isCylinder:
            dT = Fo * ((T_old[i+1] - T_old[i]) - (T_old[i] - T_old[i-1]))
        else:
            x_e = 0.5 * (X[i+1] + X[i])
            x_w = 0.5 * (X[i] + X[i-1])
            dT = Fo * (x_e * (T_old[i+1] - T_old[i]) -
                       x_w * (T_old[i] - T_old[i-1])
                       ) / X[i]
        T[i] = T_old[i] + dT

    # updates actual temperatures in the nodes outside wall
    T[0] = T[1] + q_dot_in * dx / lambda_wal
    T[-1] = T[-2] + q_dot_out * dx / lambda_wal

#### Analysis

The parameter settings are given in [example_heat_pipe1d.py](https://github.com/dwweiss/coloredlids/blob/master/coloredlids/heat/example_heat_pipe1d.py#L175).

![](/dwweiss/coloredlids/blob/master/coloredlids/heat/effectOfSpaceStepSizeOnResponseTime.png)

###### Figure PW.1: Effect of space grid size on time response

<br>

![](/dwweiss/coloredlids/blob/master/coloredlids/heat/transientTemperatureTin100Tout20v10alphaOut5DT0.1Nx512.png)

###### Figure PW.2: Transient temperature (&alpha;<sub>out</sub>=5 W/(m<sup>2</sup>K), _N_,sub>x</sub>=512) 

#### Conclusion

- _h_-convergence is achieved at _N_ = 256
- After 2.08 s the temperature within the wall is equalized  



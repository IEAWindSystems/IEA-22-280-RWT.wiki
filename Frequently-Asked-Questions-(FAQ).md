# Questions

<details>
<summary><b><I>Are the values of the nacelle inertia correct? </i></b></summary>
Unfortunately we have a typo in Table 11 of the technical report. The values of Ixx, Iyy, and Izz for the line Nacelle no hub/yaw were reported wrong 

`Wrong 1.25E+07 1.62E+07 1.68E+07`

`Correct 1.12E+07 1.45E+07 1.46E+07`

Also, x TT should be negative, so -5.85m (the center of mass is upwind, toward the rotor)

The other values in Table 11, in the aeroelastic models, and in the windIO yaml are correct.


</details>

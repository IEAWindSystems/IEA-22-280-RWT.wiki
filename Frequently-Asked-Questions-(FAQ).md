# Questions

<details>
<summary><b><I>Are the values of the nacelle inertia correct? </i></b></summary>
Unfortunately we have a typo in Table 11 of the technical report. The values of Ixx, Iyy, and Izz for the line Nacelle no hub/yaw were reported wrong 

`Wrong 1.25E+07 1.62E+07 1.68E+07`

`Correct 1.12E+07 1.45E+07 1.46E+07`

Also, x TT should be negative, so `-5.85m` (the center of mass is upwind, toward the rotor)

The other values in Table 11, in the aeroelastic models, and in the windIO yaml are correct.

</details>



<details>
<summary><b><I>Are the values of tower/monopile diameters realistic? </i></b></summary>
We have received feedback that the state of the art of the maximum diameter at the top of the monopile is between 8 and 9 meters. The limit is imposed by limitations in the drilling equipment. Monopiles can be wider at the base, but at the top today should not exceed 9m. That also translates to maximum outer diameters for the tower of 9m (unless an unusual conical transition is used). The IEA22 adopts a constant outer diameter on the monopile and at tower base of 10m, see Figure 32 in the technical report, and it's therefore outside of what is possible today by 1 m.

</details>


<details>
<summary><b><I>Is the floating tower too light? </i></b></summary>
Yes, we have been told so and we are planning a redesign. Currently, floating and fixed-bottom towers are identical. However, loads in floating are higher and a new tower is needed.

</details>

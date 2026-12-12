# İbrahim Kaan Türkmen

## Power Electronics and Hardware Design

I studied Energy Systems Engineering at Yalova University. My main interests are power electronics and hardware design. I like to start with the circuit equations, then see how component choices and PCB layout affect losses, temperature and control.

[Engineering portfolio (PDF)](docs/Ibrahim_Kaan_Turkmen_Portfolio.pdf)

## Research and industry experience

As a TÜBİTAK 1505 scholarship holder, I worked on CFD models of syngas flow through porous media for a dimethyl ether synthesis project. At Aygaz, I modeled an LPG leak and worked on technical drawings, dimensional tolerances and bills of materials.

I use KiCad for circuit and PCB design, Python and MATLAB/Simulink for analysis, and ANSYS Fluent, SpaceClaim and AutoCAD for flow studies and mechanical drawings.


## Selected projects

### [Temperature-controlled fan driver](https://github.com/kaanturkmenn/LM393-Analog-Fan-Controller/tree/main/RevJ)

**September 2026** · LM393 · Rev J

I used positive feedback to keep the fan running as the sensor cools through 40 °C. The model gives 39.99 °C on heating and 39.17 °C on cooling. In Rev J, the second comparator detects a broken sensor lead and commands the fan on.

<img src="docs/Fan_Controller.png" width="450" alt="LM393 fan controller in KiCad">

[Design paper](docs/LM393_RevJ.pdf)

### [10 W buck converter](https://github.com/kaanturkmenn/LM5088-Buck-Converter)

**December 2026** · LM5088-2 · Rev B

I compared two shunts at 1,024 operating and component tolerance combinations. The 30 mΩ shunt fell short at full load in 256 cases. With 25 mΩ, the model showed enough headroom in every case, at the cost of a higher potential fault current.

![LM5088 assembly](https://raw.githubusercontent.com/kaanturkmenn/LM5088-Buck-Converter/main/docs/assembly.png)

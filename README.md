# İbrahim Kaan Türkmen

I'm based in Istanbul and studied Energy Systems Engineering at Yalova University. My main interest is power electronics, particularly rectifiers, inverters, DC–DC converters and motor drives. I like working out where a circuit loses power and how those losses affect component selection and cooling.

[Engineering portfolio (PDF)](docs/Ibrahim_Kaan_Turkmen_Portfolio.pdf)

## [10 W buck converter](https://github.com/kaanturkmenn/LM5088-Buck-Converter)

At 12 V, a 30 mΩ shunt seemed to leave enough room for a 2 A load. At 14 V, with the inductance and switching frequency near their lower limits, the calculated current limit fell below the peak current. I compared two shunts across 1,024 combinations of operating conditions and component tolerances and chose 25 mΩ for the second revision.

[<img src="https://raw.githubusercontent.com/kaanturkmenn/LM5088-Buck-Converter/main/docs/assembly.png" width="520" alt="KiCad rendering of the LM5088-2 board">](https://github.com/kaanturkmenn/LM5088-Buck-Converter)

## Temperature-controlled fan driver

The question here was how to keep a 12 V fan from switching on and off repeatedly around 40 °C. I used a 10 kΩ NTC thermistor and an LM393 comparator with positive feedback. For the revised potentiometer setting, my calculations put the switching points at 39.99 °C on heating and 39.17 °C on cooling.

<img src="docs/Fan_Controller.png" width="450" alt="KiCad rendering of the analog fan controller">

Both boards are KiCad designs. The figures above come from calculations and simulations. I haven't tested the boards on the bench.

## Research and industry experience

As a TÜBİTAK 1505 scholarship holder, I worked on CFD models of syngas flow through porous media for a dimethyl ether synthesis project. At Aygaz, I modeled an LPG leak and worked on technical drawings, dimensional tolerances and bills of materials.

I use KiCad for circuit and PCB design, Python and MATLAB/Simulink for analysis, and ANSYS Fluent, SpaceClaim and AutoCAD for flow studies and mechanical drawings.

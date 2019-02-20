Bootstrap capacitor is a technique to bring enough voltage to the gate of a MOSFET-N high side of a bridge so it opens.

# The problem to solve:

Let’s take a [Buck converter](https://en.m.wikipedia.org/wiki/Buck_converter) as running example. This is a near-ideal circuit based on a N channel MOSFET:

![Bootstrap capacitor example with Buck dc-to-dc converter and a MOSFET-N](https://raw.githubusercontent.com/jean-michel-gonet/rc-to-dc-motor-controller/master/documentation/bootstrap-capacitor-buck-dc-to-dc-converter-mosfet-n.png)

MOSFET transistors are commonly used as a switch because when they’re on their resistance, _Rds(on)_, is very low. And, among those, the N channel MOFET are preferred over P channel because they are cheaper, stronger and can lead more current.

The catch is that, for a N channel MOSFET to open, the gate has to be at a higher voltage than the source. But source voltage is very close to power voltage because, when turned on, a MOSFET has very little resistance between drain and source. As a consequence, the gate voltage has to be above power voltage.

![Bootstrap capacitor example with Buck dc-to-dc converter and a MOSFET-N - The voltage of the gate has to be higher than the source](https://raw.githubusercontent.com/jean-michel-gonet/rc-to-dc-motor-controller/master/documentation/bootstrap-capacitor-buck-dc-to-dc-converter-mosfet-n-high-side.png)

This is what the bootstrap circuitry does - it pushes the gate voltage way above the power voltage.

# The basic circuit

![Bootstrap capacitor example with buck dc-to-dc converter MOSFET-N - how it works](https://raw.githubusercontent.com/jean-michel-gonet/rc-to-dc-motor-controller/master/documentation/bootstrap-capacitor-buck-dc-to-dc-converter-mosfet-n-how-it-works.png)

h1. Sizing the components

h1. Using a totem pole configuration

h1. The high and low side driver

Alternatively, if you don't want to compromise high speed with current loss, or you don't want to have too many components to place on your PCB, you can use an integrated circuit called _high and low side driver_:
- IR2301PBF - https://ch.farnell.com/fr-CH/infineon/ir2301pbf/driver-de-mosfet-hi-low-side/dp/1023254
- L6385E - https://ch.farnell.com/fr-CH/stmicroelectronics/l6385e/driver-de-mosfet-igbt-600v-0-65a/dp/2311300

Bootstrap capacitor is a technique to bring enough voltage to the gate of a MOSFET-N high side of a bridge so it opens.

h1. The problem to solve:

- N channel MOSFET are cheaper, stronger and can lead more current that their P channel MOSFET.
- For a N channel MOSFET to open, the gate has to be at a higher voltage than the source.
- But source voltage is very close to power voltage because, when turned on, a MOSFET has very little resistance between drain and source.
- As a consequence, the gate voltage has to be above power voltage.

This is what the bootstrap circuitry does - it pushes the gate voltage way above the power voltage.

h1. The basic circuit

h1. D
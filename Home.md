This is the journal I'm keeping while building this little project. I'm not writing it from top to bottom. Rather, I go up and down, refining my ideas as they become more mature. The point of having the journal is firstly to keep ideas clear in my messy head, because writing forces you to at least try to have a coherent discourse. It is also useful for future references to keep all drawings, parts id, photos and decision rationales in one place that wont disappear if I loose my computer. 

# Objectives
The main objective of this project is **to radio control Meccano contraptions with 6V to 12V dc motors and standard stuff that you can buy in any [RC model shop](https://duckduckgo.com/?q=rc+model+shop&t=ffab&atb=v153-3_p&iax=images&ia=images)**

## Requirements
Meccano builders are used to 12V batteries and DC motors controlled with electromechanical relays. In contrast, RC model standards are 5V radio receptors and PWM controlled servos. In consequence, the requirements are the following:
 * Functional:
   * Use a standard radio control transmitter and receiver.
   * Accept indefinite and extensible number of channels.
   * Mixing DC motors and servos.
 * Non - functional:
   * 12V to 5V DC to DC 5A current conversion - required to power the radio control receiver plus several several servos. Meccano parts are made of metal and are quite heavy, so servos will be in heavy duty.
   * DC motor can consume up to 10Amp.
   * The custom modules are the only non-standard parts. Any other accessory has to be easily acquired in a radio control or Meccano shop.

# Core idea
My first step in designing an electronic solution (or of any kind, actually) is to come up with the core idea, the 1 sheet sketch that for me represents what I'm trying to do:

![A modular Radio Control to DC motor controller](https://raw.githubusercontent.com/jean-michel-gonet/rc-to-dc-motor-controller/master/documentation/rc-to-dc-motor-controller-concept-v1.jpg)

# Technical stack
I'm going to use the following technical stack:

 * PIC from _Microchip_, because it happens to be the micro-controllers family I know best.
 * Community edition of MPLabX from _Microchip_, because it is the logical consequence of using PIC microcontrollers.
 * EasyEDA, because this is an open source project, and anyone can open an account there for free.

# Generic conception of (P) Module

The only task for the (P) module is to convert 12V DC into 5V DC (oh, and, say, would it be possible to work also with 6V?). This is called a step down dc to dc converter, and there are thousands of them in the internet. Why building one, then? Because we need a converter that is Meccano standard on one side, and radio control standard on the other side.

So, custom converter it is. Still, we can use a [power switching regulator like the MAX16955](https://www.maximintegrated.com/en/products/power/switching-regulators/MAX16955.html) to simplify our design:

![MAX16955: Typical Operating Circuit](https://www.maximintegrated.com/en/images/qv/7003.gif)

Calculations:
 * Inductance: To calculate the inductance value, I used this [online switching converter calculator](https://www.daycounter.com/Calculators/Switching-Converter-Calculator.phtml) with the following specifications:
   * Input voltage: 12V
   * Output voltage: 5V
   * Output current: 10A (yes, that's double than our specification, but this is only a prototype).
   * Frequency: 200kHz (it is the working frequency of the MAX16955)
   * Output voltage ripple: 2%
   * Inductor Current Ripple: 30% (from MAX16955 specification, page 16 - _A good compromise between size and loss is a 30% peak-to-peak ripple current to average-current ratio_).
   * **Inductance value: 4.2µH**
 * Rsense: In page 17, the specification instructs to _Dimension Rsense so the maximum current (10A) induces a voltage of 72mV across Rsense_. That would be R = 72*10^-3 / 10 = 0.0072Ω. Power consumption will be of maximum 10A * 72mV = 0.72W.
 * Bootstrapping capacitor: In page 21, _Ideally the bootstrap capacitance should be at least nine times the gate capacitance_. Well, then I need to choose a MOSFET N first.

Components:
 * Inductance: https://ch.farnell.com/fr-CH/wurth-elektronik/744750530047/inductance-4-7uh-11-8a-20-radial/dp/2493151
 * Rsense: My usual provider has no traversing resistor between 0.005Ω and 0.01Ω, so I choose the latter. It will limit my current at 7.2A, but this is still plenty (our requirement was 5A) - https://ch.farnell.com/fr-CH/international-resistive/lob1-r010-flf/current-sense-resistor-0-01-ohm/dp/1499404
 * MOSFET: In low voltage applications, Rdson resistance is the primordial characteristic of the transistors. In prototyping I prefer traversing devices, so I settle for IRLB3813PBF because of its 0.001Ω (10 times less than the Rsense!): https://ch.farnell.com/fr-CH/infineon/irlb3813pbf/mosfet-n-ch-30v-190a-to220/dp/1740786
 * Bootstrap capacitor: The gate charge of the IRLB4813 is 86nC. The bootstrap capacitor should be 10x as big, so its value should be in the region of 1µC.
 * Bootstrap diode: Any small signal Schottky diode would do, for example the BAT48 - https://ch.farnell.com/fr-CH/stmicroelectronics/bat48/diode-schottky-petits-signaux/dp/9801472

Compensation design (see page 19 of MAX16955 datasheet):
* Initial calculations: GAINmoddc ≈ gmc * Rload;
  * gmc = 1 / (Avcs * Rdc)
  * Rdc is the DC-resistance of the inductor or the  current-sense resistor in Ω: Rsense = 0.01Ω
  * Avcs is  the  voltage gain of the current-sense amplifier and is typically 11V/V
  * So: gmc = 1 / (11 * 0.01) = 9.09
  * Vload = 5V, Iload = 10A, Rload * Iload = Vload ==> Rload = 0.5Ω
  * Finally: GAINmoddc = 4.55
* Fpmod: 
  * Fpmod = 1 / (2*pi * Cout * Rload)
  * Cout = 220µF
  * Rload we calculated before as 0.5Ω
  * Therefore: Fpmod = 1446 Hz
* Fc:
  * The loop-gain crossover frequency (fC) should be set below 1/5 the switching frequency and much higher than Fpmod:
  * Fc = 200kHz / 5 = 50kHz.
  * 50Khz is 30x higher than Fpmod.
* Fzmod: 
  * Fzmod = 1 / (2*pi * esr * Cout)
  * ESR (Equivalent series resistance of the capacitor):
    * Choosing a capacitor: https://ch.farnell.com/fr-CH/rubycon/50zl220mefc10x16/condensateur-220-f-50v-20/dp/1144714
    * According to datasheet: ESR = 0.042Ω
  * Fzmod = 17225 Hz
* Therefore: Fzmod < Fc
* So:
  * Rc = Vout * Fc / (gmea * Vfb * GAINmodfc * fzmod)
  * gmea = 2500µs
  * GAINmodfc = GAINmoddc * (Fpmod / Fzmod)
  * GAINmodfc = 4.55 * (1446 / 17225) = 0.38
  * Vfb = 1V typical
  * Rc = 5 * 50*10^3 / (2500*10^-6 * 1 * 0.38 * 17225) = 15.2kΩ
  * Cc = 1 / (2*pi * Fpmod * Rc) = 1 / (2*pi * 1446 * 15.2*10^3) = 7.2nF
  * Cf = 1 / (2*pi * Fzmod * Rc) = 1 / (2*pi * 17225 * 15.2*10^3) = 607pF

I would be extremely worried of the above calculations because I have no real understanding of them. Fortunately, _Maxim_ provides an [Evaluation Kit for the MAX16955](https://www.maximintegrated.com/en/products/power/switching-regulators/MAX16955EVKIT.html), and the public datasheet shows the schematics in page 4. The _Rc_ and _Cc_ values are very close to my own results, and I'm going to trust myself for the optional Cf. 

Connectors: Meccano builders seem to be fond of those green screw terminals. Their technical name is _PCB terminal block, Wave soldering, Screw connection with tension sleeve_:

![PCB terminal block, Wave soldering, Screw connection with tension sleeve](https://raw.githubusercontent.com/jean-michel-gonet/rc-to-dc-motor-controller/master/documentation/3041440-40.jpg)

 * 2 poles: https://ch.farnell.com/phoenix-contact/1729128/bornier-sur-ci-2v-5-08mm/dp/3041440
 * 3 poles: https://ch.farnell.com/camdenboss/ctbp0508-3/bornier-fil-a-carte-3-voies-16awg/dp/2668642

For my prototype I'm using a [perfboard](https://en.wikipedia.org/wiki/Perfboard) with 2.54mm grid, but MAX16955 is only available in TSSOP16 package:
 * This is my first attempt at SMB. I'm following this method: https://jeelabs.org/book/1513c/
 * TSSOP16 to DIP16 adapter: https://ch.farnell.com/fr-CH/aries/lcqt-tssop16/adaptateur-ci-16-tssop-dip-2-54mm/dp/2476038
 * Extra fine soldering tip: https://ch.farnell.com/ersa/0102pdlf02-sb/panne-conique-0-2mm/dp/1203966
 * Bent tweezers (what is the difference between cheap and expensive ones?): https://ch.farnell.com/fr-CH/duratool/1pk-104t-f/pince-brucelle/dp/3127588
 * Soldering flux: https://www.conrad.ch/fr/stylo-a-flux-de-brasage-stannol-x33s-07i-conditionnement-10-ml-f-sw-23-2509032.html

# Prototype of (P) Module
I'm just implementing the typical application proposed in page 1 of the MAX16955 datasheet.
* I need to create a [new component](https://docs.easyeda.com/en/SchematicLib/SchLib-Create/index.html) for the MAX16955, as I can't find it in the libraries.

 
# Prototyping (C) Module

Micro-controller: PIC18F25K22, because I know it well.
High and low side driver: 


Connectors:
* The RC receiver is connected to the (C) module via a standard servo extension cable like this one: https://www.amazon.com/RCmall-Servo-Extension-Cable-Futaba/dp/B01MQPCLPT. 
  * To plug the servo extension cable I'm going to use a Molex 3 poles, right angle header: https://ch.farnell.com/fr-CH/molex/90121-0763/connect-header-3-voies-1-rangee/dp/9733450
* To connect the 12V DC Motor I'm using the same 2 pole and 3 pole green connectors with screws:
Connectors: Meccano builders seem to be fond of those green screw terminals. Their technical name is _PCB terminal block, Wave soldering, Screw connection with tension sleeve_:
  * 2 poles: https://ch.farnell.com/phoenix-contact/1729128/bornier-sur-ci-2v-5-08mm/dp/3041440
  * 3 poles: https://ch.farnell.com/camdenboss/ctbp0508-3/bornier-fil-a-carte-3-voies-16awg/dp/2668642

# Initial notes:
- Use BJT for small driver transistors. Here's why: https://oscarliang.com/bjt-vs-mosfet/
- Possible MOSFET, if you dare to use SSC - 100A, 1.4V, 750µΩ rds, 1.16CHF:
  - https://ch.farnell.com/fr-CH/nexperia/psmn0r9-25ylc-115/mosfet-canal-n-25v-100a-lfpak/dp/1895396
- A cheap motor: https://ch.farnell.com/fr-CH/multicomp/mm28/moteur-miniature-2-4-4-5v/dp/599128
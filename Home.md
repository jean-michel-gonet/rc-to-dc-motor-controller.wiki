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

[DC to DC converter with max16955 schematic](https://raw.githubusercontent.com/jean-michel-gonet/rc-to-dc-motor-controller/master/documentation/max16955-dc-to-dc-converter-buck-schematic.png)
 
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
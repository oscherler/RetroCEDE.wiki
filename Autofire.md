## Idea

Try using an Arduino Nano to create an autofire similar to the Mad Catz Street Fighter IV Tournament Edition. It needs:

* An input and an output for each button to autofire;
* A few pre-defined firing speeds (e.g. 30 Hz, 15 Hz, 10 Hz);
* A button to activate autofire;
* A way to temporarily disable it (for when you are in the menus);
* Some means of feedback, like LEDs or a tiny display;
* Same autofire for both players is sufficient.

## Design

* Add a transistor between the button and the ground, or a bilateral switch (e.g. a 4066 quad bilateral switch);
* When autofire is disabled, the gate is up and the transistor has no effect;
* When autofire is enabled, the gate is modulated by the Arduino;
* While programming the autofire, set the gate down so the button presses don’t have a parasitic effect in the game or menus;
* If a display is used, the autofire could let you select from presets saved per game;
* If the Arduino is connected via USB, scripts in Batocera could enable the presets automatically when the game is launched.

## Links

* https://atariage.com/forums/topic/249361-schematic-for-a-rapid-fire-turbo-button/
    * http://blog.3b2.sk/igi/post/Tipy-a-triky-014-AutoFire-pre-joystick-Joystick-AutoFire-Tips-tricks.aspx

        ![](https://github.com/oscherler/RetroCEDE/blob/master/wiki/images/autofire/atariage.gif)

    * http://www.ohmslawcalculator.com/555-astable-calculator
    * https://www.electronics-tutorials.ws/waveforms/555_oscillator.html
    * http://www.playvectrex.com/vectech/autofire.txt

* https://forums.arcade-museum.com/showthread.php?t=417225

    ![](https://github.com/oscherler/RetroCEDE/blob/master/wiki/images/autofire/arcade_museum_jamma.jpg)

    * https://www.circuitlab.com/circuit/by856p7ucs3w/defender_rapid_fire/

        ![](https://github.com/oscherler/RetroCEDE/blob/master/wiki/images/autofire/arcade_museum_defender.png)

    * https://wiki.arcadeotaku.com/w/Passive_Autofire

        ![](https://github.com/oscherler/RetroCEDE/blob/master/wiki/images/autofire/arcade_museum_passive.jpg)

* https://forum.arcadeotaku.com/viewtopic.php?f=3&t=8628

* https://shmups.system11.org/viewtopic.php?f=6&t=16211&sid=d6eac3be8a851af19f8755ce397a8c1e&start=0

    ![](https://github.com/oscherler/RetroCEDE/blob/master/wiki/images/autofire/system11_arcadiatech_03.jpg)

    ![](https://github.com/oscherler/RetroCEDE/blob/master/wiki/images/autofire/system11_arcadiatech_04.jpg)

    * http://members.optusnet.com.au/eviltim/rapidfire/rapidfire.html

        ![](https://github.com/oscherler/RetroCEDE/blob/master/wiki/images/autofire/system11_rapidfire.png)

        ![](https://github.com/oscherler/RetroCEDE/blob/master/wiki/images/autofire/system11_rapidfire2.png)

* https://www.youtube.com/watch?v=DOF_CZoSF5g
    * https://www.youtube.com/watch?v=wbAcy5VHcTc

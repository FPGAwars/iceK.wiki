[![](https://github.com/FPGAwars/iceK/raw/main/wiki/Logo/iceK-banner.png)](https://github.com/FPGAwars/iceK/wiki) 
------

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/intro-00.jpg)  

# Contents
* [Introduction](#introduction)  
* [Turning ON LEDs](#turning-on-leds)  
  * [Alhambra II](#alhambra-ii)  
    * [Example: 01-One-LED](#example-01-one-led)  
    * [Example: 02-Two-LEDs](#example-02-two-leds)  
  * [IceStick](#icestick)  
    * [Example: 01-One-LED](#example-01-one-led-1)  
    * [Example: 02-Two-LEDs](#example-02-two-leds-1)  
  * [TinyFPGA](#tinyfpga)  
    * [Example: 01-One-LED](#example-01-one-led-2)  
  * [IceBreaker](#icebreaker)  
    * [Example: 01-One-LED](#example-01-one-led-3)  
    * [Example: 02-Two-LEDs](#example-02-two-leds-2)  
  * [Nandland Go Board](#nandland-go-board)  
    * [Example: 01-One-LED](#example-01-one-led-4)  
    * [Example: 02-Two-LEDs](#example-02-two-leds-3)  
  * [Icezum Alhambra](#icezum-alhambra)  
    * [Example: 01-One-LED](#example-01-one-led-5)  
    * [Example: 02-Two-LEDs](#example-02-two-leds-4)  
  * [Mystorm BlackIce](#mystorm-blackice)  
    * [Example: 01-One-LED](#example-01-one-led-6)  
    * [Example: 02-Two-LEDs](#example-02-two-leds-5)  
  * [Lattice-ICE40-HX8K Breakout board](#lattice-ice40-hx8k-breakout-board)  
    * [Example: 01-One-LED](#example-01-one-led-7)  
    * [Example: 02-Two-LEDs](#example-02-two-leds-6)  
  * [Latice iCE40UP Breakout board](#lattice-ice40up-breakout-board)  
    * [Example: 01-One-LED](#example-01-one-led-8)  
    * [Example: 02-Two-LEDs](#example-02-two-leds-7)  
  * [Radiona ULX3S-12F](#radiona-ulx3s-12f)  
    * [Example: 01-One-LED](#example-01-one-led-9)  
    * [Example: 02-Two-LEDs](#example-02-two-leds-8)  
  * [Fomu](#fomu)  
    * [Example: 01-One-LED](#example-01-one-led-10)  
    * [Example: 02-Two-LEDs](#example-02-two-leds-9)  
  * [IceSugar-1.5](#icesugar-15)  
    * [Example: 01-One-LED](#example-01-one-led-11)  
    * [Example: 02-Two-LEDs](#example-02-two-leds-10)  
* [Testing in another boards](#testing-in-another-boards)  
 

# Introduction

The **iceK collection** includes some **examples** for **testing the blocks** with different **boards**. These examples can also be used for testing the boards with icestudio, as the examples are very simple. Therefore, if it is the **first time** you are using icestudio with you board these examples could be a **good starting point**

**Constant are very important!** Specially the **bit constant**! With them we can create our first "hello world" circuit for turning on LEDs!

# Turning on LEDs

Examples on how to use **constants** for turning LEDs on and off

## Alhambra II  

Examples for the **Alhambra II Board**

### Example: 01-One-LED

* **File**: [01-One-LED.ice](https://github.com/FPGAwars/iceK/raw/main/examples/01-Turn-on-LEDs/Alhambra-II/01-One-LED.ice)  

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Alhambra-II/Example-01-01-2.png)

The LED 0 is turned on

* **Result**:

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Alhambra-II/Example-01-01.png)  

### Example: 02-Two-LEDs

* **File**: [02-Two-LEDs.ice](https://github.com/FPGAwars/iceK/raw/main/examples/01-Turn-on-LEDs/Alhambra-II/02-Two-LEDs.ice)  
  
![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Alhambra-II/Example-01-02.png)

The LEDs 0 and 1 are turned on

* **Result**:

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Alhambra-II/Example-01-02-2.png)  

## IceStick

Examples for the **iceStick Board**

### Example: 01-One-LED

* **File**: [01-One-LED.ice](https://github.com/FPGAwars/iceK/raw/main/examples/01-Turn-on-LEDs/iceStick/01-One-LED.ice)  

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/iceStick/Example-01-01-1.png)

* **Result**: The LED D1 (red) is turned on

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/iceStick/Example-01-01-2.png)  

### Example: 02-Two-LEDs

* **File**: [02-Two-LEDs.ice](https://github.com/FPGAwars/iceK/raw/main/examples/01-Turn-on-LEDs/iceStick/02-Two-LEDs.ice)  

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/iceStick/Example-01-02-1.png)

* **Result**: The LEDs D1 and D2 are turned on

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/iceStick/Example-01-02-2.png)  

## TinyFPGA

### Example: 01-One-LED

* **File**: [01-One-LED.ice](https://github.com/FPGAwars/iceK/raw/main/examples/01-Turn-on-LEDs/tinyFPGA/01-One-LED.ice)  

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/TinyFPGA/Example-01-01-1.png)  

* **Result**: The LED is turned on

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/TinyFPGA/Example-01-01-2.png)  

## IceBreaker

### Example: 01-One-LED

The **LEDs G** and **R** of the iceBreaker board work with **negative logic**. The **constant 0** is used for **turning the LED on** and the **constant 1** por **turning it off**

* **File**: [01-One-LED.ice](https://github.com/FPGAwars/iceK/raw/main/examples/01-Turn-on-LEDs/iceBreaker/01-One-LED.ice)  

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/iceBreaker/Example-01-01-1.png)

* **Result**: The LED is turned on

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/iceBreaker/Example-01-01-2.png)  

### Example: 02-Two-LEDs

* **File**: [02-Two-LEDs.ice](https://github.com/FPGAwars/iceK/raw/main/examples/01-Turn-on-LEDs/iceBreaker/02-Two-LEDs.ice)  

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/iceBreaker/Example-01-02-1.png)  

* **Result**: The LEDs G and R are turned on

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/iceBreaker/Example-01-02-2.png) 

## NandLand Go Board

### Example: 01-One-LED  

* **File**: [01-One-LED.ice](https://github.com/FPGAwars/iceK/raw/main/examples/01-Turn-on-LEDs/Nandland-Go-board/01-One-LED.ice)  

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/NandLand-Go-Board/Example-01-01-1.png)  

* **Result**: The LED D1 (green) is turned on

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/NandLand-Go-Board/Example-01-01-2.png)

### Example: 02-Two-LEDs  

* **File**: [02-Two-LEDs.ice](https://github.com/FPGAwars/iceK/raw/main/examples/01-Turn-on-LEDs/Nandland-Go-board/02-Two-LEDs.ice)  

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/NandLand-Go-Board/Example-01-02-1.png)  

* **Result**: The LEDs D1 and D2 are turned on

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/NandLand-Go-Board/Example-01-02-2.png) 


## Icezum Alhambra

### Example: 01-One-LED  

* **File**: [01-One-LED.ice](https://github.com/FPGAwars/iceK/raw/main/examples/01-Turn-on-LEDs/IceZum-Alhambra/01-One-LED.ice)  

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Icezum-Alhambra/Example-01-01-1.png)  

* **Result**: The LED0 is turned on

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Icezum-Alhambra/Example-01-01-2.png)  

### Example: 02-Two-LEDs  

* **File**: [02-Two-LEDs.ice](https://github.com/FPGAwars/iceK/raw/main/examples/01-Turn-on-LEDs/IceZum-Alhambra/02-Two-LEDs.ice)  

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Icezum-Alhambra/Example-01-02-1.png)  

* **Result**: The LEDs 0 and 1 are turned on

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Icezum-Alhambra/Example-01-02-2.png)  

## Mystorm BlackIce

### Example: 01-One-LED  

* **File**: [01-One-LED.ice](https://github.com/FPGAwars/iceK/raw/main/examples/01-Turn-on-LEDs/MyStorm-BlackIce/01-One-LED.ice)  

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/MyStorm-Blackice/Example-01-01-1.png)  

* **Result**: The LED1 (blue) is turned on

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/MyStorm-Blackice/Example-01-01-2.png)  


### Example: 02-Two-LEDs  

* **File**: [02-Two-LEDs.ice](https://github.com/FPGAwars/iceK/raw/main/examples/01-Turn-on-LEDs/MyStorm-BlackIce/02-Two-LEDs.ice)  

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/MyStorm-Blackice/Example-01-02-1.png)  

* **Result**: The LED1 (blue) and LED2 (green) are turned on

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/MyStorm-Blackice/Example-01-02-2.png)  

## Lattice iCE40-HX8K Breakout Board

### Example: 01-One-LED  

* **File**: [01-One-LED.ice](https://github.com/FPGAwars/iceK/raw/main/examples/01-Turn-on-LEDs/iCE40HX8K-Breakout/01-One-LED.ice)  

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/iCE40HX8K-Breakout/Example-01-01-1.png)  

* **Result**: The LED0 (D9) is turned on

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/iCE40HX8K-Breakout/Example-01-01-2.png)  


### Example: 02-Two-LEDs  

* **File**: [02-Two-LEDs.ice](https://github.com/FPGAwars/iceK/raw/main/examples/01-Turn-on-LEDs/iCE40HX8K-Breakout/02-Two-LEDs.ice)  

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/iCE40HX8K-Breakout/Example-01-02-1.png)  

* **Result**: The LED0 (D9) and LED1 (D8) are turned on

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/iCE40HX8K-Breakout/Example-01-02-2.png)  

## Lattice iCE40UP Breakout Board

### Example: 01-One-LED  

* **File**: [01-One-LED.ice](https://github.com/FPGAwars/iceK/raw/main/examples/01-Turn-on-LEDs/iCE40UP-Breakout/01-One-LED.ice)  

For turning the **RGB LED** the **red component** should be **activated** and the **green and blue** components **deactivated**. As the RGB led works with **negative logic**, a **0 bit** should be placed on the Red output, and a **1 bit** on the Green and Blue outputs

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/iCE40UP-Breakout/Example-01-01-1.png)  

* **Result**: The RGB LED is turned red

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/iCE40UP-Breakout/Example-01-01-2.png)  


### Example: 02-Two-LEDs  

* **File**: [02-Two-LEDs.ice](https://github.com/FPGAwars/iceK/raw/main/examples/01-Turn-on-LEDs/iCE40UP-Breakout/02-Two-LEDs.ice)  

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/iCE40UP-Breakout/Example-01-02-1.png)  

* **Result**: The RGB LED is turned yellow because the red and green components are activated

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/iCE40UP-Breakout/Example-01-02-2.png)  

## Radiona ULX3S-12F

### Example: 01-One-LED  

* **File**: [01-One-LED.ice](https://github.com/FPGAwars/iceK/raw/main/examples/01-Turn-on-LEDs/Radiona-ULX3S-12F/01-One-LED.ice)  

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Radiona-ULX3S-12F/Example-01-01-1.png)  

* **Result**: The LED0 (D0) is turned on

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Radiona-ULX3S-12F/Example-01-01-2.png)  


### Example: 02-Two-LEDs  

* **File**: [02-Two-LEDs.ice](https://github.com/FPGAwars/iceK/raw/main/examples/01-Turn-on-LEDs/Radiona-ULX3S-12F/02-Two-LEDs.ice)  

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Radiona-ULX3S-12F/Example-01-02-1.png)  

* **Result**: The LEDs 0 and 1 (D0 and D1) are turned on

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Radiona-ULX3S-12F/Example-01-02-2.png)  

## Fomu

### Example: 01-One-LED  

For turning the **RGB LED** Green, the **green component** should be **activated** and the **red and blue** components **deactivated**. As the RGB led works with **negative logic**, a **0 bit** should be placed on the Gree output, and a **1 bit** on the Red and Blue outputs

Also the **USB signals** should be set to "0"

* **File**: [01-One-LED.ice](https://github.com/FPGAwars/iceK/raw/main/examples/01-Turn-on-LEDs/Fomu/01-One-LED.ice)  

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Fomu/Example-01-01-1.png)  

* **Result**: The RBG LED turns green

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Fomu/Example-01-01-2.png)  


### Example: 02-Two-LEDs  

* **File**: [02-Two-LEDs.ice](https://github.com/FPGAwars/iceK/raw/main/examples/01-Turn-on-LEDs/Fomu/02-Two-LEDs.ice)  

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Fomu/Example-01-02-1.png)  

* **Result**: 

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Fomu/Example-01-02-2.png)  

## iCESugar-1.5

### Example: 01-One-LED  

* **File**: [01-One-LED.ice](https://github.com/FPGAwars/iceK/raw/main/examples/01-Turn-on-LEDs/iCESugar-1.5/01-One-LED.ice)  

For turning the **RGB LED** Red, the **red component** should be **activated** and the **Green and blue** components **deactivated**. As the RGB led works with **negative logic**, a **0 bit** should be placed on the red output, and a **1 bit** on the Green and Blue outputs

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/iCESugar-1.5/Example-01-01-1.png)  

* **Result**: The RGB LED is turned red

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/iCESugar-1.5/Example-01-01-2.png)  


### Example: 02-Two-LEDs  

* **File**: [02-Two-LEDs.ice](https://github.com/FPGAwars/iceK/raw/main/examples/01-Turn-on-LEDs/iCESugar-1.5/02-Two-LEDs.ice)  

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/iCESugar-1.5/Example-01-02-1.png)  

* **Result**: The RGB LED turns magenta

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/iCESugar-1.5/Example-01-02-2.png)  

# Testing in another boards

If you want to test the examples in another **boards not mentioned here**, but **supported in Icestudio** just follow these steps:

1. **Select your board** from the **Select/Board** menu
2. Make sure the **iceK collection is installed** and selected in Icestudio
3. **Choose an example for another board** from the **File/Examples/01-Turn-on-LEDs menu**
4. A pop up window will be shown asking you to load the example for board it was designed or **convert it** to the one you have selected. **Click on convert**. In this example, the current selected board is UPDuino v.3.0, and the examples opened was designed for the Alhambra II board:

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Examples-select-1.png)

5. **The example is open** BUT the **output pins** will be in **blank**, with the name **NULL** or with an aleatory chosen pin. This means that you have to **select first which pins** you want to use in your board (every board has different pins, so sometimes it is not possible to automatically convert from one board to another). It should be **done manually by the user**

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Examples-select-2.png)

6. If you do not select the pins, an **error message** will be shown. It is encouraged to always select manually the pins, for the safe side

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Examples-select-3.png)

-------
[![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Logos/fgpawars-banner.svg)](https://fpgawars.github.io/)


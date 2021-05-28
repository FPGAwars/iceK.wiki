![](https://github.com/FPGAwars/iceK/raw/main/wiki/Logo/iceK-collection-github.png)

# Contents

* [Introduction](#introduction)  
* [Examples](#examples)  
  * [Turning on a LED](#turning-on-a-led)  
  * [Turning on two LEDs](#turning-on-two-leds)  
  * [1-bit generic constant](#1-bit-generic-constant)  
  * [4-bit Generic constant](#4-bit-generic-constant)  
* [Translations](#translations)  
* [Organization of the collection](#organization-of-the-collection)  
* [Creating new constants](#creating-new-constants)  



# Introduction

In this collection you will find **constant values** of different sizes, including **Bits**, for using in your digital circuits for opensource FPGAs created with [icestudio](https://icestudio.io/)

These are examples of such constants:

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/intro-01.svg)

# Examples

You can find some **examples** tested for different boards in the icestudio **File/Examples** menu, once this collection has been **selected** (*Select/Collection/iceK*). Just **open the example** and **upload** directly to your board

You can see more details on how to test the examples for diferent boards on this section: [Testing the examples](https://github.com/FPGAwars/iceK/wiki/Testing-the-Examples)

All the examples are also located in the folder **examples** in this repo

## Turning on a LED

The 1-bit constant '1' is used for turning on a LED

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/intro-02.png)

## Turning on two LEDs 

The 2-bit constant '3' (11 in binary) is used for turning on two LEDs

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/intro-03.png)

## 1-bit Generic constant 

A 1-bit generic constant is used for turning on or off one LED

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/intro-04.png)

## 4-bit Generic constant

A 4-bit generic constant is used for turning on or off four LEDs

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/intro-05.png)

# Translations

The collection can be translated to any language. Any translation is very welcome!! 😀️ If you want to **translate** it to your **native languaje** please **follow these instructions**: [Translating the collection into your language](https://github.com/FPGAwars/iceK/wiki/Translating-the-collection-into-your-language)

![](https://raw.githubusercontent.com/FPGAwars/iceK/main/wiki/images/translation-2.png)

# Organization of the collection

In the collection repo you will find the following folders:

* **blocks**: This is were the **icestudio blocks** are located, with all the elements of the collection, organized by subfolders
* **examples**: Circuit examples ready to use in Icestudio. Inside this examples there are some **special elements**:
  * **00-Index.ice**:  Collection **index**. Here you will see some of the more important blocks that the collection contains:

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/organization-1.png)  

When you **open** it you will see something like this:

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/organization-2.png)

  * **TESTs**: This is used by the **collection developer** for testing the different blocks. Everytime a block is added, it should be tested somehow. That tests are in that folder. This is not likely for the standar user, so you can skip it
* **icons**: Here you will find the **SVG files** for the **icons** used in the collection blocks. You can edit them or create new icons from them  
![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/organization-4.svg)  

  *  **block+icon**: Some of the **blocks in SVG**, for using them in your **documentations**. These are some examples:

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/organization-3.svg)
* **locale**: Folder with the English texts and their translation into other languages
* **wiki**: Images used in this wiki

# Creating new constants

You can easily create **new constants** from the current blocks. Just follow these steps:

1. **Place a constant** similar to the one you would like to create. Image you want to add the 5-bits constant 31: Select for example the 5-bits 0 constant from Bus/Bus-05/value-0 and place it on a circuit

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/new-blocks-01.png)  

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/new-blocks-02.png)  

2. Select the block and click on **Edit/Copy** (or press Ctrl-C)

3. Click on **Edit/Clone**. It will create an **indepent** copy of the block

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/new-blocks-03.png)  
![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/new-blocks-04.png)  

4. Doble click on the new block for going **inside** it

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/new-blocks-05.png)

5. Click on the **top-right lock** for editing the block

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/new-blocks-06.png)  

6. **Write the new value* for the constant. In this example we will use the value 31

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/new-blocks-07.png)  

7. **Change** the block **description**, **version**, **name** and **icon**. Click on **Edit/Project information** 

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/new-blocks-08.png)  


TODO

# Contributing to the collection



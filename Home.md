![](https://github.com/FPGAwars/iceK/raw/main/wiki/Logo/iceK-collection-github.png)

# Contents

* [Youtube Videos](#youtube-videos)  
* [Introduction](#introduction)  
* [Installation in Icestudio](#installation-in-icestudio)  
  * [Normal use: Standard installation](#normal-use-standard-installation)  
  * [Other uses: External collection](#other-uses-external-collections)  
* [Using the collection](#using-the-collection)  
  * [Generic constants](#generic-constants)  
  * [Normal constants](#normal-constants)
* [Examples](#examples)  
  * [Turning on a LED](#turning-on-a-led)  
  * [Turning on two LEDs](#turning-on-two-leds)  
  * [1-bit generic constant](#1-bit-generic-constant)  
  * [4-bit Generic constant](#4-bit-generic-constant)  
* [Translations](#translations)  
* [Organization of the collection](#organization-of-the-collection)  
* [Creating new constants](#creating-new-constants)  
* [Contributing to the Collection](#contributing-to-the-collection)  

# Youtube Videos

All the documentation is in English, except these videos which are in Spanish

**Click** on the images to see the **videos in Youtube**

## Video 1: Installing the iceK collection in icestudio

[![Click to see the youtube video](http://img.youtube.com/vi/s3JRc4vwrPA/0.jpg)](https://www.youtube.com/watch?v=s3JRc4vwrPA&list=PLmnz0JqIMEzVo7w2pv6Q04QgRaBTkqR30&index=52)

## Video 2: Using the constants

[![Click to see the youtube video](http://img.youtube.com/vi/ZfyAThluieU/0.jpg)](https://www.youtube.com/watch?v=ZfyAThluieU&list=PLmnz0JqIMEzVo7w2pv6Q04QgRaBTkqR30&index=54)

## Video 3: Hello world example for diferent boards

[![Click to see the youtube video](http://img.youtube.com/vi/UWahee_PGdI/0.jpg)](https://www.youtube.com/watch?v=UWahee_PGdI&list=PLmnz0JqIMEzVo7w2pv6Q04QgRaBTkqR30&index=54)


## Video 4: Contribute! Translations and contributions

[![Click to see the youtube video](http://img.youtube.com/vi/d2TYzbEF7zI/0.jpg)](https://www.youtube.com/watch?v=d2TYzbEF7zI&list=PLmnz0JqIMEzVo7w2pv6Q04QgRaBTkqR30&index=55)


# Introduction

In this collection you will find **constant values** of different sizes, including **Bits**, for using in your digital circuits for opensource FPGAs created with [icestudio](https://icestudio.io/)

These are examples of such constants:

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/intro-01.svg)

# Installation in Icestudio  

The **collections** are a groups of folders containing blocks, examples, translation and images compressed into a **.ZIP file**. You can learn more about this organization on this wiki section: [Organization of the collections](#organization-of-the-collection)  

To install the **iceK** collection you can **download the ZIP file** from the [latest release](https://github.com/FPGAwars/iceK/releases) (click on Sorce code (zip)). Or if you want to have the latest changes, get the ZIP directly from the repository (main branch): [icek-main.zip](https://github.com/FPGAwars/iceK/archive/refs/heads/main.zip). You can also **clone the repo** and use the collection from there, or **fork the repo** and **clone it** if you want to **contribute**

## Normal use: standard installation

In the standard installation the collection is placed in the `.icestudio/collections/` folder inside your HOME folder. For installing it from icestudio **follow these steps**:

1. **Download** the collection **.ZIP file**. For example **iceK-main.zip** (latest) or **iceK-0.1.0.zip** (stable)  
2. From **icestudio** click on the **Tools/Collection/Add** Menu:

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Installation-01.png)  

3. **Select** the .ZIP file with the collection and click on **Open**

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Installation-02.png)

4. **Write the name** you want for the collection (or leave the default) and **click on OK**

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Installation-03.png)

5. The collection is installed! You can select it from the **Select/Collection** Menu

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Installation-04.png)  

6. Access to its content at the top right menu  

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Installation-05.png)  

You can also access to the collections using the **Colection manager**

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/installation-10.gif)

If you enter into the `.icestudio/collections` folder you will see the installed collection (iceK-0.1.0):

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Installation-06.png)

## Other uses: External collections

You can install the collections in another folders. These are called **external collections**. They allow us to use collections cloned directly from a github a repo, so that you can use them, add new blocks and contribute

The first step for using **external collection** is configuring the folder in which they will be placed. You can do this from the **Edit/Preferences/External Collections** Menu

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Installation-07.png)

Write down the **absolute path** for storing the Collections and **click on OK**

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Installation-08.png)

Now you can place in that folder all the **external collections** you want. Either uncompresing the ZIP files, or cloning the collections from a repo. For example, you can clone the latest iceK version from the repo:

```
obijuan@Hoth:~/Develop/Collections$ git clone https://github.com/FPGAwars/iceK
```

Every time icestudio starts, I will read the external collections from that folder. If icestudio is already started, you can update the external collection just by clicking on the **Tools/Collections/Reload**

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Installation-09.png)

In the **Select/Collection** Menu you will see all the installed collections, either internal or external:

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Installation-10.png)

And also in the **collection manager**:

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Installation-11.png)

# Using the collection

In this collection there are two types of blocks: The **generic constants** and the **normal constants**

## Generic constants

The generic constants are represented by the `k` symbol. They have one parameter for giving them a value. For example, this is the **1-bit generic constant**. You can write 0 or 1 as a parameter

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Using-icek-01.png)  

And this is the **8-bits generic constant**, with a value of **255**. The value can be set in binary, hexadecimal or decimal:

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Using-icek-02.png)  

## Normal constants

The normal constants are blocks with a given value (that cannot be changed). For example, this is the **2-bits contant value 3**

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Using-icek-03.png)

All the normal constants are created from a generic constant, giving its value to the parameters. If you go inside the 2-bits constant value 3 this is what you will see:

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/Using-icek-04.png)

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

7. **Change** the block **description**, **version**, **name** and **icon**. Click on **Edit/Project information** and change the data. For updating the icon you should first have the icon in SVG and then open it from the Project information window

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/new-blocks-08.png)  

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/new-blocks-09.png)  

8. Finished. Click on OK and then on the lock. Your new block is ready!

![](https://github.com/FPGAwars/iceK/raw/main/wiki/images/new-blocks-10.png)

9. The NEW BLOCK IS NOT in the collection YET!

**NOTE** that this new block has not been saved into the iceK collection. It is available for you to use in your circuits, or copy and paste to other circutis. If you want to save it into some folder, or into another collection, **enter into the block** again and click on **File/Save as**. Select the folder were you want to save it and click on OK. If it was saved in the **block folder** of another collection, it will be available the next time you run icestudio and open that collection. Or you can click on **Tools/Collection/Reload** and it will be available in that collection

# Contributing to the collection

Contributions are welcome! 😀️

You can contribute in different manners:

* **Adding new constants**. Maybe you would like to add the constants you need for your circuits and **share them** with the **community**
* **Translating** the collection to your language
* **Migrating** the examples to more boards

These are the **steps to follow** for contributing:

1. Fork the icek repo into your github account
2. Clone it to your computer
3. Install the collection as an external collection, so that you can access it from icestudio (See: [Other uses: External collection](#other-uses-external-collections))
4. Create your own constant (See [Creating new constants](#creating-new-constants))  
5. Save it click on **Tools/Collection/Reload** for using it and testing it
6. Commit and push to your repo
7. Emit a pull request

## Important!

* **The main language is English**: Create all your blocks and examples in English (the English text should be inside de .ice files). Then translate it to your local language (if you like), following the instructions mentioned here: [Translating the collection into your language](https://github.com/FPGAwars/iceK/wiki/Translating-the-collection-into-your-language)  

* The iceK collection is ONLY FOR CONSTANTs. If you want to contribute with other type of blocks, do it in its corresponding collection (iceGate, iceMux, iceRegs....)

-------
[![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Logos/fgpawars-banner.svg)](https://fpgawars.github.io/)

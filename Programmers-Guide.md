# The Vamp Audio Analysis Plugin API: A Programmer's Guide

_This page is in preparation. Read the original PDF at [Programmers Guide](https://vamp-plugins.org/guide.pdf)_

## 1. Overview

A Vamp plugin is a chunk of compiled program code that carries out analysis of a digital audio signal, returning results in some form other than an audio signal. These results are often called _audio features_.

Vamp plugins are distributed in shared library files with extension `.dll`, `.so`, or `.dylib` depending on the platform, with one or more plugins in each library. A plugin is usually identified to the computer using the shared library name plus a short text identifier naming the plugin within the library. The plugin cannot be used on its own, but only with a conforming “host” application which loads the plugin from its shared library and calls functions within the plugin code to configure it, supply it with data, and run it.

![](https://github.com/vamp-plugins/doc/blob/main/drawings/overview.processed.png)

Plugins are not supplied with the whole of their audio input at once, but instead are fed it as a series of short blocks: in this respect they resemble real-time audio processing plugins, but in all other respects they are executed “off-line”, meaning that they are not expected to run in real-time and are not obliged to return features as they occur.

The Vamp plugin binary interface is defined in C, and the plugin SDK (software development kit) which will be described here is written in C++. Plugin authors are recommended to use the C++ interfaces in preference to plain C. This document explains the concepts and structures necessary to write Vamp plugins; it is not an API reference, which can be found at http://www.vamp-plugins.org/code-doc/, and it does not cover host programming.

Vamp is not an acronym. It contains letters suggestive of audio, plugins, visualisation and so on, but not in the right order.

> ### Examples
>
> Throughout this document we will use as examples three types of feature extractor that already exist as Vamp plugins. (These are arbitrary real-world examples – not the same as the example plugins provided in the SDK.) We will not consider the processing work necessary to implement these techniques, only describe how they communicate with the host as plugins. These examples will appear occasionally in indented sections like this one. They are:
>
> **Note onset detector.** This estimates the times at which new note events begin in the signal, and returns those times as results. There are no particular values associated with the times. For the purposes of this example, our onset detector will actually have two outputs – the first will report the times as described above, and the second will report a measure of the likelihood that there is an onset within the current input block.
>
> **Chromagram.** This example of a visualisation data extractor analyses audio and produces from it a grid of values, with a time step as the X coordinate and a pitch bin within the octave as the Y coordinate. Each value in the grid describes the “strength” of the corresponding pitch in the music within the given time range. Another way to describe this is to say that it returns a single column containing a fixed number of pitch strength values, from each of a series of frames or blocks of input audio.
>
> **Amplitude follower.** This calculates structurally simple regularly-sampled time-series data from the audio, to be displayed by the host as a data plot or used for some other purpose.
>
> As these examples show, Vamp plugins do not actually do any display or user interaction: they just return data. In most cases, these data are not the final result of the work the host is doing, but are useful for something else – either for a host to display and the user to interact with in some way, or as intermediate calculations for a particular purpose such as semantically meaningful audio editing. Vamp plugins do not do swirly visualisation and are typically not useful in real-time contexts such as interacting with musical performers.

## 2. What does a Plugin Contain?

A Vamp plugin needs to make a certain amount of information available to the host.

Every plugin, no matter how simple, should provide the following:

1. The **identifier**, **name**, and **description** of the plugin itself. See _Identifiers, Names and Descriptions_ below.

2. The name of the **maker** of the plugin, and the plugin's **copyright** status and **version number**.

3. The **input domain** which the plugin would like its audio provided in. See _Inputs_ below.

4. The plugin's preferred **step size** and **block size** for audio input. See _Step and Block Size_ below.

5. The minimum and maximum number of **input audio channels** the plugin is capable of handling. See _Inputs_ below for discussion of these.

6. A list of **output descriptors** that contain information about the structure of the results that the plugin may produce. See _Outputs_ below.

7. Implementations of standard functions that **set up**, **reset**, and **run** the plugin. See _Inputs_ below for discussion of these.

Some plugins have _parameters_ that can be set to adjust the way they do their processing. These plugins will also need to provide:

8. A list of **parameter descriptors** that contain information about the editable parameters of the plugin. The host may use these descriptors to show the user a control window for the plugin, for example. See _Parameters_ below.

9. Implementations of standard functions that **retrieve** and **set** the **values of parameters**.

A plugin may also have a set of pre-defined configurations that can be offered to the user by name. These are known as _programs_ and a plugin that supports them will also need to provide:

10. A list of **program names**. See _Programs_ below.

11. Implementations of standard functions that **retrieve** the **current program name** and **select a new program**. The C++ base class provides virtual methods to override for these.

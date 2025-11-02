Structure
=========

This book is divided into the following parts.

Introduction
------------

:doc:`/part1` explains a few important notes on how to proceed with the Cross-LFS installation. This section also provides meta-information about the book.

Preparing for the Build
-----------------------

:doc:`/part2` describes how to prepare for the building process including downloading the packages.

Make the Cross-Compile Tools
----------------------------

:doc:`/part3` shows you how to make a set of Cross-Compiler tools. These tools can run on your host system but allow you to build packages that will run on your target system.

Building the CLFS System
------------------------

:doc:`/part4` shows you how to build the core CLFS system. Compiling and installing BusyBox and other required packages, making the system bootable, setting up the bootscripts, and installing a bootloader.

Beyond CLFS Embedded
--------------------

:doc:`/part5` provides instructions on optional packages that can be installed to enhance your CLFS system.

Cleanup and Boot
----------------

:doc:`/part6` finishes up the system by making sure the target file system is ready to be booted, copying it to the target, and finally booting the system.

## Introduction

Intel&reg; Compiler for SystemC* (ICSC) translates synthesizable SystemC design to synthesizable SystemVerilog design.

ICSC supports SystemC synthesizable subset in method and thread processes and arbitrary C++ code in module constructors. The tool produces human-readable SystemVerilog for complex multi-module designs in tens of seconds. 
This tool is focused on improving productivity of design and verification engineers and leaves optimization work for an underlying logic synthesis tool. It performs design checks to detect non-synthesizable code and common coding mistakes. ICSC is based on LLVM/Clang frontend, that allows to support modern C++ standards.

ICSC has a common library which includes collections of FIFOs, clock gate cells, zero-delay channels and others. ICSC supports SystemC immediate and temporal assertions translation into SystemVerilog Assertions (SVA).

ICSC generates SystemVerilog ([IEEE 1800-2017](https://ieeexplore.ieee.org/servlet/opac?punumber=8299593)) code. To convert SystemVerilog to Verilog ([IEEE 1364-2005](https://ieeexplore.ieee.org/servlet/opac?punumber=10779)) there is [SV2V](https://github.com/zachjs/sv2v) tool which is compatible with ICSC.

## Main features

ICSC is focused on productivity of design engineers with multiple features and advantages:

* SystemC synthesizable standard full support
* Arbitrary C++ at elaboration phase, including module constructors
* C++11/14/17 support
* Human-readable generated Verilog code
* CMake based project, no pragmas and other code pollution
* Fast translation procedure, seconds to a few minutes
* Common components and memory libraries

## Getting started

ICSC is based on Clang/LLVM frontend and can be installed at most Linux OS. 

An instruction how to build and run ISCS at Ubuntu 20.04/22.04 is given at [Getting started](https://github.com/mikhailmoiseev/systemc-compiler/wiki/Getting-started). 

## SystemC resources

SystemC is C++ based language specified by [IEEE 1666-2011](https://standards.ieee.org/standard/1666-2011.html).

SystemC is developed and supported by [Accellera Systems Initiative](https://www.accellera.org/). The last available SystemC version is 2.3.3.

## Publications 

* SystemC-to-Verilog Compiler: a productivity-focused tool for hardware design in cycle-accurate SystemC at DvCon'2019: [presentation](https://github.com/mikhailmoiseev/systemc-compiler/blob/main/doc/papers/icsc_slides.pdf), [full paper](https://github.com/mikhailmoiseev/systemc-compiler/blob/main/doc/papers/icsc.pdf)
* Temporal assertions in SystemC at DvCon'2020 and SystemC evolution day'2020  [presentation](https://github.com/mikhailmoiseev/systemc-compiler/blob/main/doc/papers/sct_assert_slides.pdf), [full paper](https://github.com/mikhailmoiseev/systemc-compiler/blob/main/doc/papers/sct_assert.pdf)

## Contacts

Mikhail Moiseev _mikhail.moiseev at gmail.com_

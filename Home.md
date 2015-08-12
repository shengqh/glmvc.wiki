GLMVC: accurately identifying somatic mutation using RNAseq data

==
* [Introduction](#Introduction)
* [Prerequisites](#Prerequisites)
* [Installation](#Installation)

<a name="Introduction"/>
#Introduction

Both somatic mutations and changes in gene expression play a key role in tumor formation. With the maturity of next generation se-quencing, RNAseq has successfully replaced the microarray as the primary tool for expression profiling. Traditionally, somatic muta-tions are detected through DNA sequencing. A robust somatic muta-tion caller designed specifically for RNAseq data will combine both somatic mutation detection and expression profiling in a single da-taset. RSMC is a somatic mutation caller designed especially for RNAseq data. RSMC applies a robust statistical model for detecting somatic mutation, and filters out false positive somatic mutations based on several unique characteristics of RNAseq data such as position with-in read, strand issues and splicing junction identification. GLMVC can accurately identify somatic mutations using RNAseq data and cre-ates additional data mining opportunities using existing RNAseq data.  

<a name="Prerequisites"/>
#Prerequisites
GLMVC was developed using C# language under Microsoft Windows. The software can be run under command prompt window at Windows system with .Net framework 4.0+ installed. It can also be run under linux or Mac OS X with a runtime environment named mono installed.

For Mac OS X user, you may download and install mono from [mono project](http://www.go-mono.com/mono-downloads/)

For linux user, you may want to download and install mono source code as following. The mono will be installed into "/scratch/cqs/shengq1/mono/" and you may change it to where you want. The "make" command may take a few minutes.

	git clone git://github.com/mono/mono.git
	cd mono
	./autogen.sh --prefix=/scratch/cqs/shengq1/mono 
	make
	make install

You may also need to set up environment variable PATH

	export PATH=/scratch/cqs/shengq1/mono/bin:$PATH

After re-login into system, you can validate the installation using following command:

	mono --version

	Mono JIT compiler version 3.4.1 (master/69a1519 Fri May  9 11:58:21 CDT 2014)
	Copyright (C) 2002-2014 Novell, Inc, Xamarin Inc and Contributors. www.mono-project.com
        TLS:           __thread
        SIGSEGV:       altstack
        Notifications: epoll
        Architecture:  amd64
        Disabled:      none
        Misc:          softdebug
        LLVM:          supported, not enabled.
        GC:            sgen

<a name="Installation"/>
#Installation
###Binary File
Both 64bit version and 32bit version are provided in [github](https://github.com/shengqh/RCPA.Tools/releases). Download the file and decompress it to any folder you want, run ProteomicsTools.exe and have fun.

###Source
The c# source code is also provided at following repositories. Visual Studio 2012 is recommended for compilation.

- [SQH.Lib](https://github.com/shengqh/SQH.Lib/) : Third part C# libraries required by other modules.
- [RCPA.Core](https://github.com/shengqh/RCPA.Core/) : Core library of GUI and utilities.
- [CQS.Core](https://github.com/shengqh/CQS.Core/) : Genomic core library of GUI and utilities.
- [GLMVC](https://github.com/shengqh/GLMVC/) : Main software project.

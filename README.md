# FICO Xpress Mosel Open Source Repository

[FICO Xpress Mosel](https://community.fico.com/s/fico-xpress-mosel-mathematical) is an analytic orchestration, algebraic modeling, and programming language. 
Mosel defines a public C interface (Mosel Native Interface) that allows developers to extend the core functionality of the Mosel language according to their needs, such as the definition of data connectors, solver interfaces, or access to system functionality on the Mosel language level.
A Mosel program (or model) is a text file that takes the extension `.mos`, it is compiled into a platform-independent `.bim` (**BI**nary **M**odel) file that is then loaded by Mosel to be run with some data instance(s). 

Mosel source files can be edited with any text editor of your choice, or you can choose to work with the development environment [FICO Xpress Workbench](https://community.fico.com/s/fico-xpress-workbench-product-overview) that forms part of the Xpress distribution.

_Syntax highlighting definitions_ for Mosel have been created for various editors, including [VI/gvim](https://github.com/fico-xpress/mosel-vim-plugin), [JetBrains IntelliJ Platform](https://github.com/fico-xpress/mosel-syntax-highlighting), [Notepad++](https://github.com/fico-xpress/mosel-syntax-highlighting), [Pygment](https://pygments.org/docs/lexers/#lexers-for-the-mosel-language), [UltraEdit](https://www.ultraedit.com/downloads/extras/wordfiles.html), [Rouge](http://rouge.jneen.net), [VScode](https://marketplace.visualstudio.com/items?itemName=fico-xpress.fico-xpress-mosel).

See the _Mosel language cheatsheet_ (in [A4 version](moselsheet_a4.pdf) or [2-page version](moselsheet_2pg.pdf)) for an overview of basic language features and use of the Mosel command line.

The [xpress-mosel](https://github.com/fico-xpress/xpress-ai-helpers/tree/main/skills/xpress-mosel) __skill__ is made available to help LLMs or AI coding agents with tasks such as writing, reviewing, and productizing Mosel models.

This repository contains various __extension libraries__ for the Mosel language, either in the form of *Mosel packages* (libraries implemented in the Mosel language distributed as platform independent *BIM* files) or *Mosel modules* (libraries implemented in C following the conventions of the Mosel Native Interface, also called *DSO-dynamic shared objects*). 
Each subdirectory contains the source of one library, along with building instructions and some test(s).

Furthermore, this repository holds several __standalone tools__, namely the *moseltest* program that provides a general testing framework for source Mosel files, C programs or Java programs, the *moseldoc* documentation system, and the macro preprocessor *mmpp*. These tools are distributed as executables with the Xpress distribution.

## Contents

### Modules and packages

Component | Type | Description | Notes
----------|------|-------------|----------------------
[hadoop](hadoop/README.md) | DSO | An I/O driver for accessing HDFS files  |
[jobqueue](jobqueue/README.md) | BIM | Managing the remote execution of submodels via *mmjobs* functionality |
[math](math/README.md) | DSO | Additional Maths functions for the Mosel language | Compiled version is included in the Mosel distribution
[minisat](minisat/README.md) | DSO | Example implementation of a simple interface to a SAT solver | Requires SAT solver libraries
[myqxprs](myqxprs/README.md) | DSO | Example of using the library interface of the module *mmnl* that extends the Mosel NI matrix interface with handling of nonlinearities for connecting an NLP solver (quadratic solver of Xpress Optimizer) | Requires Xpress Optimizer libraries
[myxprs](myxprs/README.md) | DSO | Example of using the Mosel NI matrix handling interface for connecting an LP/MIP solver (Xpress Optimizer) | Requires Xpress Optimizer libraries
[random](random/README.md) | DSO | Alternative random number generators | Compiled version is included in the Mosel distribution

### Tools

Component | Description
----------|------------
[moseltest](moseltest/README.md) | General framework for testing Mosel using source Mosel files, C programs or Java programs |
[moseldoc](moseldoc/README.md) | Framework for generating documentation of Mosel packages |
[mmpp](mmpp/README.md) | General purpose macro preprocessor implemented with Mosel


## Documentation
* Mosel documentation: 
  * [Mosel Language Reference](http://www.fico.com/fico-xpress-optimization/docs/latest/mosel/mosel_lang/dhtml/index.html)
  * [Mosel User Guide](http://www.fico.com/fico-xpress-optimization/docs/latest/mosel/UG/dhtml/index.html)
  * [Mosel NI Reference](http://www.fico.com/fico-xpress-optimization/docs/latest/mosel/mosel_NI/dhtml/index.html)
  * [Mosel NI User Guide](http://www.fico.com/fico-xpress-optimization/docs/latest/mosel/mosel_niug/dhtml/index.html)
* Mosel model and program examples: see [FICO Xpress examples repository](https://github.com/fico-xpress/examples), its contents is best viewed through the [Xpress examples browser](https://fico-xpress.github.io/examples/#mosel)

## Installation
If you do not have any recent installation of FICO Xpress, download the latest Xpress distribution from [FICO Xpress download](https://github.com/fico-xpress/releases). Please note that this download is solely governed under FICO's Xpress Community License, [Xpress Shrinkwrap License Agreement](https://www.fico.com/en/shrinkwrap-license-agreement-fico-xpress-optimization-suite-on-premises).  

#### Requirements
> Mosel modules are C programs, you need a C compiler to generate new DSO. 

## Contributing
 
#### Editing a component
1. Clone the Mosel Open Source repository.
2. Edit and test locally.
3. Submit a pull request.
#### Adding a new component
1. Clone the Mosel Open Source repository.
2. Create a new subdirectory locally complete with makefiles, build instructions and tests.
3. Submit a pull request.

## Legal

See source code files for copyright notices.

## License

The components in this repository are licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) for the full license text.



# MATLAB(MATrix LABoratory) 

Matlab is a programming language for technical computing from The MathWorks, used for a wide variety of scientific and engineering calculations, especially for automatic control and signal processing. MATLAB runs on Windows, Mac and a variety of Unix-based systems. 

## Installation

TAMU provides free access to MATLAB software with Academic License which gives access to most of the Toolboxes like Signal Processing, Image Processing, Parallel computing, Control Systems, etc. 

**Purchase(free) and download here** -> [TAMU software center](https://software.tamu.edu/)

The installation instructions are contained in the confirmation email(usually takes about two hours) that the software center sends after purchasing the software.

## Basics of Matlab

### Windows

Following are some of the windows that one needs to be familiar with before operating on Matlab

* Command window - Enter commands at the command line, indicated by the prompt (>>).
* Editor window - Write your own script or function
* Workspace - Access variables
* Current Folder -  Access your files

### Matlab as a calculator

Matlab can be used as a expression evaluator. We can type any valid expression that we need to evaluate in the command window and Matlab evaluates them.

Examples:

    >> pi
    ans =
        3.1416

    >> sin(pi/2)
    ans =
         1

    >> sqrt(9)
    ans =
         3

We can also assign a variable to each expression.
    
    >> a=pi/2
    a =
      1.5708

    >> b=sin(a)
    b =
         1

We can use the  `who` command to know the list of active variables. We can also see the list in the workspace window.

    >> who

    Your variables are:
    a    ans  b 

Note: `ans` is also a variable. It stores the result of the last evaluated expression.

Type the variable name of an existing variable in command window to get its current value

    >> a

    a =
        1.5708

### Matrix algebra



# MATLAB (MATrix LABoratory) 

MATLAB is a programming environment for technical computing developed and supported by **The MathWorks Inc.** It is used for a wide variety of scientific and engineering disciplines, especially for analysis of automation, controls and signal processing. MATLAB is cross-platform -- runs on Windows, Mac and a variety of Unix-based systems. 

This page gives a basic introduction to MATLAB and its environment. If this is the first time you are using MATLAB, go through all the information at least once, carefully. Especially, give attention to the text in bold. Feel free to give your feedback about this tutorial. We will be happy to improve as and when required.

Happy MATLABing!

## Installation

TAMU provides free access to MATLAB software with Academic License which gives access to most of the toolboxes like Signal Processing, Image Processing, Parallel Computing, Control Systems, etc. 

**Purchase (free) and download here** -> [TAMU software center](https://software.tamu.edu/)

The installation instructions are contained in the confirmation email that the software center sends you after purchasing the software. It usually takes about two hours to arrive.

## Basics of MATLAB

### 1. Windows in MATLAB Environment

Following are some of the windows that one needs to be familiar with while using MATLAB:

* _Command Window _- Enter commands at the command line, indicated by the prompt (>>).
* _Editor Window_ - Write your own script or function.
* _Workspace_ - Access variables.
* _Command History_ - Lists all the previous commands you executed in the command window.
* _Current Folder_ -  Access your files.

You can play around by placing these windows they way you like, using the Layout option in the Environment section of the HOME toolbar in MATLAB.

### 2. MATLAB as an Advanced Scientific Calculator

MATLAB can be used as an expression evaluator. You can type any valid expression, that you need to evaluate, in the command window and MATLAB evaluates them. All variables that you declare are recorded in the Workspace window.

Note: If you end your expression with a semi-colon, then MATLAB suppresses the output; if you don't, then MATLAB evaluates the expression and prints the output in the command window. In both cases, if the expression is not assigned to a variable by you, then MATLAB stores it in a default variable named `ans`. In the following examples, we will ignore the semi-colon so that the expressions print outputs when executed in MATLAB.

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

*Note*: `ans` is also a variable. It stores the result of the last evaluated expression.

You can also assign a variable to each expression.
    
    >> a=pi/2
    a =
      1.5708

    >> b=sin(a)
    b =
         1

*Note*: By default, arguments for trignometric functions are assumed to be in radians. If you work in degrees, be careful to use the corresponding variant of the function. For example,

    >> b=sind(90)
    b =
         1

You can use the `who` command to know the list of active variables. These can also be seen in the workspace window anytime.

    >> who

    Your variables are:
    a    ans  b 

Type the variable name of an existing variable in command window to get its current value

    >> a

    a =
        1.5708

### 3. Matrix Algebra

A 1-D row vector can be defined as,

    >> v = [1 3 2.4 -6 0.9876];

A column vector just needs a transpose at the end or a semi-colon between every pair of consecutive values in the vector:

    >> vt = [1 3 2.4 -6 0.9876]';  % same as vt = v';

    >> vt = [1; 3; 2.4; -6; 0.9876];

*Note*: `%` is the comment delimiter in MATLAB. All text following `%` in a line is considered as a comment.

The magnitude of the vector `v` can be calculated as

    >> vmag = v * v'
    vmag =
           52.7354

Notice that `v'` is basically what we declared previously as `vt`; the transpose of the vector `v`. In general, the inner product of any two row vectors, say `v1` and `v2`, can be calculated as `mag = v1 * v2'`.

MATLAB has another operation represented as `.*`. This performs point-wise multiplication of two equal size identically oriented vectors, i.e. row or column vectors. For example,

    >> v1 = 1:5;  
    >> v2 = 2*v1;
    >> v3 = v1.*v2
    v3 =
         2     8    18    32    50

Point-wise division can be done using the operation `./`.

The *ones* and *zeros* functions can be used to generate a vector of ones and zeros. For example,

    >> v4 = [ones(1,3) zeros(1,4) ones(1,7)];

Figures can be easily plotted in MATLAB. For example, a figure of `v1` vs `v2` can be plotted as below:

    >> plot(v1,v2);

You can add text to the axes, give a title, format the curves and include legends as below (just copy and paste the below code in your MATLAB Command Window to see what happens):

    x = 1:5;
    y1 = x.^2;
    y2 = 2*x + 3;
    figure(1);
    plot(x,y1,'-ob');
    hold on
    plot(x,y2,'--*r');
    grid on
    legend('y1','y2');
    xlabel('x','FontSize',16);
    ylabel('y1 and y2','FontSize',16);
    title('Plot of y1 and y2 vs x','FontSize',16);

Figure out the different details of the above code by yourself. If you need to plot y-axis in log scale, you could use *semilogy* instead of *plot*. You can use *subplot* to have multiple graph windows stacked into one figure (the above code plots both curves in one graph window in the figure).

### 4. Writing Scripts and Functions (*.m files)

Some quick notes before we dig deeper:

**4.1**. **Comment your code sufficiently** so that it can be understood quickly when one (even you) peruses through the comments. `%` is the delimiter for comments in MATLAB; anything that follows `%` will be shown green and is a comment. Alternatively, you can comment one line or multiple lines by selecting them and using the keyboard shortcut **Ctrl+R**. 

**4.2**. **Always indent your code well** for better readability. To save time, you can select all text at once using **Ctrl+A** and use MATLAB's smart indent feature using **Ctrl+I**. This automatically indents your code well for better readability. DO this frequently when you write long programs.

**4.3**. You can **run a script instantly** from the editor window by using the shortcut **F5**.

**4.4**. It is also possible to **set breakpoints** in your script to facilitate debugging. To set a breakpoint, click on the "-" at the beginning of that line of the code. This should bring a red dot to indicate the breakpoint is enabled.

**4.5**. Use `clc` in your script to **clear the screen** anytime you want.

**4.6**. Use `clear all` to **trash all variables** currently in the workspace. Instead you can **clear just one variable** using `clear <variablename>`.

**4.7**. Use `close all` to **close all open figure windows**.

**4.8**. **MATLAB help** can be opened anytime using the shortcut **F1**. For **quick help** on functions, use **Shift+F1**.

**Scripts in MATLAB**

A new script can be opened by clicking the New Script option in the HOME toolbar or using the shortcut **Ctrl+N**. Then, you can write a bunch of code to execute whatever commands you need to, sequentially. Then, save the script and run it to see the output in the command window. Again, remember that you need to ignore semi-colon whenever you want MATLAB to print the output of an expression. If you just need to display a variable, say `v1`, you could write `disp(v1)`. Additionally, if you want to format the display, check out the function *fprintf*.

**Name your variables sensibly! Do not obfuscate your code yourself; it will only become harder for you to debug or, later, even understand the code. Add readability above this by sufficiently commenting your code.**

*for* loops can be written as below:

    clc       % Clear the screen
    close all % Close all open figure windows
    clear all % Clear all variables currently in the workspace
    mat1 = magic(5);
    mat2 = zeros(5,5);  % can be written as zeros(5) since we need only a square matrix
    sum = 0;
    for i = 1:1:5   % same as 1:5, i.e. increment is by default 1
        for j = [1 2 3 4]
            sum = sum + mat1(i,j) * mat1(i,j+1);
            mat2(i,j) = mat1(i,j) + 1;
        end
    end
    fprintf('\nThe sum is equal to %d. mat2 is given by\n',sum);
    disp(mat2);

Output:

    The sum is equal to 3360. mat2 is given by
    18    25     2     9     0
    24     6     8    15     0
     5     7    14    21     0
    11    13    20    22     0
    12    19    26     3     0

You can copy and paste this code completely in a new script and execute it using the shortcut **F5**. There are several things to note from this code:

1. `mat1` is a 5x5 matrix which is a magic square.
2. `sum` is a variable initialized to zero. MATLAB takes the default type of all variables as double. So, you need not worry out classifying every variable by a data type like you do in C/C++/Java etc.
3. The semi-colons suppress the outputs from being printed on the command window after execution.
4. `mat2` is also a 5x5 matrix initialized to all zeros.
5. *for* loops do not have any parentheses. Each *for* should have a corresponding *end*. The loop variable is not classified by a data type and can be assigned a range in at least two ways: `<start_value>:<increment>:<end_value>`, which is equivalent to `<start_value>:<end_value>` if your desired increment is 1, or a vector of values that the variable needs to take. The latter is useful if there is no pattern in the values that you need the loop variable to take.
6. You can access values in a matrix as shown in the code. MATLAB uses BODMAS rule to evaluate any expression. Using appropriate parentheses can let you avoid silly mistakes.
7. You can perform any arithmetic on matrix elements and assign that to another matrix as shown.
8. *fprintf* can be used to format what you print in the command window. Use *disp* to display any vector or matrix.

Just like we did with vectors, matrix operations can be done using `+`, `-`, `*` (matrix multiplication), `.*` (point-wise matrix multiplication), `./` (point-wise matrix division). Use `inv(<mat_name>)` to get the inverse of an invertible matrix.

**Functions in MATLAB**

*In-built Functions*

MATLAB has a LOT of in-built functions developed for various purposes. Fortunately, the documentation for these functions are very good and their usage become apparent once you read the function description and a few examples. Again, recollect that quick help on functions can be obtained using the shortcut **Shift+F1**.

*User-Defined Functions*

You can open a new script using **Ctrl+N** and follow the following format for writing a function. This is an example of a recursive function to compute factorial of a natural number:

    function [fact] = myfactorial(n)
    % Compute the factorial of the natural number 'n'

    if (n < 1)
       fact = 1;    % to handle accidental non-natural number 'n'
    elseif (n == 1)
       fact = n;
    else
       fact = n * myfactorial(n-1);
    end

In a separate script or in the command window, you can call this function using `result = myfactorial(5)` to compute and store 5!. For calculating factorial, MATLAB has an in-built function called *factorial*.

**Before you name your function, open MATLAB help and check if there exists any in-built function in MATLAB with the same name. If so, AVOID using the same name as you might run into unnecessary conflicts.**

*Note*: MATLAB can return multiple outputs from a function; just list all the outputs separated by commas in the function declaration header.
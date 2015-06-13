Welcome to the Grab-Bag wiki!

#include<stdio.h>

With this line of code we include a file called stdio.h. (Standard Input/Output header file). This file lets us use certain commands for input or output which we can use in our program. (Look at it as lines of code commands) that have been written for us by someone else). For instance it has commands for input like reading from the keyboard and output commands like printing things on the screen.

int main()

The int is what is called the return value (in this case of the type integer). Where it used for will be explained further down. Every program must have a main(). It is the starting point of every program. The round brackets are there for a
reason, in a later tutorial it will be explained, but for now it is enough to know that they have to be there.

{}

The two curly brackets (one in the beginning and one at the end) are used to group all commands together. In this case all the commands between the two curly brackets belong to main(). The curly brackets are often used in the C language to group commands together. (To mark the beginning and end of a
group or function.).

printf(“Hello World\n”);

The printf is used for printing things on the screen, in this case the words: Hello World. As you can see the data that is to be printed is put inside round brackets. The words Hello World are inside inverted ommas, because they are what is called a string. (A single letter is called a character and a series of characters is called a string). Strings must always be put between inverted commas. The \n is called an escape sequence. In this case it represents a newline character. After printing something to the screen you usually want to print something on the next line. If there is no \n then a next printf command will print the string on the same line.

Commonly used escape sequences are:

\n (newline)
\t (tab)
\v (vertical tab)
\f (new page)
\b (backspace)
\r (carriage return)
After the last round bracket there must be a semi-colon. The semi-colon shows that it is the end of the command. (So in the future, don’t forget to put a semi-colon if a command ended).

return 0;

When we wrote the first line “int main()”, we declared that main must return an integer int main(). (int is short for integer which is another word for number). With the command return 0; we can return the value null to the operating system. When you return with a zero you tell the operating system that there were no errors while running the program.

 

 

Identifiers
In C programming, identifiers are names given to C entities, such as variables, functions, structures etc. Identifier are created to give unique name to C entities to identify it during the execution of program. For example:

int money;
int mango_tree;
Here, money is a identifier which denotes a variable of type integer. Similarly, mango_tree is another identifier, which denotes another variable of type integer.

Rules for writing identifier

An identifier can be composed of letters (both uppercase and lowercase letters), digits and underscore '_' only.
The first letter of identifier should be either a letter or an underscore. But, it is discouraged to start an identifier name with an underscore though it is legal. It is because, identifier that starts with underscore can conflict with system names. In such cases, compiler will complain about it. Some system names that start with underscore are _fileno, _iob, _wfopen etc.
There is no rule for the length of an identifier. However, the first 31 characters of an identifier are discriminated by the compiler. So, the first 31 letters of two identifiers in a program should be different.
Tips for Good Programming Practice :

Programmer can choose the name of identifier whatever they want. However, if the programmer choose meaningful name for an identifier, it will be easy to understand and work on, particularly in case of large program.

 

 

C has a concept of 'data types' which are used to define a variable before its use. The definition of a variable will assign storage for the variable and define the type of data that will be held in the location.

The value of a variable can be changed any time.

C has the following basic built-in datatypes.

§                                 int

§                                 float

§                                 double

§                                 char

Please note that there is not a boolean data type. C does not have the traditional view about logical comparison, but thats another story.

int - data type
int is used to define integer numbers.

        {          int Count;          Count = 5;      }             
float - data type
float is used to define floating point numbers.

        {          float Miles;          Miles = 5.6;      }                
double - data type
double is used to define BIG floating point numbers. It reserves twice the storage for the number. On PCs this is likely to be 8 bytes.

        {          double Atoms;          Atoms = 2500000;      }           
char - data type
char defines characters.

        {          char Letter;          Letter = 'x';      }               
Modifiers
The data types explained above have the following modifiers.

§                                 short

§                                 long

§                                 signed

§                                 unsigned

The modifiers define the amount of storage allocated to the variable. The amount of storage allocated is not cast in stone. ANSI has the following rules:

            short int 
What this means is that a 'short int' should assign less than or the same amount of storage as an 'int' and the 'int' should be less or the same bytes than a 'long int'. What this means in the real world is:

                     Type Bytes             Range  ---------------------------------------------------------------------           
                short int  2          -32,768 -> +32,767          (32kb)     unsigned short int  2                0 -> +65,535          (64Kb)           unsigned int  4                0 -> +4,294,967,295   ( 4Gb)                    int  4   -2,147,483,648 -> +2,147,483,647   ( 2Gb)               long int  4   -2,147,483,648 -> +2,147,483,647   ( 2Gb)            signed char  1             -128 -> +127          unsigned char  1                0 -> +255                  float  4                  double  8              long double 12             
These figures only apply to todays generation of PCs. Mainframes and midrange machines could use different figures, but would still comply with the rule above.

You can find out how much storage is allocated to a data type by using the sizeof operator.

Here is an example to check size of memory taken by various datatypes.

    int  main()  {    printf("sizeof(char) == %d\n", sizeof(char));    printf("sizeof(short) == %d\n", sizeof(short));    printf("sizeof(int) == %d\n", sizeof(int));    printf("sizeof(long) == %d\n", sizeof(long));    printf("sizeof(float) == %d\n", sizeof(float));    printf("sizeof(double) == %d\n", sizeof(double));    printf("sizeof(long double) == %d\n", sizeof(long double));    printf("sizeof(long long) == %d\n", sizeof(long long));    return 0;  }

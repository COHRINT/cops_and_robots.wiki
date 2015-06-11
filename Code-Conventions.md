**NEEDS MAJOR REVISION - DO NOT TRUST THE CONTENT BELOW**
---

Inspired from [Space Concordia's Wiki](http://wiki.spaceconcordia.ca/home/consat-1/subsystems/software/coding-conventions).


# Project Organization

## Folder Organization
    /.gitignore              : Defines which filetypes to ignore
    /bin/                    : Contains all the binary files (not hosted in Git)
    /include/                : Contains all the header files including both internal and third parties
    /lib/                    : Contains all the third party libraries
    /src/                    : Contains the source code of the project
    /tests/                  : Contains the source code for the tests
        /unit/               : Contains the unit test
            /stubs/          : Contains the stubs used by the unit test
        /integration/        : Contains the integration tests
        /helpers/            : Contains shared functions that are used by both unit test or integration tests
            /include/        : So we don't pollute the production headers
            /src/                 

# Naming

## Files and Folders

Use the hyphen (-) to separate words. It's only one keystroke compared to two for the underscore (_).

    // BAD
    i_am_a_file.m
    iAmAFile.m
    i am a file.m

    // GOOD
    i-am-a-file.m

## Variables

### Globals

Use the prefix `g_` for globals. Globals can lead to hard to track bugs so we are making them explicit.

    // BAD
    int variable = 0;
    void Foo() {
        variable = 1;
    }

    // GOOD
    int g_variable = 0;
    void Foo() {
        g_variable = 1;
    }
### Member Variables

Prefix member variables in a class with `m_`. They are "wannabe globals" because they are global to the class and cause the same problems normal globals do.

    // BAD
    class Foo {
      private: 
        int var;
    };

    // GOOD
    class Foo {
      private:
        int m_var;
    };

## Functions

### Classes

Use camel case with the first letter capitalized. Do not prefix the name with "C".

    // BAD
    class CFoo { 
       ...
    };

    class foo {
       ...
    };

    // GOOD
    class Foo { 
       ...
    };
Put only one class per file. Name the source file and header file the same as the class. 

### Getters and Setters

Use Get and Set followed by the name of the variable.

    // BAD
    class Foo {
      private:
        int m_var;
     
      public:
        int GetValueOfVar();
    };

    // GOOD
    class Foo {
      private:
        int m_var;

      public:
        int GetVar();
    };
    Struct

The real reason why structs exist in C++ is for backward compatibility with C. The main difference between structs and classes in C++ is that structs' members are public by default and classes' members are private by default. For that reason, the naming of structs should follow the same naming as for classes.

# Coding Style

## ++ and -- Operators

Avoid using these operators because when used to perform two logical operations on a single line they can lead to bugs that are hard to track. To avoid the temptation of using ++ and --, use += and -= instead.  

    // BAD
    foo(variable++);

    // BAD
    variable++;
    Foo(variable);

    // GOOD
    variable += 1;
    Foo(variable);

The exception to the rule is in for loops. 
    // GOOD
    for(int i = 0; i != 10; i++) {
        ...
    }

## Returning a result from a function

If a function returns a result, declare a variable named "result" as a placeholder for the result. Name it only "result", do not add any other words. It makes it more clear throughout the function that this variable will be returned. 

    // BAD
    int Foo() {
        int number = 0;
    
        // do logic ... 
    
        return number;
    }

    int Foo() {
        int resultNumber = 0;

        // do logic ...

        return resultNumber;
    }

    // GOOD
    int Foo() {
        int result = 0;

        // do logic ...

        return result;
    }

## if (condition) and if ( !condition )

Do not use spaces after and before the parenthesizes. However, do use spaces if you are using the !. Sometimes, it's easy to oversight the ! when the line is condensed. Spaces help to prevent this oversight.

    // BAD
    if (!(var1 == true && var2 == false)) {
        ...
    }

    // GOOD
    if ( !(var1 == true && var2 == false) ) {
        ...
    }

## Getters and Setters

Put the getters and setters code in the header file. These functions are often simple and look like "noise" when put in the cpp file. 
Write the functions on one line and use "value" as the name of the parameter in the setter.

    // BAD
    void SetVar(int number) { m_var = number; }

    // BAD
    int GetVariable() { return m_var; }

    // GOOD
    void SetVar(int value) { m_var = value; }

    // GOOD
    int GetVar() { return m_var; }

## Usage of struct vs class

Use struct to group data into a structure with no logic operations. If any functionality that manipulates the data is needed, use a class.

    // BAD
    struct Foo {
        int var1;
        int var2;
        int GetSum() { return var1 + var2; } //Logic on data, do not want, replace by a class
    };

    // GOOD
    class Foo {
        int var1;
        int var2;
        int GetSum() { return var1 + var2; } 
    };

## Tasks reminders

When you have something that needs to be done later, leave a comment with `<>TODO:` followed by what needs to be done. That way it's straightforward to use grep and search throughout all the files for them.

    // BAD
    // Memory leak, to do later

    // GOOD
    // <>TODO: Fix memory leak by freeing var when done

The grep command to use. It's recursive and searches inside folders.
`grep TODO -rn`
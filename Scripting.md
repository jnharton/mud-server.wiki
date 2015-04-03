## Introduction

There is a very, very basic internal scripting language that can be used through triggers, etc. You can also run scripts directly from from the game prompt using @pgm in the following manner:

    @pgm <script>

At the moment, there is no protection at all as to what can be modified and by whom, besides the limitations of the script functions and the direct interpretation afforded by '@pgm' being restricted to admin or higher permissions.

## Basics

The language syntax, structure, etc is based on Fuzzball MPI (http://www.belfry.com/fuzzball/mpihelp.html).

## Functions

##### Numerical Comparisons  
add (+), sub (-), eq, gt (>), ge (>=), lt (<), le (<=)

***

##### Logical Operations and Branching
and, if

***

##### Special Functionality?
colors, give, prop
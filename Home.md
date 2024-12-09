# Documentation

<p>This project serves as a learning exercise in handling file descriptors and efficiently managing buffer operations in C. The goal of the project is to implement a function, <code inline="">get_next_line</code>, which reads a single line from a file descriptor and handles subsequent calls effectively, even with multiple file descriptors.</p>

## Directory Tree 

<pre>
/gnl
│
├── /inc
│   └── get_next_line.h
│
├── /src
│   ├── get_next_line.c
│   └── get_next_line_utils.c
│
├── /test
│   ├── test.c
│   ├── test1.txt
│   └── test2.txt
│
├── Makefile
└── gui_load.sh
</pre>

<p><code inline="">/inc</code>: Contains the header file defining the function prototypes and macros for the project.<br>
<code inline="">/src</code>: Contains the source files for the main implementation of the <code inline="">get_next_line</code> function and its helper utilities.<br>
<code inline="">/test</code>: Contains test cases and input files to verify the functionality of the implementation.</p>

## Logical Groups

General | Utilities
-- | --
`get_next_line` | `get_next_line_utils`


<h3>General Functions</h3>
<ul>
<li>The <code inline="">get_next_line</code> function is the core of this project. It reads a single line from a given file descriptor, returning it as a dynamically allocated string. This function is designed to handle buffers, partial reads, and newlines efficiently. It ensures that subsequent calls continue from where the last read ended, supporting continuous reading from multiple file descriptors simultaneously.</li>
</ul>
<h3>Utility Functions</h3>
<ul>
<li>The utility functions support the operation of <code inline="">get_next_line</code>. These functions perform tasks such as managing buffers, handling memory allocation for dynamic strings, and splitting strings at newline characters. They ensure that <code inline="">get_next_line</code> operates efficiently without memory leaks or errors.</li>
</ul></body></html>

<p align="center">
<a href="https://github.com/pin3dev/42_GetNextLine/wiki/GetNextLine">Next ➡️</a>
</p>
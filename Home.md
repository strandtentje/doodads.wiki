doodads
=======

Doodads is a rapid prototyping toolkit to make the 90's blush. It's particularly useful for breathing life into conceptual web applications, while relying on just a basic understanding of HTML and its ancillaries CSS and ECMAScript (JavaScript). A fleeting grasp of MySQL or SQLite is nice, but you're doing just as well blasting stuff onto the filesystem using this toolkit (with all the consequences this might entail).

Web applications built with doodads do not default to exposing the filesystem, instead relying on you explicitly routing methods (`POST`, `GET`, etc.) and URL paths (`/product/{#id#}`) to functionalities. Pair this with the deceptively simple HTML Form functionality that couples frontend and backend validation so tightly it feels almost insecure, and you've got a one stop solution for going from *idea* to *idea you can touch* so fast you won't even get to wonder "How do i doo that" - all with the power of your own brain and a simple off-line text editor.

Keeping in mind then, if you're familiar with ie. LAMP stacks, you may run into things that feel a bit unusual. You may be more at home having dabbled with Flask, but even then the reduction in redundancies and abstractions, while staying very terse, may startle a bit too.

A guided tour follows in the links below. (The links below are broken because I cannot operate markdown on github if my life depended on it, but on the right there should be a tree structure as well.)

guided tours
------------

1. [setting up the runtime](step1runtime)
2. [hello world](step2hellorld)
3. hello world but almost useful
3. hello world with validation
4. hello world with validation and persistence 
5. structuring stuff
## Hooman meta-language specification

__License: Creative Commons Zero v1.0 Universal__

Hooman is a metalanguage with which it is possible to represent data in a hierarchical way similar to XML, JSON and YAML.

Hooman is deliberately devoid of any syntactic tinsel and the hierarchy is expressed through indentations as for Python: 
with this we wanted to create a highly human-writable format. 
You must not use "equal" for the assignment, the values must not be enclosed in quotation marks 
and you must not open and close parentheses or marks. Blank lines or lines containing only spaces and tabs are ignored. 

### Variables

A **variable** is represented by the first word from the left - consisting of letters of the English alphabet, 
digits and underscores - which is encountered on a line of the document, after spaces and / or tabs.

The parser must not distinguish between lowercase and uppercase characters.

By default, a tabulator equals four spaces, but you can use a different number of spaces for indentation: 
the important thing is that the choice is consistent throughout the entire document. 
The first indentation with spaces is taken as a reference to establish equivalence with a tabulation character. 

### Values

A **value** assigned to a variable can be of two types:

* a **simple** value, consisting of the string following a variable on the same line, trimmed with spaces and tabs.

* a **complex** value, consisting of the sub-document underlying the variable and indented by a tabulation.

There are no other simple types outside of strings, but, as we will see, it is possible to define 
any type of data using syntactic rules.
If we want to assign a simple but multi-line value to a variable, we can use the guillemot (```<<``` ... ```>>```).

Let's take a first simple example of a hooman document. 

```
hooman 
    version 1

company
    employees
        1
            name Johann Sebastian Bach
            info
                <<
                    Bach was born in 1685 in Eisenach, 
                    in the duchy of Saxe-Eisenach, into an 
                    extensive musical family.
                >> 
        2
            name Emmy Noether
            info
                <<
                    Noether was born to a Jewish family 
                    in the Franconian town of Erlangen; her father was 
                    the mathematician Max Noether.
                >>
```

Note that the recommended style for variables is to use only lowercase characters to avoid unnecessary key presses.

In the example, ```company```, ```employees```, ```1``` and ```2``` are complex variables, 
while ```name``` and ```info``` are simple variables.

The syntax provides for the possibility of assigning a mark to the guillemots in order to inform the 
user of the document about the format of the underlying string.

For example, we could write:

```
chapter 
    <<latex
        $\int{\frac{Mx+N}{p(x)}dx}=\lambda \times ln(p)+\mu 
        \times arctg\frac{p'}{\sqrt{-\Delta}}$
    latex>>
```

### Comments

A line starting with three asterisks ```***``` will be ignored by the parser: this will allow us to comment on parts of the document with explanatory notes:


```
chapter 
    *** Method for integrating fractional rational functions with negative delta
    <<latex
        $\int{\frac{Mx+N}{p(x)}dx}=\lambda \times ln(p)+\mu 
        \times arctg\frac{p'}{\sqrt{-\Delta}}$
    latex>>
```

### Inclusions

A subdocument assigned to a variable can be included from another file with the back arrow notation ```<--```.

For example, let the following files be given: 

*c:\hoomans\main.fud*

```
hooman
    version 1
    <-- c:\hoomans\syntax.fud

company
    employees
```

*c:\hoomans\syntax.fud*

```
syntax
    structure
        company
            employees

    rules
```

The second file will be incorporated into the first by the parser obtaining, in fact, the equivalent of the following document: 

```
hooman
    version 1
    syntax
        structure
            company
                employees

        rules

company
    employees
```

Inclusion can also be used to include text; for example we can write: 

*c:\hoomans\book.fud*

```
hooman
    version 1

chapter1
    <<
    <-- c:\hoomans\chapter1.fud 
    >>
```

*c:\hoomans\chapter1.fud*

```
People assume that time is a strict progression 
of cause to effect,  but actually, from a nonlinear, 
non-subjective viewpoint, it's more like a big ball 
of wibbly-wobbly, timey-wimey... stuff.
```

Obtaining the equivalent of: 

```
hooman
    version 1

chapter1
    <<
        People assume that time is a strict progression 
        of cause to effect,  but actually, from a nonlinear, 
        non-subjective viewpoint, it's more like a big ball 
        of wibbly-wobbly, timey-wimey... stuff.
    >>
```

Note that if we had written:

```
hooman
    version 1

chapter1
    <<
        <-- c:\hoomans\chapter1.fud 
    >>
```

we would not have gotten any inclusion, as the parser would have interpreted ```<--``` as
part of the text: the text itself does not need any escaping of characters inside it. 

### Virtual inclusions

When the parser encounters the arrow clause ```<--```, an event is triggered which
allows the developer to intercept, block and overwrite the inclusion of the file:
the parameter passed as a file path can be reinterpreted as a key
to propose some text to include. Typically, the text could be read from a database. 

### Redefinition of variables

It can be useful to override the value of both simple and complex variables.

For example, we could include a file of defaults and then reassign only
those that change from the default. This would benefit the economy and maintainability of complex configurations.

For simple values it is sufficient to reassign the value. For complex variables, the branch must be "pruned" before redefining its structure: this is done by assigning the special value ```@``` to the complex variable: 

```
hooman
    version 1

<-- c:\hoomans\default.fud

company @
company
    managers
```

### Auto-increment by 1 

We have already encountered an example where complex variables are integers: 

```
hooman 
    version 1

company
    employees
        1
            name Johann Sebastian Bach
        2
            name Emmy Noether
        3
            name Pierre Louis Moreau de Maupertuis
```

If we wanted to reorganize the list to put it in alphabetical order, we would be forced to renumber the lines. 

Hooman offers a shortcut using the magic variable ```+```.

```
hooman 
    version 1

company
    employees
        1
            name Johann Sebastian Bach
        +
            name Emmy Noether
        +
            name Pierre Louis Moreau de Maupertuis
```

As can be seen from the example, it is sufficient to explicitly assign only the number of the first variable:
the next ones will be automatically reassigned by the parser.

If the initial variable name was not an integer, the parser would raise an exception.

### Custom syntax

It is possible to define an object language by imposing constraints on both complex values (structure constraints) and simple values (validation of strings using regular expressions).

### Constraints on complex values

Starting with the path ```hooman/syntax/structure``` everything that follows, as a sub-document, provides a template that must be respected by all nodes outside the hooman branch.

```
hooman 
    version 1
    syntax
        structure
            company
                employees
                    id *
                        name !
                        info

company
    employees
        1
            name Johann Sebastian Bach
            info
                <<
                    Bach was born in 1685 in Eisenach, 
                    in the duchy of Saxe-Eisenach, into an 
                    extensive musical family.
                >> 
        2
            name Emmy Noether
```

The exclamation point ```!``` Following a variable tells the parser that the variable
it must be present together with the specified path.

If a path can be multiple due to the operators ```*``` and ```...```, defined below,
mandatory only occurs for existing branches.

The asterisk ```*``` allows flexibility in assigning the name of a variable: in the example shown, instead of id we can put numbers or names; this is indispensable in case of enumerations.

Hooman also supports recursive structures. Let the following example be given: 

```
hooman 
    version 1
    syntax
        structure
            root
                description
                sublevels ...
                    id *
                        description
                        sublevels

root
    description primary level
    sublevels
        1
            description sublevel 1
            sublevels
                1
                    description sublevel 1.1
                2
                    description sublevel 1.2
        2
            description sublevel 2
                1
                    description sublevel 2.1
                2
                    description sublevel 2.2
                2
                    description sublevel 2.3
```

When the variable ```sublevels```, followed by the triple dot ```...``` is repeated in its sub-document, this indicates to the parser that the constraint must be applied recursively.

### Constraints on simple values

Starting from the path ```hooman/syntax/rules```, rules that bind string values ​​can be listed. A rule consists of pre-conditions followed by post-conditions separated by the arrow symbol ```==>```.

A condition is a name-value pair in which the value is a regular expression: a string satisfies the condition if it is captured entirely by the regex.

The names of the pre-conditions must be names of variables in the branch that is about to be validated.

A rule is triggered if all pre-conditions are met. A rule with no preconditions is always active.

If a rule is active, then all post-conditions must be met.

In the following example, the ```type``` variable can only take the values ​​```string```, ```number``` and ```date```.

If *type = number*, then ```value``` can have a form like ```23.45```; if *type = date*, then ```value``` 
can have a form like ```2021-03-14```.

```
hooman 
    version 1
    syntax
        structure
            fields
                id *
                    type string
                    value
        rules
            1
                ==> 
                type (string|number|date)
            +
                type number
                ==>
                value \d+(\.\d+)?
            +
                type date
                ==>
                value {(\d{4})-(\d{2})-(\d{2})}

fields
    name
        value Johann Sebastian Bach

    amount
        type number
        value 23.45

    tradedate
        type date
        value 2021-03-14
```

The curly brackets surrounding the regex to recognize dates, ```{(\ d {4}) - (\ d {2}) - (\ d {2})}```, 
tell the parser that the three elements captured by the brackets must be year, month, day of a valid date: 
for example, ```2021-03-32``` would raise an exception.

You can declare default values in the ```hooman/syntax/structure``` section by adding it to the 
right of the variable name.

In the previous example, ```type string``` causes the assignment under each ```fields/*``` node to be replicated; 
if, later, type were explicitly reassigned, the variable would assume the new explicit value: 
```name``` has *type = string*, ```amount``` has *type = number*, ```tradedate``` has *type = date*. 



## Hooman metalanguage specification - Version 2

__License: Creative Commons Zero v1.0 Universal__

Hooman is a metalanguage for which it's possible to represent data in a hierarchical way similar to XML, JSON and YAML.

Hooman is deliberately devoid of any syntactic tinsel and the hierarchy is expressed through indentations as in Python: 
this makes the language highly human-writable. 
You don't have to use "equal" for the assignment; values don't have to be enclosed in quotation marks; 
you don't have to open and close brackets or tags; blank lines are ignored. 

### Variables

A **variable** identifier is the first word from the left in a line - consisting of English letters, 
digits and underscores - which occurs after spaces or tabs.

The language is case insensitive.

By default, a tabulator equals four spaces, but you can use a different number of spaces for indentation: 
what's important is that the choice be consistent throughout the whole document. 
The first indentation is taken to establish equivalence with a tabulation character; 
if the first indentation were obtained by means of a tabulator then the equivalence would remain four spaces per tabulator.

### Values

A **value** assigned to a variable can be of two types:

* a **simple** value, consisting of the string following a variable on the same line (with leading and/or trailing spaces and tabs removed).

* a **complex** value, consisting of the sub-document underlying the variable and indented by a tabulation.

Simple values are just strings, but we will see that it is possible to define custom types using syntactic rules.

If you want to assign a multi-line string to a variable, we can use the guillemot notation (```<<``` ... ```>>```).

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

In this example, ```company```, ```employees```, ```1``` and ```2``` are complex variables, 
whereas ```name``` and ```info``` are simple variables.

You can tag the guillemots in order to inform about the format of the underlying string.

For example, you could write:

```
chapter 
    <<latex
        $\int{\frac{Mx+N}{p(x)}dx}=\lambda \times ln(p)+\mu 
        \times arctg\frac{p'}{\sqrt{-\Delta}}$
    >>
```

### Comments

A line starting with three asterisks ```***``` will be ignored by the parser: this will allow you to comment on parts of the document with explanatory notes:

```
chapter 
    *** Method for integrating fractional rational functions with negative delta
    <<latex
        $\int{\frac{Mx+N}{p(x)}dx}=\lambda \times ln(p)+\mu 
        \times arctg\frac{p'}{\sqrt{-\Delta}}$
    >>
```

### Inclusions

A subdocument assigned to a variable can be included from another file using the back arrow notation ```<--```.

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

The second file will be incorporated into the first obtaining the equivalent of the following document: 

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
        +
            name Johann Sebastian Bach
        +
            name Emmy Noether
        +
            name Pierre Louis Moreau de Maupertuis
```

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



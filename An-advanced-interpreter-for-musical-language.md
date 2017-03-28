The goal of this project is to write an interpreter for musical language that has some expressive capabilities beyond the usual musical language. A language to express music must be designed, which needs to offer:
Expression of notes in tones and semitones, taking into account the octave.
Expression of duration of each note, allowing simpler notation for grouping (e.g. four eight-notes, triplets or other tuplets)
Expression of the beat (3/4, 4/4, 6/8, etc) and check of its consistency in the defined bars

But we want our music to allow computational treatment, so the language must include

    Variable definition: Variables can be used to express the value for any musical entity (note, duration, beat...).
    Expressions: Variables can be modified with basic operations (e.g. raise note half a tone, divide duration in two, etc)
    Function definition: A chorus or a line in the composition can be wrapped in a function, so the passage can be played just calling the function.
    Parameter passing: Functions may have parameters that will determine certain aspects of the passage (e.g. the same function can be called twice with different values for 'initialnote' or 'duration' parameters to play it in a different pitch or with a different speed). Functions must allow recursivity.
    The language must allow repetition and alternatives. 

With all these features, a musical theme written in this language will look as a hybrid between a computer program and a nummerical music description.

**IMPORTANT**: The following example language is just for illustration. You can define your own language which does not need to follow the syntax presented below.

For instance, the following function represents the first four bars of "The Imperial March" in two voices.

Each note is defined with its name (Do, Re, Mi, Fa, etc), which can be preceeded by an alteration (e.g. bSi, #Fa, etc.), and followed by a duration (r, r*, b, b*, n, n*, c, c*, sc, sc*, etc.) where the star represents the dot that increases the duration of a note in 50%.
If duration is not specified, the same duration than the last note is used.
Notes from differnt octaves can be specified as Do1, Fa2, Mi3, La4, etc.
If octave is ommited it defaults to 3.

Notes are arranged in bars, that must sum the time specified by the Beat declaration.

Speed can be set defining a duration (r, b, n, c, sc, f, sf) followed by a number of notes per minute (in the example below, the speed is set to d black notes (n) per minute, being d a value passed by parameter.

A Transport can also be defined, which will cause the pitch to be raised the number of specified semitones (or lowered if the value is negative).

``` function starwars(int n, int d) {```
 ```Beat 4:4```
 ```Speed n:d```
 ```Transport n```

````   `Chorus {`````
      `````Voice Trumpet | La.n La.n La.n Fa.c* Do4.sc | La.n Fa.c* Do4.sc La.b | Mi4.n Mi4 Mi4 Fa4.c* Do4.sc | bLa.n Fac* Do4.sc La.b |`````
      `````Voice Saxo    | Mi.n Mi.n Mi.n Quiet.n      | Mi.n Quiet.n     Mi.b  | La.n La La Quiet.n          | Quiet.b           Mi.b |`````
   `````}`````
`````}   `````

Once a passage is defined, we can play it altering its pitch and speed. E.g.:

`main() {`
    `// play the passage raising one tone and doubling speed each time`
    `d=60`
    `for (n=0; n<=5; n+=2) {  `
       `starwars(n,d)`
       `d = d*2;`
    `}`
 `}`

We can also express repetitions with ||: and :||
In the example below, the first two bars will be played three times. The second time, the last note of the second bar will be changed.
Note that wherever a note can be written, a piece of code can also be written (an if-then-else structure, a call to a function, etc.)

`main {`
   `Beat 4:4`
   `Speed n:60`

   `3x||: La.n La.n La.n Fa.c* Do4.sc | `
         `La.n Fa.c* Do4.sc {if (Time==2) La.b else Mi.b} :|| `
         `Mi4.n Mi4 Mi4 Fa4.c* Do4.sc | `
         `bLa.n Fac* Do4.sc La.b |`
         `starwars(0,60) `
`}   `

Welcome to the MML2Nem wiki!

MML2Nem is a new two-stage application for converting Presentation MathML to Nemeth Braille mathematics. The first stage parses the MathML input using an extension of Terence Parr's ANTLR 4 generic [XML Grammar](https://github.com/antlr/grammars-v4/tree/master/xml) that was specialized for this project so as to parse MathML in a form designed to be convenient for conversion to Nemeth. The second stage translates the parse tree contents to Nemeth Brao;;e using a Java application developed for this project.

This [Wiki Page](https://github.com/SusanJ/BasicUEB/wiki/4.3-Using-a-ParseTree-to-Transform-Text) has brief introduction to this approach for translating print to braille or backtranslating braille to print.


 MathML has 10 general layout schmemata. MML2Nem currently recognizes the first four.

1. `mrow` 	group any number of sub-expressions horizontally
2. `mfrac` 	form a fraction from two sub-expressions (translated per Nemeth Rule XII)
3. `msqrt` 	form a square root (radical without an index) (translated per Nemeth Rule XV)
4. `mroot` 	form a radical with specified index (translated per Nemeth Rule XV)
5. `mstyle` 	style change
6. `merror` 	enclose a syntax error message from a preprocessor
7. `mpadded` 	adjust space around content
8. `mphantom` 	make content invisible but preserve its size
9. `mfenced` 	surround content with a pair of fences (MML2Nem recognizes explicit fences as <mo> elements)
10. `menclose` 	enclose content with a stretching symbol such as a long division sign.
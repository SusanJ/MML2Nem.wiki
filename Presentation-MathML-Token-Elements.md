Token elements include  the elements that have letters, numbers, and mathematical symbols as content. "Character data in MathML markup is only allowed to occur as part of the content of token elements." 
([Token Elements](https://www.w3.org/TR/MathML3/chapter3.html#presm.tokel))

There are seven token elements including `mglyph`. MML2Nem currently translates the content of the three major token elements: `mi` for identifiers; `mn` for numbers; and `mo` for operators, fences, or separators. It does not yet recognize `mglyph` nor the remaining three: `mtext`for text, `mspace` for space, and `ms` for string literals.


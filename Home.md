# Top

Moo.

## Left

### Historical Note

The original S-expression syntax for Lisp 1.5 was designed for a 48
character BCD character set that consisted of: 26 upper case letters, 10
digits, space, and the 10 characters ⟦$()*+,-./=⟧.  (The 48th character was
a duplicate ⟦-⟧ that the Lisp 1.5 manual says "should not be used".)

### Tokenization

Whitespace characters are used to separate tokens and increase readability.
Consecutive runs of atom characters become the various atomic types:
symbols, numbers, etc.  Special characters signal some special syntax that
is described later.  Contextual characters can only appear in the context
of some special syntax.

## Right

Got all that?  Good!

***

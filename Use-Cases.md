## Use Cases and Requirements for FindText API.




###  TPAC Feedback

Ivan: findtext.w3c.github.com Dec 10 2015
> To give a bit more content to this issue, trying to reproduce the discussion that also took place at the TPAC meeting...

> At the moment, the FindText API relies on a large number of parameters, involving such features as the editing distance. Although there is no full consensus on assessing the browser vendors' reactions at, e.g., TPAC, there is a sense that the complexity involved in implementing this interface may be too high. An alternative that was briefly discussed at TPAC is to provide two different interfaces, something that we may call 'FindText API Lite' and the 'FindText API (full)'. 'FindText API Lite' may try to capture the search/find facilities that browsers implement already, which is (probably) a subset of the functionalities encapsulated in the 'FindText API'. In other words, the "only" thing that browsers would have to do is to open access to the guts of what they already implement, without requiring them to implement new functionalities and algorithms.

### Use Cases Derived from Open Annotation Community Group Use Cases
FindText API use cases:

1. Annotating multiple occurrences of an author in a list. For example, I have retrieved a list of science fiction authors writing dystopian science fiction in the 1970s and ‘80s and their works. The author name, “Richard Bachman” appears on the list several times. I would like to annotate all of the instances of “Richard Bachman” with text stating that “Richard Bachman is a pseudonym for Steven King.”

2. Annotating particular instances of repeated strings. For example, the song “Three Blind Mice” appears on my webpage. I want to annotate one arbitrary instance (let us say the second one) of the refrain – “see how they run” – with a midi file that allows the end user to hear that portion of the song sung when they play it. (Basically a need to cherry pick a single instance of a string from among multiple instances of it.)

3. Annotating “text” symbol characters (i.e., UTF’s symbol character set). Someone has a chess website is describing the King’s Indian Attack in both standard notation and using a symbol notation employing UTF’s symbol set. Unfortunately their symbol notated version of Nd2 appears as ♙d2. I want to annotate ♙with information suggesting that it needs to be replaced by ♘.

4. Annotating discontinuous text. I am annotating a play script where stage instructions have been interspersed throughout the dialogue. I want to annotate a block of dialogue without also annotating the interspersed stage instructions.

5. Selecting targets based on text before and text after. I have a linguistics annotation pipeline where the text of a document is broken down into a graph format. I want to segment the text according to what text immediately precedes and immediately follows any arbitrary block of text in order to preserve the relationships between the text segments.
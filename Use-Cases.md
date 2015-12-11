## Use Cases and Requirements for FindText API.




###  TPAC Feedback

Ivan: findtext.w3c.github.com Dec 10 2015
> To give a bit more content to this issue, trying to reproduce the discussion that also took place at the TPAC meeting...

> At the moment, the FindText API relies on a large number of parameters, involving such features as the editing distance. Although there is no full consensus on assessing the browser vendors' reactions at, e.g., TPAC, there is a sense that the complexity involved in implementing this interface may be too high. An alternative that was briefly discussed at TPAC is to provide two different interfaces, something that we may call 'FindText API Lite' and the 'FindText API (full)'. 'FindText API Lite' may try to capture the search/find facilities that browsers implement already, which is (probably) a subset of the functionalities encapsulated in the 'FindText API'. In other words, the "only" thing that browsers would have to do is to open access to the guts of what they already implement, without requiring them to implement new functionalities and algorithms.
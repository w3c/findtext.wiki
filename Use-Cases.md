## Use Cases and Requirements for FindText API.


Ivan: findtext.w3c.github.com Dec 10 2015
> To give a bit more content to this issue, trying to reproduce the discussion that also took place at the TPAC meeting...

> At the moment, the FindText API relies on a large number of parameters, involving such features as the editing distance. Although there is no full consensus on assessing the browser vendors' reactions at, e.g., TPAC, there is a sense that the complexity involved in implementing this interface may be too high. An alternative that was briefly discussed at TPAC is to provide two different interfaces, something that we may call 'FindText API Lite' and the 'FindText API (full)'. 'FindText API Lite' may try to capture the search/find facilities that browsers implement already, which is (probably) a subset of the functionalities encapsulated in the 'FindText API'. In other words, the "only" thing that browsers would have to do is to open access to the guts of what they already implement, without requiring them to implement new functionalities and algorithms.

### Web Annotation Rendering

Using URL fragments, fragmentions, or Web Annotation Selectors, one resource may link to a particular sub-part of a web document. When that web document loads, it may load some JavaScript to highlight that particular sub-part that was linked (for example by highlighting it or scrolling to it). This JavaScript could make use of the FindText API to find the sub-part in the DOM. Searching within an editDistance can be useful to render contextual historical annotations that have been slightly edited (e.g. to fix a typo).

Who would use this?
* http://answers.livefyre.com/product/app-gallery/sidenotes/ ([launch post](http://blog.livefyre.com/say-hello-to-sidenotes/))
  * [Prior research on fuzzy anchoring without FindText](http://blog.livefyre.com/architecting-sidenotes/)
* https://hypothes.is/

### Page Search

A web page author could add a search input in the DOM that searches the page for similar subsections. Kind of like most user-agents have behind 'cmd+f', but natively rendered in the web page itself.
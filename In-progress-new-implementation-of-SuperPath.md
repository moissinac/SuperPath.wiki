Our diagnosis is that a chunk of path is ONLY interpretable in the context of a complete path.

So, starting based on the previous implementation, we are re-thinking completely the implementation on the following ideas:
- a chunk will be defined as a part of a complete path and an id is associated to that part,
- then we can reference that chunk in some other path; the chunk will be interpreted in relative coordinates in the context of the source path and then imported in the target path when rendering the target path; the chunk could be used in direct or reverse order.

We have introduced a private attribute for the superpath: data-sp-d. It's due to IE not returning the true value of a d attribute of a path with non-SVG-standard content, but only the standard part (which seems not to be compliant with the DOM definition of getAttribute). data-sp-d can be used as d in a standard path, but with the superpath functionnalities added.

The current specification is:

## definition of a chunk:
in a data-sp-d attribute of a path, where you want in the path (after the begining m or M) starts with ( and ends with ); following the starting ( is an id for the chunk followed by | and then followed by some commands which defines the chunk, then the terminating ); a chunk definition must always be followed by an explicit command; the sequence of command of the chunk is always translated in relative mode

sample:
`<path d="" data-sp-d="M425,25L225,25 225,225 425,225(p1|L425,225L425,175Q525,125 425,75L425,25)" style="fill:#0000FF" />`

## direct usage of a chunk:
In data-sp-d, a reference to a chunk starts with "#" and ends with "|". Following the starting "#" is the id of the referenced chunk terminated by "|". A chunk reference is replaced by the sequence of commands associated with the id.

sample:
`<path d="" data-sp-d="M425,225#p1|"  style="stroke:#FF0000;fill:none;stroke-width:3" />`

## reverse usage of a chunk:
In a path, a reference to a chunk used in reverse order (from the end to the beginning) starts with "!" and ends with "|". Following the starting "!" is the id of the referenced chunk terminated by "|". The chunk reference is replaced by a sequence of commands that produce the same geometry as the sequence of commands associated with the id, but drawn from the end to the beginning.

sample:
`<path d="" data-sp-d="M425,25!p1|L425,225 625,225 625,25 425,25" style="fill:#00FFFF" />`

# Compatibility

Superpath has been tested with 
IE 11
Opera 32
Chrome 45
Firefox 38

# Important issues

Our current path data parser uses command letters to identify tokens in the data; so, if your id uses letters which are commands, then our expander doesn't work. The current workaround is to avoid command letters in id.

Our code doesn't try to detect some possible bad cases where a chunk can't be translated to relative because a previous chunk reference prevents finding an absolute reference point. We have to analyse if such cases can really occurs and amend our code to avoid or detect it.
Our diagnosis is that a chunk of path is ONLY interpretable in the context of a complete path.

So, starting on the basis of the current implementation which processed only some cases where partial chunks was possible, we are re-thinking completely the implementation on the following ideas:
- a chunk will be defined as a part of a complete path and an id is linked to that part,
- then we can reference that chunk in some new path;  the chunk will be interpreted in relative coordinates in the context of the source path and then imported in the target path when rendering the target path; the chunk could be used in direct or reverse order

The current specification is:

## definition of a chunk:
in a data path, starts with ( and ends with ); following the starting ( is an id for the chunk followed by | and then followed by some commands which defines the chunk, then the terminating ); a chunk definition must always be followed by an explicit command; the sequence of command of the chunk is always translated in relative mode

sample:
`<path  d="M425,25L225,25 225,225 425,225(p1|L425,225L425,175Q525,125 425,75L425,25)" style="fill:#0000FF" />`

## direct usage of a chunk:
in a data path, reference to a chunk starts with # and ends with |; following the starting # is the id of the referenced chunk terminated by |; the chunk reference is replaced by the sequence of commands associated with the id

sample:
`<path  d="M425,225#p1|"  style="stroke:#FF0000;fill:none;stroke-width:3" />`

## reverse usage of a chunk:
in a data path, reference to a chunk used from the end to the begining starts with ! and ends with |; following the starting ! is the id of the referenced chunk terminated by |; the chunk reference is replaced by a sequence of commands processed to follow the same geometry of the sequence of commands associated with the id, but drawn from the end to the begining

sample:
`<path  d="M425,25!p1|L425,225 625,225 625,25 425,25" style="fill:#00FFFF" />`

# Important issues

Our current path data parser uses command letters to identiify tokens in the data; so, if your id uses letters which are commands, then our expander doesn't work
The current workaround is to avaoid command letters in id

Our code doesn't try to detect some possible bad cases where a chunk can't be translated to relative because a previous chunk reference prevent to find an absolute reference point; we have to analyse if such cases can really occurs and amend our code to avoid or detect it.
Our diagnosis is that a chunk of path is ONLY interpretable in the context of a complete path.

So, starting on the basis of the current implementation which processed only some cases where partial chunks was possible, we are re-thinking completely the implementation on the following ideas:
- a chunk will be defined as a part of a complete path and an id is linked to that part,
- then we can reference that chunk in some new path;  the chunk will be interpreted in relative coordinates in the context of the source path and then imported in the target path when rendering the target path; the chunk could be used in direct or reverse order




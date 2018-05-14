Though perhaps a contentious topic, I have frequently found the lack of handle or lock-based memory (ala Win16 programming) in embedded design puzzling.  There seem to be two camps of thought, which fall into the categories:

a) go ahead and use traditional dynamic allocation.  
b) manually manage your memory.  memory pools, etc.

I have no beef with either of these approaches.  Obviously dynamic allocation is a watch your step affair, and in my own (embedded) code I avoid it pretty consistently.  Option b, self-managed memory - pooling, etc. is fully legit but it's so *darned* manual.

How about another option:

c) fine tunable system managed memory

What does that mean?  Well, it starts with the rudimentary memory-handle concept.  I.E. an actual pointer is only available at the *last moment* after a lock is issued on the handle.  After the pointer is used, it is unlocked and the pointer becomes invalid - potentially forever.  

This may sound fiddly, and it is.  However, committing to this approach yields a few important benefits:

1.  Garbage collection becomes viable.  In turn, it's conceivable memory fragmentation in your app could be eliminated.
2.  The choice of memory management becomes a secondary, not primary design decision.  One may embark on writing the code and swap in a wholly different management technique later on.
3.  Architecturally overlays almost 1:1 on a traditional memory pooling technique, so in some cases the additional fiddly-ness is moot.
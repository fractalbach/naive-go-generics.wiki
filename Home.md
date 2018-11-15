Welcome to the naive-go-generics wiki!

# YACG

Welcome to Yet Another Compiler-ed Generic.  Yeah, that's right : I just used added the past verb tense to an agent noun, but it worked, didn't it?  That's because, with YACG, your code is ALREADY un-generic-ed before it hits the compiler.  Having trouble making your compiler compile generics?  Don't trip.  Don't panic.  Just use YACG.

YACG is that one coder who just does Ctrl-C Ctrl-V because it's easier.  What's that, you want a generic Set? Ok, whatcha need today?  Int and float64.  No problem.  Set_int and Set_float64 to the rescue.

 YACG doesn't try to be clever.  It just invokes the power of copy-pasta each of your target types and calls `replace('type1', newType)`.  That's right, compiler, you only have to deal with concrete types now. BOOM.

  Your code size just got multiplied by n*m*p*q, but hey: you wanted to have generic types AND strong static types AND didn't want to rebuild your entire compiler.  What'd you expect?  YACG, that's what.

You wanted a Set of map[type1]type2 ? 
No problem.  Naive code duplication to the rescue!  Copy-pasta of every different flavors!  YACG: restoring justice to the powerset.  You Actually Copy Generics.  

None of that silly "but I could re-use that function if it has also has ... ".  Go for it!  Until then, YACG naively copies and renames away, strictly typing your ambiguous statements.  Letting YOU deal with the compiler errors instead of an interface{} type panic. 

You Asked, Compiler Generated . 

Your Answer: Copypasta Generator

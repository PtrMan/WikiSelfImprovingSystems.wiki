(Some) Heuristics of Automated Mathematican (AM).

TODO< rules before 199 >


#  Any-concept.Examples.Fillin
## h29
> To fill in examples of X,
> where X is a kind of Y (for some more general concept Y),
       
>       Inspect the examples of Y; some of them may be examples of X as well. The further removed Y is from X, the less cost-effective this rule is."

## h30

> To fill In non-examples of concept X,
      
> Search the specializations of X. Look at all their non-exemples. 
> Some of them may turn out to be non-examples of X as well.

## h31
> If the current task is to fill in examples of any concept X,
       
>  Then one way to got them is to symbolically instantiate a definition of X.


## *h32*
> To fill in examples of concept X,

>  If X.View tells how to view a Z as if it were an X, and some examples of Z are known, Then just run X.View on those examples, and check that the results really are X's.



      "If the current task is to fill in non-examples of concept X,

      Then one fast way to get them is to pick any random item, any example of Anything, and check that it fails X.Defn.

## h33
TODO

## h34
> To fill in examples of concept X,
      
> Find an operation whose ringe is X, and find examples of that operation being applied

## h35
> If the current task is to fill in examples of concept X,

> One bizarre way is to specialize X, adding a strong constraint to X.Defn, and then look for examples of  that new specialization

## h36
(was not touched by AM - so not implemented)

## h37
TODO

## h38
> To find examples of X, when X has a recursive definition,

> One method with low success rate but high payoff Is to try to invert that definition, thereby creating a procedure for generating new examples.

## h39
> While filling in examples of C,

> if two constructs x and y are found which 
> are very similar yet only one of which is an example -" of the concept C, Then one is a boundary 
> example of C, and the other is a boundary non-example,
> and it's worth creating more boundary examples and boundary non-examples 
> by slowly transforming x and y into each other.

## h40
> If the main task now is to fill in example:, of concept C,Consider all the examples of 
> first couz'lns"       of C. Some of them might be examples of C as well.

## h41

> If the main task now is to fill in boundary (non-)examples of concept C,

> Consider all the boundary (non-)examples of "first cousins" of C. Some of them might 
> lie on the boundary of C as well.


## h42
TODO


TODO TODO TODO TODO < heuristics between 42 and 92

# Any-concept.Gen/Spec.fillin
## h92

TODO

# Any-concept.View.Fillin
## h115

> to fill in View facet entries for X
       
> find an intresting operation F whose range is X
> and indicate hat any member of Domain(F) can be viewed as an X just by running F on it."

# TODO< between 115 and 171


## H171
> An operation is interesting if its domain and range are equal. If there is more than one
> domain component, then at least one of them should equal the range. The more
> components which are equal to the range, the better.

## H172
> An operation is mildly interesting if its range is related somehow (e.g. specialization of) to one or more components of its range. The more the better.
A weakened form of the preceding rule.

# H173
> If the result of applying operation F. is a new concept C,
>
> Then the interestingness of F is weakly tied to that of C.

# Composition fillin
## *h174*
> To fill in algorithms for operation F, where F is a composition G o H,
> One algorithm is: apply H and then apply G to the result.

# h175
> To fill in Domain/range entries for operation F, where F is a composition G o H,
> Tentatively assume that the domain is Domain(H), and range is Range(G). More precisely, the
domain will be the result of substituting Domain(H) for Range(H) wherever Range(H)
appears (or: just once) in Domain(G).

# h176
> To fill in Domain/range entries for operation F, where F is a composition G o H, But Range(H)
> does not occur us a component of Domain(G).

> The range of F is still Range(G), but the domain of F is computed as follows:
Ascertain the component X of Domain(G) having the biggest (fractional) overlap with Range(H). Then
substitute Domain(H) for X in Domain(G). The result is the value to be used for
Domain(F).

# h177
> When trying to fill in the Isa entries for a composition F= G o H,
> Examine G.isa and H.isa, and especially their intersection. Some of those concepts may also
> claim F as an example. Run their definition facet to see.

# h178
> When trying to fill in the Genl or Spec entries for a composition F= G o H,
> Examine the corresponding facet on G and on H.

# h179
> A satisfactory initial guess at the Worth value of composition F= G o H is the rool-sum-ofsquares of G.Worth and H.Worth.

# TODO< rules between 180 and 199 >

# Coalesce fillin
## H199
> When coalescing F(a,b,e,...), whose domain/range is <A B C... -* R>,
>
> A good choice of two domain components to coalesce is a pair of identically equal ones.
## H200
> When filling in Algorithms for a coalesced version G of active concept F,
>
> One natural algorithm is simply to call on F.Algs, with two arguments the same.
## H201
> When filling in Definitions for a coalesced version G of active concept F,
>
> Ono natural Definition is simply to call on F.Defn, with two arguments the same.
## H202
> When filling in the Worth of a new coalesced version of F,
>
> A suitable value is o.9x(Worth of F) * o.lx(Worth of Coalesce).
# Coalesce check
## H203
> If G and H are each tv/o coalescings away from F, for any F,
>
> Then check that G and H aren't really Ihe same, by writing their definitions out in terms of F.Defn.
# Coalesce suggest
## H204
> If a newly-interesting active concept F(x,y) lakes a pair of N's as arguments,
> 
> Then create a new concept, a specialization of F, called F-ltself, taking just one N as 
>      argument, defined as F(x,x), with initial worth Worth(F).
## H205
> If concept F takes only one argument,
> 
> Then it ia not worthwhile to try to coalesce it.


# Cananoize fillin
## H206
> If the task is to Canonize predicates P1 and P2 (over AxA) , and the difference between a
> definition of P1 and definition of P2 is just that P2 performs some extra checks that P1 doesn't
>
> Then F should convert any a elementof A into a member of A which automatically satisfies that extra conatraint.
## H207
> If the task ia to Canonize PI and P2 over AxA, trying to aynthesize F, where A=Structure,
>
> Then perhaps there ia a distinguished type of structure B which the argument to F should
> always bo converted into. In that case, consider PI and P2 as two predicates ovur BxB.
## H208
> After F is created from PI and P2, as Canonize (Pl.P2),
> 
> an acceptable value for the worth of F ia the maximum of the worths of PI and P2.
## H209
> IF tho current task has just created a canonical specialization B of concept A, with respect to
> predicates PI and P2, \[i.e., two membera of B satisfy PI iff they satisfy P2\],
> THEN add tho following entry to tho Analogy facet of B
>      <A   P1   Operations-on-and-into(A)>
>      <B   P2   Those operations restricted to B's>
## H210
> When Canonize works on PI, P2 (two predicates), and produces an operation, F,
> both predicates must share a common Domain, of the form AxA for some concept A,
> and the now operation F can have <A-->A> as one of its Domain/range entries.
> If a canonical apecialization (say 'B') of A is defined, then the domain/rango of F can actually
> be tightened to <A --> B>, and it is alao worth explicitly storing tho redundant entry <B-->B>.
## H211
> In the same situation as the last rule,
> 
> One conjecture is that PI and P2 are equal, when restricted to working on pairs of B's [i.e.,
> pairs of Canonical A's, A's which are in F(A), range items for F, items x which are the
> image F(a) of some a elementof A].

# Cananoize suggest
## h212
TODO
## h213
TODO
## h214
TODO
## h215
TODO
## h216
TODO

# Parallel-Replace suggest
## h217
TODO
## h218
TODO
# Restrict fillin
## h219
TODO
## h220
TODO
## h221
TODO

# Invert fillin
## h222
> When filling in definitions for an Inverse F" of the active concept F,
> One "Sufficent Defn" entry can simply be a blind search through the examples of F.
# Invert suggest
## h223
>After creating an inverted form F^-1 of some operation F,
>
> If the only definition and algorithm entries are the "obvious" inefficient ones,
> Then consider the task: "Fill in algorithms for F , because the old blind search is just too
> awful to tolerate.

# Logical-combine suggest
## h225
TODO
## h226
TODO
# Logical-combine interest
## h227
TODO
## h228
TODO
## h229
TODO

# Structure fillin
## h230

> To fill in examples of a kind of structure S,
>
> Start with an empty S, pluck any other member of Examples(Structure), and transfer
> members one at a time from the random structure into the embryonic S. Finally, check
> that the resultant S really satisfies S.Defn.

## h231

> To fill in specializations of a kind of structure,
> add a new constraint that each member must satisfy, or a constraint on all pairs of members,
> or a constraint on all pairs of distinct members, or a constraint which the structure is a
> whole must satisfy. Such a constraint is often merely a stipulation of being an example
> of an X, for some interesting concept X.

# Structure interest

## h232
## h233

# Ordered-structure fillin

## h234
## h235

# Ordered-structure check

## h236
## h237

# Ordered-structure interest

## h238

# Unordered-structure check

## h239

# Multi-element-structure fillin

## h240

# Sets suggest

## *h241*

> If P is a very interesting predicate over X,
>
> Then study these two sets: the members of X for which P holds, and the ones for which P fails.

# Sets interest

## h242








TODO< rules after h231 >

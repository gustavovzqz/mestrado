We present a framework for the verified programming of multi-tape Turing machines in Coq. Improving on prior work by Asperti and Ricciotti in Matita, we implement multiple layers of abstraction. The highest layer allows a user to implement nontrivial algorithms as Turing machines and verify their correctness, as well as time and space complexity compositionally. The user can do so without ever mentioning states, symbols on tapes or transition functions: They write programs in an imperative language with registers containing values of encodable data types, and our framework constructs corresponding Turing machines. As case studies, we verify a translation from multi-tape to single-tape machines as well as a universal Turing machine, both with polynomial time overhead and constant factor space overhead.

---
Notas no zotero.  Usam o Andrea Asperti and Wilmer Ricciotti. 2012. Formalizing Turing Machines. In Logic, Language, Information and Computation. Springer, 1–25. como principal fonte.

Criaram tatica The most advanced simplification tactic we use is called TMSimp

In total, we are sure that implementing a project like ours in a proof assistant without tactics is infeasible. Usaram setoids rewriting e um plugin chamado smpl. Não usaram mathcomp, bom eu procurar. Citam o uso facilitado do OPAM.

Buscar artigos que citam este.
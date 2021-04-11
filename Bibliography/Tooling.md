# Tooling
Techniques to implement languages and systems. Compilers, runtimes, etc.

### Help with Gerbil Scheme
* [GitHub Workflows CI for Gerbil](https://github.com/belmarca/gerbil-fwd/blob/master/.github/workflows/main.yml)

### Compilers
* Courses: [Jay McCarthy's](https://jeapostrophe.github.io/courses/2019/spring/406/course/), [William Bowman's](https://www.students.cs.ubc.ca/~cs-411/2020w2/index.html)
* [Nanopass compilers](https://nanopass.org/documentation.html), and [this example](https://github.com/akeep/scheme-to-c/blob/master/c.ss) or [that one](https://github.com/akeep/scheme-to-llvm), [this course](https://iucompilercourse.github.io/IU-P423-P523-E313-E513-Fall-2020/) with [video lectures](https://iu.mediaspace.kaltura.com/media/Compiler+Course%2C+September+1%2C+2020/1_7o6702no)
* [Urlang](https://github.com/soegaard/urlang), compiling from SEXP syntax with macros to JavaScript as a Racket `#lang` using a nanopass compiler.
* Not to be confused with Chlipala's [Ur](http://www.impredicative.com/ur/) is a very different language, that supports metaprogramming using row types.
* Daniel Patterson on [proving a compiler fully abstract](https://dbp.io/essays/2018-04-19-how-to-prove-a-compiler-fully-abstract.html)
* Abstract Abstract Machines, Virtual Virtual Machines...
* [Language Oriented Programming in Racket, a cultural anthropology](https://gumroad.com/l/lop-in-racket-cultural-anthro)

### Other Lisp code of interest
* [Nyxt browser](https://github.com/atlas-engineer/nyxt)

### Debugging
* Omniscient Debugging: [Pernosco](https://pernos.co/about/related-work/), [rr](https://rr-project.org), TTD, UndoDB, ODB, Chronon, TOD, Chronomancer, Qira, [Reven](https://www.tetrane.com/), SteamDrill.

### Persistence of Long-Running Activities
* [Sagas](https://dl.acm.org/doi/10.1145/38713.38742).
  Daniel Yokomizo says there are plenty of papers, blogs, videos, implementations, etc., about Sagas.
* [Spores](https://infoscience.epfl.ch/record/191239)
* [nippy (de)serializing Clojure fns](https://tech.redplanetlabs.com/2020/01/06/serializing-and-deserializing-clojure-fns-with-nippy/)
* prior art on serializing continuations in Scheme (Tube, Dreme, [ok](http://okmij.org/ftp/continuations/#shift-cgi), ...), Smalltalk (Seaside), and CL (uncommonweb, dwim.hu...)

### Structured Interactive Development

* [Hazel](https://hazel.org/)
* [ProjecturEd](https://github.com/projectured/projectured)
* [Cirru](http://cirru.org)
* [Lamdu](https://lamdu.org)
* [Luna (DAGs)](https://luna-lang.org)
* [Pure Data (DAGs)](https://puredata.info)

### Deployment

* [Deploying container and application services with Disnix](https://sandervanderburg.blogspot.com/2020/04/deploying-container-and-application.html)
* [Arion: Docker compose with NixOS images](https://github.com/hercules-ci/arion)
* [Graham Christensen: erase your darlings](https://grahamc.com/blog/erase-your-darlings)
* [Cachix](https://cachix.org/) (including [our cache](https://app.cachix.org/cache/mukn))
* See also [Fugue](https://fugue.co), [Darklang](https://darklang.com).

### Version Control
* Git
* [Fossil](https://fossil-scm.org/home/doc/trunk/www/index.wiki) by the SQLite author.

### Data Structures
* Purely Functional Data Structures:
 [Okasaki's book](https://www.cs.cmu.edu/~rwh/theses/okasaki.pdf),
 [a follow-up](https://cstheory.stackexchange.com/questions/1539/whats-new-in-purely-functional-data-structures-since-okasaki)

### Machine Learning
* [100 Must-Read NLP Papers](https://github.com/mhagiwara/100-nlp-papers)
* [Ergo](https://ergo.ought.org/en/latest/) to build predictive models

### Operating Systems:
* [Alexia Massalin's Synthesis](http://valerieaurora.org/synthesis/SynthesisOS/)

## To Sort
* Nix: [Overlays](https://nixos.org/nixpkgs/manual/#chap-overlays),
  [Typing Nix](https://www.tweag.io/posts/2017-05-23-typing-nix.html)
  ([tix-papers](https://github.com/regnat/tix-papers), [tix](https://github.com/regnat/tix))...
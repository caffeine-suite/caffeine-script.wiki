Related: 
* [[Good Design and Programming Languages]]
* [[Static Typing]]
* [[Graphic Design for Languages]]

TODO: Lots of redundancy in this section; clean it up!

### [Productivity is *Everything*](https://github.com/shanebdavis/caffeine-script/wiki/Programmer-Productivity)

I believe productivity matters more than anything else in programming. Programming is the most powerful tool ever invented. It is the only true meta-tool. It is a tool that allows you to create *any other tool*. With any [Turing-complete](https://en.wikipedia.org/wiki/Turing_completeness) programming-language, you can create any possible program including *any other programming language*, Turing-complete or not.

The meta-nature of programming means any improvement in productivity creates a virtuous feedback loop. When you can write programs faster, you can write tools faster that in turn help you be even more productive. In other words, productivity improvements are exponential.

### [Good Design and Programming Languages](https://github.com/shanebdavis/caffeine-script/wiki/Good-Design-and-Programming-Languages)

Design matters.

We have an unparalleled opportunity. Apple has finally convinced the world that end-user apps and devices need to be obsessively designed. However, the tools we use to write those apps are anything but well designed, even Apple's. By applying good design to programming we stand to reap massive rewards.

Design thinking is ultimately about productivity. It's about designing a tool to get the job done in the most efficient way possible over all possible metrics. That includes mental effort and physical effort, but it also includes emotional effort and  aesthetics.

I believe programming languages and tools should be beautifully designed. The most productive tools are also the most beautiful ones largely because of the concept of 'flow.' Flow is the most productive state-of-mind for programming, but any little thing can trip us out of out. That is why beautiful design matters. A beautifully designed product empowers us to enter and maintain a state of flow and maximize our productivity.

### [CaffeineScript's Design](https://github.com/shanebdavis/caffeine-script/wiki/Design)

> CaffeineScript's sole goal is to maximize productivity. Every design decision must (a) minimize the total effort (b) over a product's lifetime (c) for everyone working on it.

If you are visual, value reduced syntax and are looking for every productivity advantage, CaffeineScript may be for you.

CaffeineScript, or Caf for short, is built on JavaScript. While JavaScript is a powerful language, it is also low-level. It is effectively the assembly-language of the web. It is excessively verbose and has many ways to shoot yourself in the foot. No-one should have to hand-code assembly-language. Coding in any assembly-language is error-prone and tedious. There is no reason to limit ourselves to only what our assembly language can express.


## CaffeineScript's Design

Programming is the ultimate lever. Programming is both a tool and a meta-tool. Improving programming has an exponential effect on productivity. My goal is to minimize the effort (mental, physical, and time) it takes to build, test, and maintain programming products.

> CaffeineScript meta-goal, the goal all other goals serve, is to minimize the total effort over the entire lifetime of the product for everyone working on it.

#### Primary Design Strategies

* fun & pleasurable to use
* design for reading (we read 10-100x more code than we write)
* minimize tokens without sacrificing clarity

#### Philosophy

CaffeineScript is designed for freedom and flexibility. I'm philosophically opposed to language features who's sole purpose is to create restrictions (e.g. [static typing](#static-typing) or const). I'd rather empower the developer to create their own runtime validators and tests.

#### Common Themes

In practice, to meet my lofty goals, CaffeineScript's improvements fall into common themes:

- streamline NPM & CommonJs support
- maximize use of indention blocks
- eliminate 99% of matching-token use: {}, (), [], "", /* */
- minimize tokens overall
- minimize Javscript's warts

#### Syntax Errors Suggest Opportunities

While using CoffeeScript for many years I've often found places where I thought my code was logically consistent with the language and yet the compiler reported a syntax error. This suggests to me an opportunity for a more expressive language. You can read about my CoffeeScript specific inspirations [here](https://github.com/shanebdavis/caffeine-script/wiki/Coming%20from%20CoffeeScript#should-be-legal-in-coffeescript). I've also found, while writing CaffeineScript, that my own language's syntax errors sometimes suggest even more opportunities for increased expressiveness.

## Priorities

1. maximize programmer productivity
2. generate fast JavaScript
4. generate lean JavaScript
5. generate human-readable JavaScript

## Syntax Matters

I believe syntax matters. In my experience every line of code written gets edited at least 10 times and read at least 100 over the product's lifetime. Therefor, every token costs 10x - 100x more programmer-time overall compared to the initial cost of adding it.

#### Code is a Liability

The product of code is an asset. It creates value in the world. However, the code itself is a liability. It requires maintenance, reading, understanding, and editing. All of these things *cost* programmer time. A good way to reduce the cost of code is to reduce its size, as long as you can do so without losing clarity. When in doubt, less code is better code.

#### Minimize Tokens

This seemingly over-simplistic goal is actually quite powerful:

- Refactorability is the *only* code quality metric. If your code will literally never change again, it is 'dead' and can be discarded. What matters is how easy it is to change your code to fix bugs and meet new requirements.
- Reducing code size is the easiest and often most effective way to improve refactorability.
- Most good programming practices reduce code-size. The rest increase clarity.
- Simple rules are easier to follow for both novice and expert.

My overriding programming goal is therefore intentionally simple: 

> Write less code.

See: [[Counting Tokens]]

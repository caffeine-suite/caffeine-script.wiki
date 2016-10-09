### Primary Design Goal: Minimize total effort over the entire lifecycle of a product

Programming is the ultimate lever. Programming is both a tool and a meta-tool. Improving programming has an exponetial effect on productivity. My goal is to minimize the effort (mental, physical, and time) it takes to build, test, and maintain programming products.

### Primary Design Stragies

* fun & pleasurable to use
* design for reading (we read 10-100x more code than we write)
* minimize tokens without sacrificing clarity

#### Why Minimize Tokens?

Why I think this seemingly over-simplistic goal is powerful:

- Refactorability is the ONLY code quality metric
- Reducing code size is the easiest and often most effective way to improve refactorability.
- My overriding programming goal is intentionally simple: write less code.
- Most good programming practices reduce code-size. The rest increase clarity.
- I measure code size in tokens. It is an objective measure that is roughly proportional to the semantic complexity of the code - unlike line counts.
- "Without sacrificing clarity" is subjective.

#### How small or big should the language be?

With CaffeineMC, I thankfully don't have to answer this question. Everyone can choose for themselves.

#### Philosophy

* CaffeineScript is designed for freedom and flexibility. I'm philosophically opposed to language features who's sole purpose is to create restrictions (e.g. static typing or const). I'd rather empower the developer to create their own runtime validators and tests rather than add them as language features. That said, with the power of CaffeineMC, you can create your own language extensions to CaffeineScript to do whatever you want. At the end of the day, freedom and flexibility.
* CaffeineScript writes better JavaScript than you do.
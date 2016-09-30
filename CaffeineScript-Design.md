### Primary Design Goal: Minimize total effort over the entire lifecycle of a product

Programming is the ultimate lever. Programming is both a tool and a meta-tool. Improving programming has an exponetial effect on productivity. My goal is to minimize the effort (mental, physical, and time) it takes to build, test, and maintain programming products.

### Primary Design Stragies

* fun & pleasurable to use
* design for reading (we read 10x more code than we write)
* minimize tokens without sacrifcing clarity

#### Why Minimize Tokens?

Why I think this seemingly oversimplistic goal is powerful:

- Refactorability is the ONLY code quality metric
- Reducing code size is the easiest and often most effective way to improve refactorability.
- My overriding programming goal is intentionally simple: write less code.
- Most good programming practices reduce code-size. The rest increase clarity.
- I measure code size in tokens. It is an objective measure that is roughly proportional to the semantic complexity of the code - unlike line counts.
- "Without sacrificying clarity" is subjective.

#### How small or big should the language be?

With CaffeineMC, I thankfully don't have to answer this question. Everyone can choose for themselves.

# Improving CoffeeScript

CoffeeScript is my baseline. Given some of what I plan to do, I've decided it's better to start from scratch rather than fork CoffeeScript. I plan to make the base version of CaffeineScript close to CoffeeScript so it's easy to migrate. Broadly, here's what I hope to improve over CoffeeScript:

  * new, updated, refined features for cleaner, more expressive code
  * improved langauge consistency
  * keeping up with ES6



## Good Design and Programming Languages

Good design in programming, just like in anything else, is important. Sadly, good design principles are rarely applied to programming tools. I'm on a mission to change that. All well-designed things have the following properties. I aim to design CaffeineScript and it's related tools with these in mind:

* beautiful
* pleasurable to use
* discoverable
* singularly focused on minimizing physical and mental effort
  * less is more
  * hide clutter
  * streamline the most common work flows
  * prioritize common work-flows over uncommon

I look forward to the day when there are design awards for programing languages, editors, IDEs, compilers, debuggers, etc.

More on my design philosophy: [Amazingly Great Design @ EssenceAndArtifact.com](http://www.essenceandartifact.com/2014/07/amazingly-great-design-howto.html)


## CaffeineScript's Primary Design Goal: Minimize total effort over the entire lifecycle of a product

Programming is the ultimate lever. Programming is both a tool and a meta-tool. Improving programming has an exponential effect on productivity. My goal is to minimize the effort (mental, physical, and time) it takes to build, test, and maintain programming products.

### Primary Design Strategies

* fun & pleasurable to use
* design for reading (we read 10-100x more code than we write)
* minimize tokens without sacrificing clarity

#### Why Minimize Tokens?

Why I think this seemingly over-simplistic goal is powerful:

- Refactorability is the *only* code quality metric. If your code will literally never change again, it is 'dead' and can be discarded. What matters is how easy it is to change your code to fix bugs and meet new requirements.
- Reducing code size is the easiest and often most effective way to improve refactorability.
- My overriding programming goal is therefore intentionally simple: write less code.
- Most good programming practices reduce code-size. The rest increase clarity.
- I measure code size in tokens. It is an objective measure that is roughly proportional to the semantic complexity of the code - unlike line counts.
- "Without sacrificing clarity" is subjective and is often a question of language-brain-fit. That's OK. Choose the language that fits your brain.

#### Philosophy

CaffeineScript is designed for freedom and flexibility. I'm philosophically opposed to language features who's sole purpose is to create restrictions (e.g. [static typing](#static-typing) or const). I'd rather empower the developer to create their own runtime validators and tests.

#### Syntax Errors Suggest Opportunities

While using CoffeeScript for many years I've often found places where I thought my code was logically consistent with the language and yet the compiler reported a syntax error. This suggests to me an opportunity for a more expressive language. You can read about my CoffeeScript specific inspirations [here](https://github.com/shanebdavis/caffeine-script/wiki/Coming%20from%20CoffeeScript#should-be-legal-in-coffeescript). I've also found, while writing CaffeineScript, that my own language's syntax errors sometimes suggest an interesting opportunity for increased expressiveness.

#### Common Themes

In practice, to meet my lofty goals, CaffeineScript's improvements fall into common themes:

- streamline NPM & CommonJs support
- maximize use of indention blocks
- eliminate 99% of matching-token use: {}, (), [], "", /* */
- minimize tokens overall
- minimize Javscript's warts


## Syntax Matters

I believe syntax matters. In my experience every line of code written gets edited at least 10 times and read at least 100 over the product's lifetime. Therefor, every token costs 10x - 100x more programmer-time overall compared to the initial cost of adding it.

### Code is a Liability

The product of code is an asset. It creates value in the world. However, the code itself is a liability. It requires maintenance, reading, understanding, and editing. All of these things *cost* programmer time. A good way to reduce the cost of code is to reduce its size, as long as you can do so without losing clarity. When in doubt, less code is better code.


## Maximizing Programmer Productivity

I'm making this language for me, much as Matz did with Ruby. If you agree with the philosophy behind the language, maybe it's for you too.

All my projects are in CoffeeScript. I am maintaining almost 1700 coffee files. It's a great language, but I want more. I've been accumulating notes on how to make a better high-level language for Javascript since 2013. I now have over 200 notes. Most of them are coming to fruition in CaffeineScript.

All these ideas service one primary goal: maximize my productivity. In order to do that, I've ruthlessly reduced syntax, all but eliminated the need for matching-tokens, eliminated the possibility of certain common bugs, trivialized some common refactors and obsessed over language consistency. The result, to my delight, is something beautiful.

### Static Typing

It may be how my brain works, but static typing has never prevented a bug for me. I just don't seem to make the kinds of bugs that static typing catches. Instead, I find I waste an inordinate amount of time fighting with overly restrictive typing systems. I do think there is a role for type declarations: documentation and performance.

One of the biggest problems with static typing is it is *always* insufficient. There is always some sort of type-concept you want to represent that the language cannot capture. Instead, you start to shoehorn your solutions to fit the language. Over time it corrodes your thinking and prevents you from seeing superior solutions to problems. Runtime checking, on the other hand, is turing-complete-flexible, and it can easily be made performance-acceptable by disabling checking in production except end-points.

Of course, this is my opinion. Everyone should choose the language and tools that work best for them. I strongly **do not believe in one-size-fits-all**. It's about brain-tool-fit. To all the static-typing fans, cheers! This language isn't for you.

### Static Typing vs Testing

I'm also, as you might guess, a big believer in [TDD](https://en.wikipedia.org/wiki/Test-driven_development). Even in static-land, you need to write tests. If you have a good process, your tests will catch your bugs and communicate your intentions way better than static-typing can. Personally, I write tests and code in alternating order, not necessarily tests-first. What's important is that the testing framework keeps pace with your code and has high, but not necessarily 100% coverage. Getting those last few percent coverage can be very time-costly and it doesn't actually guarantee you've tested everything. 100% coverage often isn't cost-effective. 

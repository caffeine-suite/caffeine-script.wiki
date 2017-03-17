
## Good Design and Programming Languages

Good design in programming, just like in anything else, is important. Sadly, good design principles are rarely applied to programming tools. I'm on a mission to change that with all my tools but especially with CaffeineScript. All well-designed things have the following properties:

* beautiful
* pleasurable to use
* discoverable
* singularly focused on minimizing physical and mental
  * less is more
  * hide clutter
  * streamline the most common work flows
  * prioritize common work-flows over uncommon

I look forward to the day when there are design awards for programing languages, editors, IDEs, compilers, debuggers, etc.

More on my design philosophy: [Amazingly Great Design @ EssenceAndArtifact.com](http://www.essenceandartifact.com/2014/07/amazingly-great-design-howto.html)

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

#### Token-Cost Accounting

I measure code size in tokens. It is an objective measure that is roughly proportional to the semantic complexity of the code - unlike line counts. It enables us to make objective choices and have objective conversations about code quality. The qualification 'without sacrificing clarity' *is* subjective, though. How much reduction is too much is question of language-brain-fit, and it'll be different for everyone. That's OK. Choose the language that fits your brain.

Here's how I assess the cost of code:

##### KISS

Most of the time, I just count all tokens the same, but what is a "token"? 

> A token is an atomic, semantic unit of code. 

Here are my guidelines:

  * any operator, identifier, keyword is a token
  * white space is not a token, even though it has semantic meaning
  * Exceptions. These are all counted as 1 token:
    * empty brackets-pairs are one token each: (), {}, []
    * property names, essentially an indentifier followed by a colon, are one token: "foo: 123" is 2 tokens

##### Less Simple, Design-Focused Token Accounting

There are some tokens which are harder to refactor than others. As such, when designing a language, I try harder to eliminate high-cost tokens:

* Non-empty matching brackets: [ 1, 2, 3 ] is technically 7 tokens, but I think the brackets cost *at least* double in terms of mental effort to read and edit. So that sequence is at least an 9 mental-token-cost. I think they cost more than double if they are on separate lines - something CaffeineScript fully eliminates.
* Repeated identifiers can trip you up when refactoring and can violate DRY. Ex: {a, b} = c; d = {a, b} - create a new object out of the a and b fields of c. This one is a bit tricky since most indentifiers are used at least twice otherwise you wouldn't need them. I count both uses twice IF the second use really is redundant like the example above. A good test if the code is redundant is can you describe the code in plain English without using the indentifier name twice?
* Temp variables are an especially costly from of repeated-identifiers. They have additional costs of coming up with their name, and, since temp names are often opaque ("temp"), they take extra effort to comprehend while reading.

## Static Typing

Static typing is all the rage right now in JavaScript land, so I feel it's worth clarifying my position. 

#### For Finding Bugs

It may be how my brain works, but static typing has never prevented a bug for me. Or, more concretely, since I've switched from C++ to first Ruby and then JavaScript/CoffeeScript, I've never had a bug in a dynastic language that static typing would have caught. 'Never' may be slightly too strong, but I pay close attention to the patterns of my bugs, and I would have noted if a bug would have been caught by static typing. I just don't seem to make the kinds of bugs that static typing catches. Is it me, or are the claims of static-typing for bug prevention overblown? I don't know.

For me, what I do find is when I'm using statically typed languages (C++, Java and Objective-C), I waste an inordinate amount of time fighting with their overly restrictive type systems. 

One of the biggest problems with static typing is it is *always* insufficient. There is always some sort of type-concept I want to represent that the language cannot capture. Instead, I start to shoehorn my solutions to fit the language. Over time it corrodes my thinking and prevents me from seeing superior solutions to problems. Runtime checking, on the other hand, is turing-complete-flexible, and it can easily be made performant by disabling most checking in production.

Of course, this is my opinion. Everyone should choose the language and tools that work best for them. I strongly **do not believe in one-size-fits-all**. It's about brain-tool-fit. To all the static-typing fans, cheers! This language probably isn't for you.

#### Static Typing vs Testing

I'm also, as you might guess, a big believer in [TDD](https://en.wikipedia.org/wiki/Test-driven_development). Even in static-land, you need to write tests. If you have a good process, your tests will catch your bugs and communicate your intentions way better than static-typing can. 

Personally, I write tests and code in alternating order, not necessarily tests-first. What's important is that the testing framework keeps pace with your code and has high, but not necessarily 100% coverage. Getting those last few percent coverage can be very time-costly and it doesn't actually guarantee you've tested everything. 100% coverage often isn't cost-effective. 

#### Type Declarations for Documentation and Performance

I do think there is a role for type declarations, though. Structured documentation that smart editors and IDEs can use to give contextually relevant information is awesome. Type declarations can provide dramatic performance improvements, too. In particular, the ability to inline types has huge, untapped potential for JavaScript. I have thoughts on how to evolve CaffeineScript to take advantage of these down the road.
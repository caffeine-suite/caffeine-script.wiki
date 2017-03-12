# Productivity is *Everything**

Improvements in programming productivity have exponential effects. Programming is the ultimate meta-tool. It is a tool that lets you build tools. Even if you aren't writing compilers or frameworks, you are effectively always building some sort of reusable code - i.e. a tool - that lets you achieve your goals. The faster you can program tools the faster you can program tools. It's the most powerful feedback loop I know.

### CaffeineScript is Designed for Productivity

Writing hundreds of CoffeeScript files, I've noticed many little things that grind down my daily productivity. So, I wrote CaffeineScript. Here are some of the ways CaffeineScript makes me more productive:

* indent-blocks instead of brackets
  * indent-blocks reduce the need for escape chars
    * you can comment a comment-blocks without escapes
    * you can quote a quote-block without escapes
  * indent-blocks are faster and less error-prone to refactor
  * indent-blocks collapse nicely in editors
* reduce syntax
  * reduce the need for named temp vars 
  * streamlined literals
  * block method invocation
* prevent common JavaScript bugs
  * JavaScript == (=== instead of ==)
  * JavaScript truth (COMING SOON)
  * JavaScript toString (in interpolations, null and undefined are '', arrays are joined with '')
* prevent common CoffeeScript bugs
  * block scoping for comprehensions and loops
  * auto this-binding
* reducing friction
  * auto variable declaration
  * 99% less bracket matching
  * auto import
* consistency
  * simple logic for blocks
  * simple logic for binary line starts
* improved refactorability
  * smart-require 

### Static Typing?

It may be how my brain works, but static typing has never prevented a bug for me. I just don't seem to make the kinds of bugs that static typing catches. Instead, I find I waste an inordinate amount of time fighting with overly restrictive typing systems. I do think there is a role for type declarations.

### Footnotes

(*) Assuming your language is capable of meeting your projects requirements: performance, compatibility, target platforms, etc...

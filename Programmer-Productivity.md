# Productivity is *Everything*

Improvements in programming productivity have exponential effects. Programming is the ultimate meta-tool. It is a tool that lets you build tools. Even if you aren't writing compilers or frameworks, you are effectively always building some sort of reusable code - i.e. a tool - that lets you achieve your goals. The faster you can program tools the faster you can program tools. 

Programming productivity is the most powerful feedback-loop I know.

#### What about Requirements?

Productivity even supersedes requirements. If a language cannot meet your performance, compatibility or other requirements, then using it is a waste of time. i.e. Using it is negatively productive.

### CaffeineScript is Designed for Productivity

Writing hundreds of CoffeeScript files, I've noticed many little things that grind down my daily productivity. So, I wrote CaffeineScript. Here are some of the ways CaffeineScript makes me more productive:

* [[blocks instead of brackets]]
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
  * JavaScript == 
  * JavaScript truth (COMING SOON)
  * JavaScript toString 
* prevent common CoffeeScript bugs
  * block scoping for comprehensions and loops
  * [[smart this-binding]]
* reducing friction
  * auto variable declaration
  * [[eliminating bracket-matching]]
  * [[smart import]]
* consistency
  * simple logic for blocks
  * simple logic for [[binary line starts]]
* improved refactorability
  * [[smart require]]

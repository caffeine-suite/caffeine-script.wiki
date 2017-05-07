Related: [[Language Comparison]], [[Coming from CoffeeScript]]

CoffeeScript has the right ideas: everything should return a value, minimize syntax while improving readability, fix JavaScript's bad semantics. It just didn't go far enough. There is a lot of inconsistency in CoffeeScript where those ideals have only been partially achieved. 

1. CaffeineScript is founded on the idea that it is possible to do Indent-Block parsing *consistently* and *universally* throughout the language. [[Complete Indent-Block Parsing]] enables: 
	* unrestricted block [[Function Invocation]]
	* block [[array literals]]
	* block [[comments]]
	* block [[string literals]]
	* and [more](https://github.com/shanebdavis/caffeine-script/wiki/Blocks-Instead-of-Brackets)...
2. [[Modules and CommonJS]]
    * 90% reduction in module-related code completely changes how you use them.
3. Implicit and Block [[Array Literals]] eliminate the need for []-matching, reduce syntax and improve readability.
4. Readability
5. Refactorability
6. Streamlined syntax (60% < JavaScript, 10% < CoffeeScript)
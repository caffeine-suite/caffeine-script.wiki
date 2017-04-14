Related: [[Semantic Changes]]

### Caffeine Truth (coming soon)

In CaffeineScript, truth is simple and useful:

* FALSE: `false`, `undefined` and `null`
* TRUE: everything else

If you are familiar with Ruby, CaffeineTruth is basically RubyTruth.

### Where It Applies

```coffeescript
# In all the following examples, 
#  a is tested with: Caf.true(a)

if a...
unless a...
while a...
until a...

a && ... 
a || ... 
!a
```
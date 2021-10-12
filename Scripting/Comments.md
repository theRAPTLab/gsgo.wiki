You can insert comments using `//`.

e.g.
```
// Count number of predators
```

#### Rules

* Comments need to be on their own lines, they cannot be inserted AFTER GEMSCRIPT. e.g.
```
prop energyLevel setTo 5 // THIS IS NOT A VALID COMMENT
```
Unpredictable things will happen with inline comments.  Most likely they will be treated as additional parameters for the GEMSCRIPT keyword.
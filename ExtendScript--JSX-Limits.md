#### unsupported techniques

- `const isValid =(doc)=> {`
- `if (str.includes('foo'))`
- `let x=2`
- `a.push(...b)`
- `str.replaceAll('before', 'after')`
- `typeof varName`

#### random stuff

- `break;` and `continue;` must have a semicolon or an error will be thrown

#### errors

> a syntax error in a `jsx` file will cause the previous known good version to be used

This can make debugging difficult, because the panel may not be using the most recent version of the script.

There are two workarounds:
- add `alert(0)` at the top of the script and to increment the `0` with each modification
- remove all references to the `jsx` script, restart Illustrator, then re-add the references
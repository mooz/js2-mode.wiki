This page lists most of the user-visible changes.

Popular indentation style
-------------------------

When `js2-consistent-level-indent-inner-bracket-p` is non-nil
    
    [foo, bar, baz].forEach(function (v) {
        if (validate(v))
            process(v);
    });
    
    [a, b, c].some(function (v) {
        return validate(v);
    });

When `js2-consistent-level-indent-inner-bracket-p` is nil
(Same as the original js2-mode's indentation)

    [foo, bar, baz].forEach(function (v) {
                                if (validate(v))
                                    process(v);
                            });
    
    [a, b, c].some(function (v) {
                       return validate(v);
                   });

Pretty multi-line variable declaration
--------------------------------------

In the original mode,

    var foo = 10,
    bar = 20,
    baz = 30;

In this mode, when the value `js2-pretty-multiline-decl-indentation-p` is non-nil,

    var foo = 10,
        bar = 20,
        baz = 30;

Abbreviated destructuring assignments
-------------------------------------

    let {a, b}       = {a: 10, b: 20}; // Abbreviated   (Not supported in the original mode)
    let {a: a, b: b} = {a: 10, b: 20}; // Same as above (Supported in the original mode)

    (function ({responseText}) { /* */ })(xhr); // As the argument of function

    for (let [k, { name, age }] in Iterator(obj)) // nested
        print(k, name, age);

Expression closure in property value
------------------------------------

    let worker = {
        get age() 20,
        get sex() "male",
        fire: function () _fire()
    };

Fix for odd indentation of "else if" with no braces
---------------------------------------------------

In the original mode,

    if (foo)
        return foo;
    else if (bar)
    return bar;      // here

In this mode,

    if (foo)
        return foo;
    else if (bar)
        return bar;  // fixed

Imenu support for function nesting
----------------------------------

Supports function nesting and anonymous wrappers:

    (function() {
      var foo = function() {
        function bar() { // shown as foo.bar.<definition-1>
          function baz() {} // foo.bar.baz
          var qux = function() {}; // foo.bar.quux
        }
      };
    });

Examples of output:

* [jQuery 1.5](https://gist.github.com/845449)
* [Underscore.js](https://gist.github.com/824262)
* [Backbone.js](https://gist.github.com/824260)

No support for library-specific extension methods like `$.extend`.

Undeclared/external variables highlighting
----------------------------------------

Original mode highlights them only on the left side of assignments:

    var house;
    hose = new House(); // highlights "hose"

Here they are highlighted in all expressions:
    
    function feed(fishes, food) {
        for each (var fish in fshes) { // highlights "fshes"
            food.feed(fsh); // highlights "fsh"
        }
        hood.discard(); // highlights "hood"
    }

Destructuring assignments and array comprehensions (JS 1.7) are supported:

    let three, [one, two] = [1, 2];
    thee = one + two; // highlights "thee" 

    function revenue(goods) {
        // highlights "coast"
        return [price - coast for each ({price, cost} in goods)].reduce(add);
    }

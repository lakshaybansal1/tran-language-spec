# tran-language-spec

[Run Tran Playground](https://lakshaybansal1.github.io/tran-language-spec/)

The Java project includes a lexer, parser, abstract syntax tree and interpreter. The browser playground runs a JavaScript subset locally. It supports classes, constructors, methods, expressions, conditional loops and console output. Interfaces, iterator loops and full type checking are outside this edition.

Try the temperature example from [Celsius.tran](src/Tests/Celsius.tran) and [Fahrenheit.tran](src/Tests/Fahrenheit.tran). Change `new celsius(10)` to `new celsius(100)` and press **Run**. The round trip should print 100, 212 and 100.

Open `docs/index.html` directly for offline use. GitHub Pages publishes this folder from `main`.

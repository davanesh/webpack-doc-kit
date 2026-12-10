# parser

**`Experimental`**

exposed as `webpack.javascript.syntax.parser`; unstable API

## Namespaces

- [defaultOptions](namespaces/defaultOptions.md)
- [tokContexts](namespaces/tokContexts.md)
- [tokTypes](namespaces/tokTypes.md)

## Class: `Parser`

**`Experimental`**

The ECMAScript parser webpack owns, ported from acorn 8.18.0 so the bundler
ships no parser dependency. `WebpackParser` below subclasses it and
overrides the hot paths.
acorn source: https://github.com/acornjs/acorn/blob/8.18.0/acorn/src/state.js

### Extends

- {JavascriptTokenizer}

### Extended by

- {WebpackParser}

### Constructors

#### `new Parser(options, input[, startPos])`

> Stability: 1 - Experimental

* `options` {Partial}
* `input` {string}
* `startPos` {number}
* Returns: {JavascriptSyntaxParser}

**`Experimental`**

### Properties

* `awaitIdentPos` {number} 
* `awaitPos` {number} 
* `containsEsc` {boolean} 
* `context` {TokContextLike[]} 
* `curLine` {number} 
* `end` {number} 
* `endLoc` {Position} 
* `exprAllowed` {boolean} 
* `inModule` {boolean} 
* `input` {string} 
* `inTemplateElement` {boolean} 
* `keywords` {RegExp} 
* `labels` {LabelLike[]} 
* `lastTokEnd` {number} 
* `lastTokStart` {number} 
* `lineStart` {number} 
* `options` {ResolvedOptionsSyntaxParser} 
* `parsing` {boolean} Set by the parse entry points; a parser that only hands out tokens
keeps its top-level scope and reads its contexts instead.
* `pos` {number} 
* `potentialArrowAt` {number} 
* `privateNameStack` {any[]} 
* `regexpState` {RegExpValidationState} 
* `reservedWords` {RegExp} 
* `reservedWordsStrict` {RegExp} 
* `reservedWordsStrictBind` {RegExp} 
* `scopeStack` {ParserScope[]} 
* `sourceFile` {string} 
* `start` {number} 
* `startLoc` {Position} 
* `strict` {boolean} 
* `type` {TokenType} 
* `undefinedExports` {Record} 
* `value` {any} 
* `yieldPos` {number} 

### Methods

#### `[iterator]()`

> Stability: 1 - Experimental

* Returns: {Iterator}

**`Experimental`**

#### `braceIsBlock(prevType)`

> Stability: 1 - Experimental

* `prevType` {TokenType}
* Returns: {boolean}

**`Experimental`**

Whether a `{` here opens a block rather than an object literal, which the
token before it decides.

#### `curContext()`

> Stability: 1 - Experimental

* Returns: {TokContextLike}

**`Experimental`**

#### `curPosition()`

> Stability: 1 - Experimental

* Returns: {Position}

**`Experimental`**

#### `enterScope(flags)`

> Stability: 1 - Experimental

* `flags` {number}
* Returns: {void}

**`Experimental`**

#### `finishOp(type, size)`

> Stability: 1 - Experimental

* `type` {TokenType}
* `size` {number}
* Returns: {void}

**`Experimental`**

#### `finishToken(type[, value])`

> Stability: 1 - Experimental

* `type` {TokenType}
* `value` {any}
* Returns: {void}

**`Experimental`**

#### `fullCharCodeAt(pos)`

> Stability: 1 - Experimental

* `pos` {number}
* Returns: {number}

**`Experimental`**

#### `fullCharCodeAtPos()`

> Stability: 1 - Experimental

* Returns: {number}

**`Experimental`**

#### `getToken()`

> Stability: 1 - Experimental

* Returns: {Token}

**`Experimental`**

#### `getTokenFromCode(code)`

> Stability: 1 - Experimental

* `code` {number}
* Returns: {void}

**`Experimental`**

#### `inGeneratorContext()`

> Stability: 1 - Experimental

* Returns: {boolean}

**`Experimental`**

Whether the enclosing function is a generator. A parse reads its scope: a
method's `*` pushes no `function` context, which only the tokenizer reads.
The tokenizer alone enters no function scope, so it reads its contexts.

#### `initialContext()`

> Stability: 1 - Experimental

* Returns: {TokContextLike[]}

**`Experimental`**

#### `invalidStringToken(position, message)`

> Stability: 1 - Experimental

* `position` {number}
* `message` {string}
* Returns: {void}

**`Experimental`**

Report a bad escape, unless it sits in a tagged template, where the raw
text is still well-formed and only the cooked value is lost.

#### `next([ignoreEscapeSequenceInKeyword])`

> Stability: 1 - Experimental

* `ignoreEscapeSequenceInKeyword` {boolean}
* Returns: {void}

**`Experimental`**

Move past the current token.
acorn source: https://github.com/acornjs/acorn/blob/8.18.0/acorn/src/tokenize.js

#### `nextToken()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

#### `raise(pos, message)`

> Stability: 1 - Experimental

* `pos` {number}
* `message` {string}
* Returns: {never}

**`Experimental`**

Report a parse error, naming where in the source it was found.
acorn source: https://github.com/acornjs/acorn/blob/8.18.0/acorn/src/location.js

#### `raiseRecoverable(pos, message)`

> Stability: 1 - Experimental

* `pos` {number}
* `message` {string}
* Returns: {void}

**`Experimental`**

An error the parse can go on past: `parseProgram` reports it and goes on.

#### `readCodePoint()`

> Stability: 1 - Experimental

* Returns: {number}

**`Experimental`**

#### `readEscapedChar(inTemplate)`

> Stability: 1 - Experimental

* `inTemplate` {boolean}
* Returns: {string}

**`Experimental`**

#### `readHexChar(len)`

> Stability: 1 - Experimental

* `len` {number}
* Returns: {number}

**`Experimental`**

#### `readHtmlOpenAsOperators(pos)`

> Stability: 1 - Experimental

* `pos` {number}
* Returns: {void}

**`Experimental`**

A module reads `<!--` as `<`, `!` and `--`, where a script, as webpack
emits a module into, reads an HTML-style comment.

#### `readInt(radix[, len][, maybeLegacyOctalNumericLiteral])`

> Stability: 1 - Experimental

* `radix` {number}
* `len` {number}
* `maybeLegacyOctalNumericLiteral` {boolean}
* Returns: {number}

**`Experimental`**

Read digits in the given radix, or `null` where none were there or the
count did not match what an escape asked for.

#### `readInvalidTemplateToken()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

#### `readNumber(startsWithDot)`

> Stability: 1 - Experimental

* `startsWithDot` {boolean}
* Returns: {void}

**`Experimental`**

#### `readRadixNumber(radix)`

> Stability: 1 - Experimental

* `radix` {number}
* Returns: {void}

**`Experimental`**

#### `readRegexp()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

#### `readString(quote)`

> Stability: 1 - Experimental

* `quote` {number}
* Returns: {void}

**`Experimental`**

#### `readTmplToken()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

#### `readToken(code)`

> Stability: 1 - Experimental

* `code` {number}
* Returns: {void}

**`Experimental`**

#### `readTokenCaret()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

#### `readTokenDot()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

#### `readTokenEqExcl(code)`

> Stability: 1 - Experimental

* `code` {number}
* Returns: {void}

**`Experimental`**

#### `readTokenLtGt(code)`

> Stability: 1 - Experimental

* `code` {number}
* Returns: {void}

**`Experimental`**

#### `readTokenMultModuloExp(code)`

> Stability: 1 - Experimental

* `code` {number}
* Returns: {void}

**`Experimental`**

#### `readTokenNumberSign()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

#### `readTokenPipeAmp(code)`

> Stability: 1 - Experimental

* `code` {number}
* Returns: {void}

**`Experimental`**

#### `readTokenPlusMin(code)`

> Stability: 1 - Experimental

* `code` {number}
* Returns: {void}

**`Experimental`**

#### `readTokenQuestion()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

#### `readTokenSlash()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

#### `readWord()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

#### `readWord1()`

> Stability: 1 - Experimental

* Returns: {string}

**`Experimental`**

Read an identifier's text, recording in `containsEsc` whether any of it
was written as an escape - which stops it reading as a keyword.

#### `skipBlockComment()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

#### `skipLineComment(startSkip)`

> Stability: 1 - Experimental

* `startSkip` {number}
* Returns: {void}

**`Experimental`**

#### `skipSpace()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

#### `strictDirective(start)`

> Stability: 1 - Experimental

* `start` {number}
* Returns: {boolean}

**`Experimental`**

Whether a directive prologue starting at `start` opens with `"use strict"`.
acorn source: https://github.com/acornjs/acorn/blob/8.19.0/acorn/src/parseutil.js

#### `tryReadTemplateToken()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

#### `unexpected([pos])`

> Stability: 1 - Experimental

* `pos` {number}
* Returns: {never}

**`Experimental`**

#### `updateContext(prevType)`

> Stability: 1 - Experimental

* `prevType` {TokenType}
* Returns: {void}

**`Experimental`**

#### `validateRegExpFlags(state)`

> Stability: 1 - Experimental

* `state` {RegExpValidationState}
* Returns: {void}

**`Experimental`**

Check a regexp literal's flags.
acorn source: https://github.com/acornjs/acorn/blob/8.18.0/acorn/src/regexp.js

#### `validateRegExpPattern(state)`

> Stability: 1 - Experimental

* `state` {RegExpValidationState}
* Returns: {void}

**`Experimental`**

Check a regexp literal's pattern, re-reading it once a group name shows
that the named-capture goal symbol was the right one.

#### Static method: `tokenizer(input[, options])`

> Stability: 1 - Experimental

* `input` {string}
* `options` {Partial}
* Returns: {JavascriptSyntaxParser}

**`Experimental`**

***

## Class: `ParserPosition`

**`Experimental`**

Mirror of acorn's `Position` (line/column pair with its `offset` helper),
served by the owned `raise`/`curPosition`.
acorn source: https://github.com/acornjs/acorn/blob/8.18.0/acorn/src/locutil.js

### Constructors

#### `new ParserPosition(line, col)`

> Stability: 1 - Experimental

* `line` {number}
* `col` {number}
* Returns: {ParserPosition}

**`Experimental`**

### Properties

* `column` {number} 
* `line` {number} 

### Methods

#### `offset(n)`

> Stability: 1 - Experimental

* `n` {number}
* Returns: {ParserPosition}

**`Experimental`**

***

## Class: `ParserSourceLocation`

**`Experimental`**

The `loc` a node carries when `options.locations` is on.

### Constructors

#### `new ParserSourceLocation(p[, start][, end])`

> Stability: 1 - Experimental

* `p` {object}
* `start` {PositionLike}
* `end` {PositionLike}
* Returns: {ParserSourceLocation}

**`Experimental`**

### Properties

* `end` {PositionLike} 
* `source` {string} 
* `start` {PositionLike} 

***

## Class: `Position`

**`Experimental`**

A `{ line, column }` pair, as `options.locations` reports one.

### Constructors

#### `new Position(line, col)`

> Stability: 1 - Experimental

* `line` {number}
* `col` {number}
* Returns: {Position}

**`Experimental`**

### Properties

* `column` {number} 
* `line` {number} 

### Methods

#### `offset(n)`

> Stability: 1 - Experimental

* `n` {number}
* Returns: {Position}

**`Experimental`**

***

## Class: `ScopeLog`

**`Experimental`**

What a parse with `scopes` saw of names and scopes, in the order it saw
them, keyed by where each name starts: a name can be an object or a tree
node at that point, and a key the parser writes late still starts where it is.
 exposed as `webpack.javascript.syntax.scopes.ScopeLog`; unstable API

### Constructors

#### `new ScopeLog()`

> Stability: 1 - Experimental

* Returns: {ScopeLog}

**`Experimental`**

### Properties

* `blockStarts` {number[]} 
* `blockTypes` {string[]} 
* `count` {number} 
* `ends` {number[]} 
* `infos` {number[]} 
* `names` {string[]} 
* `paramBoundaries` {number[]} 
* `scopeCount` {number} 
* `scopeEnds` {number[]} 
* `scopeFlags` {number[]} 
* `scopeStarts` {number[]} 
* `scopeTypes` {string[]} 
* `shorthandCount` {number} 
* `shorthands` {number[]} 
* `starts` {number[]} 

### Methods

#### `add(kind, start, end, name, binds, reads)`

> Stability: 1 - Experimental

* `kind` {number}
* `start` {number}
* `end` {number}
* `name` {string}
* `binds` {number}
* `reads` {number}
* Returns: {void}

**`Experimental`**

#### `read(start, end, name)`

> Stability: 1 - Experimental

* `start` {number}
* `end` {number}
* `name` {string}
* Returns: {void}

**`Experimental`**

Logs a name an expression reads, the most common event.

#### `readDeclared(from, to)`

> Stability: 1 - Experimental

* `from` {number}
* `to` {number}
* Returns: {void}

**`Experimental`**

Counts one more read of each name declared from `from` to `to`, as an
initializer or a loop head writes them.

#### `reset()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

Empties the log for the next parse; its arrays keep their room, so a log
reused across parses grows once rather than on every parse.

#### `scope(type, blockType, blockStart, from, to, flags, paramBoundary)`

> Stability: 1 - Experimental

* `type` {string}
* `blockType` {string}
* `blockStart` {number}
* `from` {number}
* `to` {number}
* `flags` {number}
* `paramBoundary` {number}
* Returns: {void}

**`Experimental`**

#### `shorthand(start)`

> Stability: 1 - Experimental

* `start` {number}
* Returns: {void}

**`Experimental`**

***

## Class: `SyntaxTree`

**`Experimental`**

A JavaScript syntax tree held as a struct of arrays: a node is an integer
id from 1, `0` is no node, and it reads as the CSS and HTML paths do.
 exposed as `webpack.javascript.syntax.parser.SyntaxTree`; unstable API

### Constructors

#### `new SyntaxTree()`

> Stability: 1 - Experimental

* Returns: {JavascriptSyntaxTree}

**`Experimental`**

### Properties

* `size` {number} 

### Methods

#### `add(type, start, end)`

> Stability: 1 - Experimental

* `type` {number}
* `start` {number}
* `end` {number}
* Returns: {number}

**`Experimental`**

#### `addEstree(root[, input][, skipUnknown])`

> Stability: 1 - Experimental

* `root` {EstreeInput}
* `input` {string}
* `skipUnknown` {boolean}
* Returns: {number}

**`Experimental`**

Writes a parsed node and everything under it, children before their
parent in source order, as the parser writes; a child already written
stands as its id.

#### `addList(items, count)`

> Stability: 1 - Experimental

* `items` {number[]}
* `count` {number}
* Returns: {number}

**`Experimental`**

#### `addLiteralNode(start, end, value, raw)`

> Stability: 1 - Experimental

* `start` {number}
* `end` {number}
* `value` {TreeValue}
* `raw` {string}
* Returns: {TreeNode}

**`Experimental`**

`addNode` for a literal, its value and raw text written in place, as a
parse writes one for every string and number.

#### `addNode(type, start, end, flags[, slot0][, slot1][, slot2][, slot3])`

> Stability: 1 - Experimental

###### T

`T` *extends* {string} = {string}
* `type` {number|TreeTypeCode}
* `start` {number}
* `end` {number}
* `flags` {number}
* `slot0` {number}
* `slot1` {number}
* `slot2` {number}
* `slot3` {number}
* Returns: {TreeNode}

**`Experimental`**

Writes a node from its record, each slot a child node, a list from
`addList` or a value from `addValue`, `0` or left out for none.

#### `addNode0(type, start, end, flags)`

> Stability: 1 - Experimental

###### T

`T` *extends* {string} = {string}
* `type` {number|TreeTypeCode}
* `start` {number}
* `end` {number}
* `flags` {number}
* Returns: {TreeNode}

**`Experimental`**

`addNode` for a node whose record holds no slot, as `this`.

#### `addNode2(type, start, end, flags, slot0, slot1)`

> Stability: 1 - Experimental

###### T

`T` *extends* {string} = {string}
* `type` {number|TreeTypeCode}
* `start` {number}
* `end` {number}
* `flags` {number}
* `slot0` {number}
* `slot1` {number}
* Returns: {TreeNode}

**`Experimental`**

`addNode` for a node whose record holds two slots, as a member
expression or a call does, written without reading its slot count.

#### `addValue([value])`

> Stability: 1 - Experimental

* `value` {string|number|bigint|boolean|RegExp|object}
* Returns: {number}

**`Experimental`**

#### `addValueNode(type, start, end, value)`

> Stability: 1 - Experimental

###### T

`T` *extends* {string} = {string}
* `type` {number|TreeTypeCode}
* `start` {number}
* `end` {number}
* `value` {TreeValue}
* Returns: {TreeNode}

**`Experimental`**

`addNode` for a node whose record is one value, as an identifier's name.

#### `appendEstree(object, input)`

> Stability: 1 - Experimental

* `object` {EstreeInput}
* `input` {string}
* Returns: {number}

**`Experimental`**

Writes a node a plugin built while this tree is read into it, keeping
the lazy objects already made reading the columns the write may grow.

#### `end(node)`

> Stability: 1 - Experimental

* `node` {number}
* Returns: {number}

**`Experimental`**

#### `estree(node)`

> Stability: 1 - Experimental

* `node` {number}
* Returns: {ExpressionStatement|BlockStatement|StaticBlock|EmptyStatement|DebuggerStatement|WithStatement|ReturnStatement|LabeledStatement|BreakStatement|ContinueStatement|IfStatement|SwitchStatement|ThrowStatement|TryStatement|WhileStatement|DoWhileStatement|ForStatement|ForInStatement|ForOfStatement|FunctionDeclaration|VariableDeclaration|ClassDeclaration|ImportDeclaration|ExportNamedDeclaration|ExportDefaultDeclaration|ExportAllDeclaration|Identifier|PrivateIdentifier|SimpleLiteral|RegExpLiteral|BigIntLiteral|VariableDeclarator|Property|ClassBody|Program|SpreadElement|Super|PropertyDefinition|MethodDefinition|TemplateElement|SwitchCase|CatchClause|FunctionExpression|ArrowFunctionExpression|AssignmentProperty|ClassExpression|MemberExpression|SimpleCallExpression|NewExpression|BinaryExpression|LogicalExpression|AssignmentExpression|AwaitExpression|YieldExpression|UnaryExpression|UpdateExpression|ArrayExpression|ObjectExpression|ThisExpression|ConditionalExpression|TemplateLiteral|TaggedTemplateExpression|SequenceExpression|ChainExpression|ImportExpression|MetaProperty|ImportSpecifier|ImportDefaultSpecifier|ImportNamespaceSpecifier|ExportSpecifier|ObjectPattern|ArrayPattern|RestElement|AssignmentPattern}

**`Experimental`**

The ESTree object of a node of this tree, the same object each time:
the lazy one once `lazyEstree` was asked for, else as `toEstreeObject`
builds it without options.

#### `estreeObject(node[, options][, input])`

> Stability: 1 - Experimental

* `node` {number}
* `options` {EstreeObjectOptions}
* `input` {string}
* Returns: {ExpressionStatement|BlockStatement|StaticBlock|EmptyStatement|DebuggerStatement|WithStatement|ReturnStatement|LabeledStatement|BreakStatement|ContinueStatement|IfStatement|SwitchStatement|ThrowStatement|TryStatement|WhileStatement|DoWhileStatement|ForStatement|ForInStatement|ForOfStatement|FunctionDeclaration|VariableDeclaration|ClassDeclaration|ImportDeclaration|ExportNamedDeclaration|ExportDefaultDeclaration|ExportAllDeclaration|Identifier|PrivateIdentifier|SimpleLiteral|RegExpLiteral|BigIntLiteral|VariableDeclarator|Property|ClassBody|Program|SpreadElement|Super|PropertyDefinition|MethodDefinition|TemplateElement|SwitchCase|CatchClause|FunctionExpression|ArrowFunctionExpression|AssignmentProperty|ClassExpression|MemberExpression|SimpleCallExpression|NewExpression|BinaryExpression|LogicalExpression|AssignmentExpression|AwaitExpression|YieldExpression|UnaryExpression|UpdateExpression|ArrayExpression|ObjectExpression|ThisExpression|ConditionalExpression|TemplateLiteral|TaggedTemplateExpression|SequenceExpression|ChainExpression|ImportExpression|MetaProperty|ImportSpecifier|ImportDefaultSpecifier|ImportNamespaceSpecifier|ExportSpecifier|ObjectPattern|ArrayPattern|RestElement|AssignmentPattern}

**`Experimental`**

The ESTree object of a node of this tree as `toEstreeObject` builds it,
the same object for the same options. A long node reads each child from
the tree when its field is first read: a release copies what they read.

#### `evaluationSource(node)`

> Stability: 1 - Experimental

* `node` {number}
* Returns: {LazySource}

**`Experimental`**

The source an evaluation of a node reads: unpinned when a rebuild can
make the node again, so a release copies nothing for it.

#### `field(i, field, node)`

> Stability: 1 - Experimental

* `i` {number}
* `field` {number}
* `node` {number}
* Returns: {number}

**`Experimental`**

#### `fieldCount(field, node)`

> Stability: 1 - Experimental

* `field` {number}
* `node` {number}
* Returns: {number}

**`Experimental`**

#### `findNode(node, test)`

> Stability: 1 - Experimental

* `node` {number}
* `test` {object}
* Returns: {boolean}

**`Experimental`**

Walks a node and what it holds, each before its children in field order.

#### `flag(flag, node)`

> Stability: 1 - Experimental

* `flag` {number}
* `node` {number}
* Returns: {boolean}

**`Experimental`**

#### `htmlOpensAsOperators()`

> Stability: 1 - Experimental

* Returns: {number[]}

**`Experimental`**

Where the text reads `<!--` as `<`, `!` and `--`, as only a module does;
a script, the source's text set in one, would read a comment from there.

#### `lazyEstree(node)`

> Stability: 1 - Experimental

* `node` {number}
* Returns: {ExpressionStatement|BlockStatement|StaticBlock|EmptyStatement|DebuggerStatement|WithStatement|ReturnStatement|LabeledStatement|BreakStatement|ContinueStatement|IfStatement|SwitchStatement|ThrowStatement|TryStatement|WhileStatement|DoWhileStatement|ForStatement|ForInStatement|ForOfStatement|FunctionDeclaration|VariableDeclaration|ClassDeclaration|ImportDeclaration|ExportNamedDeclaration|ExportDefaultDeclaration|ExportAllDeclaration|Identifier|PrivateIdentifier|SimpleLiteral|RegExpLiteral|BigIntLiteral|VariableDeclarator|Property|ClassBody|Program|SpreadElement|Super|PropertyDefinition|MethodDefinition|TemplateElement|SwitchCase|CatchClause|FunctionExpression|ArrowFunctionExpression|AssignmentProperty|ClassExpression|MemberExpression|SimpleCallExpression|NewExpression|BinaryExpression|LogicalExpression|AssignmentExpression|AwaitExpression|YieldExpression|UnaryExpression|UpdateExpression|ArrayExpression|ObjectExpression|ThisExpression|ConditionalExpression|TemplateLiteral|TaggedTemplateExpression|SequenceExpression|ChainExpression|ImportExpression|MetaProperty|ImportSpecifier|ImportDefaultSpecifier|ImportNamespaceSpecifier|ExportSpecifier|ObjectPattern|ArrayPattern|RestElement|AssignmentPattern}

**`Experimental`**

The lazy ESTree object of a node: it builds a child's object the first
time its field is read, so a node nothing reads gets none. From then on
`estree` serves these objects for every node of this tree.

#### `legacyAssert(node)`

> Stability: 1 - Experimental

* `node` {number}
* Returns: {boolean}

**`Experimental`**

#### `markLegacyAssert(node)`

> Stability: 1 - Experimental

* `node` {number}
* Returns: {void}

**`Experimental`**

Records that the legacy `assert` keyword opens a declaration's attributes.

#### `name(node)`

> Stability: 1 - Experimental

* `node` {number}
* Returns: {string}

**`Experimental`**

#### `nodeOf(object)`

> Stability: 1 - Experimental

* `object` {NodeEstreeIndex}
* Returns: {number}

**`Experimental`**

The node a lazy object of this tree stands for, the way back from `lazyEstree`.

#### `object(node)`

> Stability: 1 - Experimental

* `node` {number}
* Returns: {ExpressionStatement|BlockStatement|StaticBlock|EmptyStatement|DebuggerStatement|WithStatement|ReturnStatement|LabeledStatement|BreakStatement|ContinueStatement|IfStatement|SwitchStatement|ThrowStatement|TryStatement|WhileStatement|DoWhileStatement|ForStatement|ForInStatement|ForOfStatement|FunctionDeclaration|VariableDeclaration|ClassDeclaration|ImportDeclaration|ExportNamedDeclaration|ExportDefaultDeclaration|ExportAllDeclaration|Identifier|PrivateIdentifier|SimpleLiteral|RegExpLiteral|BigIntLiteral|VariableDeclarator|Property|ClassBody|Program|SpreadElement|Super|PropertyDefinition|MethodDefinition|TemplateElement|SwitchCase|CatchClause|FunctionExpression|ArrowFunctionExpression|AssignmentProperty|ClassExpression|MemberExpression|SimpleCallExpression|NewExpression|BinaryExpression|LogicalExpression|AssignmentExpression|AwaitExpression|YieldExpression|UnaryExpression|UpdateExpression|ArrayExpression|ObjectExpression|ThisExpression|ConditionalExpression|TemplateLiteral|TaggedTemplateExpression|SequenceExpression|ChainExpression|ImportExpression|MetaProperty|ImportSpecifier|ImportDefaultSpecifier|ImportNamespaceSpecifier|ExportSpecifier|ObjectPattern|ArrayPattern|RestElement|AssignmentPattern}

**`Experimental`**

A node's ESTree object, as `estree` makes it: a path's way to an object
for code that still reads one.

#### `pinSource()`

> Stability: 1 - Experimental

* Returns: {LazySource}

**`Experimental`**

The columns a reader of this tree's nodes keeps reading after the tree is
released and reused: a release copies them for it, as for a lazy object.

#### `place(first, last, offset)`

> Stability: 1 - Experimental

* `first` {number}
* `last` {number}
* `offset` {number}
* Returns: {void}

**`Experimental`**

Places nodes the editor parsed at one offset of the input, so a node
written nowhere in it starts and ends where it was put.

#### `pushChildren(node, out)`

> Stability: 1 - Experimental

* `node` {number}
* `out` {number[]}
* Returns: {void}

**`Experimental`**

Pushes a node's children in its fields' order, holes left out, for a
walk that reaches every node without naming each type's fields.

#### `range(node)`

> Stability: 1 - Experimental

* `node` {number}
* Returns: {number|number}

**`Experimental`**

#### `release()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

Hands the columns back once nothing reads the tree: the next tree reuses
small ones, and a large one's ArrayBuffers are freed at once, where they
would otherwise outlast the parse into the work after it.

#### `reserve(nodes, slots, lists, items)`

> Stability: 1 - Experimental

* `nodes` {number}
* `slots` {number}
* `lists` {number}
* `items` {number}
* Returns: {void}

**`Experimental`**

Grows the columns once to hold this many more nodes, slots, lists and
list items, where writing a tree of a known size would double them,
copying each column every time.

#### `reset()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

Forgets every node, keeping the columns for the next tree.

#### `set(node, name[, value])`

> Stability: 1 - Experimental

* `node` {number}
* `name` {string}
* `value` {string|number|bigint|boolean|RegExp|number[]|object}
* Returns: {void}

**`Experimental`**

Sets one field of a node: a child node, an array of them for a list,
`0` or null where ESTree has null.

#### `setPart(part, node, text)`

> Stability: 1 - Experimental

* `part` {number}
* `node` {number}
* `text` {string}
* Returns: {void}

**`Experimental`**

Sets the slot a node's record holds a part in.

#### `setRebuild(rebuild)`

> Stability: 1 - Experimental

* `rebuild` {object}
* Returns: {void}

**`Experimental`**

Lets a release skip copying the columns for readers of nodes the text
parses back to: such a reader parses the text again if it reads later.

#### `setType(node, type)`

> Stability: 1 - Experimental

* `node` {number}
* `type` {number}
* Returns: {void}

**`Experimental`**

Retypes a node whose record the new type reads the same, as an
expression the parser then reads as a pattern.

#### `setTypeEmpty(node, type)`

> Stability: 1 - Experimental

* `node` {number}
* `type` {number}
* Returns: {void}

**`Experimental`**

Retypes a node whose record the new type lays out otherwise, as a `while`
turned into a `for`: it keeps its id and gets an empty record of the new type.
 `javascript.syntax` tree; unstable API

#### `spliceList(node, field, index, removeCount, items)`

> Stability: 1 - Experimental

* `node` {number}
* `field` {number}
* `index` {number}
* `removeCount` {number}
* `items` {number[]}
* Returns: {void}

**`Experimental`**

Replaces `removeCount` items of a node's list field from `index` with
`items`, in place where the list shrinks or ends the item column.

#### `start(node)`

> Stability: 1 - Experimental

* `node` {number}
* Returns: {number}

**`Experimental`**

#### `textOf(part, node)`

> Stability: 1 - Experimental

* `part` {number}
* `node` {number}
* Returns: {string}

**`Experimental`**

#### `type(node)`

> Stability: 1 - Experimental

* `node` {number}
* Returns: {number}

**`Experimental`**

#### `value(node)`

> Stability: 1 - Experimental

* `node` {number}
* Returns: {string|number|bigint|boolean|RegExp|object}

**`Experimental`**

#### `writeChildren(node, out, at)`

> Stability: 1 - Experimental

* `node` {number}
* `out` {number[]}
* `at` {number}
* Returns: {number}

**`Experimental`**

Writes a node's children as `pushChildren` pushes them, from `at` on, so
a walk can reuse one list as its stack without resizing it.

***

## Class: `TokContext`

**`Experimental`**

A tokenizer context: what kind of brace, paren or template the tokenizer is
inside, which decides how the next `/` or `}` reads.

### Constructors

#### `new TokContext(token, isExpr[, preserveSpace][, override][, generator])`

> Stability: 1 - Experimental

* `token` {string}
* `isExpr` {boolean}
* `preserveSpace` {boolean}
* `override` {object}
* `generator` {boolean}
* Returns: {TokContext}

**`Experimental`**

### Properties

* `generator` {boolean} 
* `isExpr` {boolean} 
* `override` {object} 
* `preserveSpace` {boolean} 
* `token` {string} 

***

## Class: `Token`

**`Experimental`**

A token as `options.onToken` receives one.

### Constructors

#### `new Token(p)`

> Stability: 1 - Experimental

* `p` {JavascriptTokenizer}
* Returns: {Token}

**`Experimental`**

### Properties

* `end` {number} 
* `loc` {ParserSourceLocation} 
* `range` {number[]} 
* `start` {number} 
* `type` {TokenType} 
* `value` {any} 

***

## Class: `TokenType`

**`Experimental`**

A token's kind, carrying what the parser needs to know about it without
re-inspecting the source: whether an expression may follow, its binary
precedence, and how it updates the tokenizer's context.

### Constructors

#### `new TokenType(label[, conf])`

> Stability: 1 - Experimental

* `label` {string}
* `conf` {object}
* Returns: {TokenType}

**`Experimental`**

### Properties

* `beforeExpr` {boolean} 
* `binop` {number} 
* `isAssign` {boolean} 
* `isLoop` {boolean} 
* `keyword` {string} 
* `label` {string} 
* `postfix` {boolean} 
* `prefix` {boolean} 
* `startsExpr` {boolean} 
* `updateContext` {object} 

***

## Class: `WebpackParser`

**`Experimental`**

webpack's parser: acorn plus lazy `range` (no `loc` at all), Set-based scopes,
tokenizer fast paths, import attributes and import phases (with acorn's
`!forNew` guard, unlike the former `acorn-import-phases` package).

### Extends

- {JavascriptSyntaxParser}

### Constructors

#### `new WebpackParser(options, input[, startPos])`

> Stability: 1 - Experimental

* `options` {OptionsSyntaxParser|object}
* `input` {string}
* `startPos` {number}
* Returns: {WebpackParser}

**`Experimental`**

### Properties

* `allowDirectSuper` {boolean} 
* `allowNewDotTarget` {boolean} 
* `allowReturn` {boolean} 
* `allowSuper` {boolean} 
* `allowUsing` {boolean} 
* `awaitIdentPos` {number} 
* `awaitPos` {number} 
* `canAwait` {boolean} 
* `containsEsc` {boolean} 
* `context` {TokContextLike[]} 
* `curLine` {number} 
* `end` {number} 
* `endLoc` {Position} 
* `exprAllowed` {boolean} 
* `inAsync` {boolean} 
* `inClassStaticBlock` {boolean} 
* `inFunction` {boolean} 
* `inGenerator` {boolean} 
* `inModule` {boolean} 
* `input` {string} 
* `inTemplateElement` {boolean} 
* `keywords` {RegExp} 
* `labels` {LabelLike[]} 
* `lastTokEnd` {number} 
* `lastTokStart` {number} 
* `lineStart` {number} 
* `options` {ResolvedOptionsSyntaxParser} 
* `parsing` {boolean} Set by the parse entry points; a parser that only hands out tokens
keeps its top-level scope and reads its contexts instead.
* `pos` {number} 
* `potentialArrowAt` {number} 
* `privateNameStack` {any[]} 
* `regexpState` {RegExpValidationState} 
* `reservedWords` {RegExp} 
* `reservedWordsStrict` {RegExp} 
* `reservedWordsStrictBind` {RegExp} 
* `scopeStack` {ParserScope[]} 
* `sourceFile` {string} 
* `start` {number} 
* `startLoc` {Position} 
* `strict` {boolean} 
* `treatFunctionsAsVar` {number|boolean} 
* `type` {TokenType} 
* `undefinedExports` {Record} 
* `value` {any} 
* `yieldPos` {number} 

### Methods

#### `[iterator]()`

> Stability: 1 - Experimental

* Returns: {Iterator}

**`Experimental`**

#### `afterTrailingComma(tokType[, notNext])`

> Stability: 1 - Experimental

* `tokType` {TokenType}
* `notNext` {boolean}
* Returns: {boolean}

**`Experimental`**

#### `braceIsBlock(prevType)`

> Stability: 1 - Experimental

* `prevType` {TokenType}
* Returns: {boolean}

**`Experimental`**

Whether a `{` here opens a block rather than an object literal, which the
token before it decides.

#### `buildBinary(startPos, startLoc, left, right, op, logical)`

> Stability: 1 - Experimental

* `startPos` {number}
* `startLoc` {PositionLike}
* `left` {any}
* `right` {any}
* `op` {any}
* `logical` {boolean}
* Returns: {any}

**`Experimental`**

#### `canInsertSemicolon()`

> Stability: 1 - Experimental

* Returns: {boolean}

**`Experimental`**

#### `checkExport(exports, name, pos)`

> Stability: 1 - Experimental

* `exports` {any}
* `name` {any}
* `pos` {number}
* Returns: {void}

**`Experimental`**

#### `checkExpressionErrors([refDestructuringErrors][, andThrow])`

> Stability: 1 - Experimental

* `refDestructuringErrors` {any}
* `andThrow` {boolean}
* Returns: {boolean}

**`Experimental`**

#### `checkLocalExport([id])`

> Stability: 1 - Experimental

* `id` {any}
* Returns: {void}

**`Experimental`**

#### `checkLValInnerPattern([expr][, bindingType][, checkClashes])`

> Stability: 1 - Experimental

* `expr` {any}
* `bindingType` {number}
* `checkClashes` {any}
* Returns: {void}

**`Experimental`**

#### `checkLValPattern([expr][, bindingType][, checkClashes])`

> Stability: 1 - Experimental

* `expr` {any}
* `bindingType` {number}
* `checkClashes` {any}
* Returns: {void}

**`Experimental`**

#### `checkLValSimple([expr][, bindingType][, checkClashes])`

> Stability: 1 - Experimental

* `expr` {any}
* `bindingType` {number}
* `checkClashes` {any}
* Returns: {void}

**`Experimental`**

Check a target that may only be an identifier or member expression, and
record the binding it introduces.

#### `checkParams(node, allowDuplicates)`

> Stability: 1 - Experimental

* `node` {any}
* `allowDuplicates` {boolean}
* Returns: {void}

**`Experimental`**

#### `checkPatternErrors(refDestructuringErrors[, isAssign])`

> Stability: 1 - Experimental

* `refDestructuringErrors` {DestructuringErrors}
* `isAssign` {boolean}
* Returns: {void}

**`Experimental`**

#### `checkPropClash([prop][, propHash][, refDestructuringErrors])`

> Stability: 1 - Experimental

* `prop` {any}
* `propHash` {any}
* `refDestructuringErrors` {any}
* Returns: {void}

**`Experimental`**

Report a property name that may not be repeated: a getter or setter that
clashes, and under ES5 a repeated `init` in strict mode.

#### `checkYieldAwaitInDefaultParams()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

#### `curContext()`

> Stability: 1 - Experimental

* Returns: {TokContextLike}

**`Experimental`**

#### `curPosition()`

> Stability: 1 - Experimental

* Returns: {Position}

**`Experimental`**

#### `currentScope()`

> Stability: 1 - Experimental

* Returns: {ParserScope}

**`Experimental`**

#### `currentThisScope()`

> Stability: 1 - Experimental

* Returns: {ParserScope}

**`Experimental`**

#### `currentVarScope()`

> Stability: 1 - Experimental

* Returns: {ParserScope}

**`Experimental`**

#### `declareName(name, bindingType, pos)`

> Stability: 1 - Experimental

* `name` {string}
* `bindingType` {number}
* `pos` {number}
* Returns: {void}

**`Experimental`**

Record a name in the scope its binding belongs to, and report a name that
was already declared there.

#### `eat(type)`

> Stability: 1 - Experimental

* `type` {TokenType}
* Returns: {boolean}

**`Experimental`**

#### `eatContextual(name)`

> Stability: 1 - Experimental

* `name` {string}
* Returns: {boolean}

**`Experimental`**

#### `enterClassBody()`

> Stability: 1 - Experimental

* Returns: {any}

**`Experimental`**

#### `enterScope(flags)`

> Stability: 1 - Experimental

* `flags` {number}
* Returns: {void}

**`Experimental`**

#### `exitClassBody()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

#### `exitScope()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

#### `expect(type)`

> Stability: 1 - Experimental

* `type` {TokenType}
* Returns: {void}

**`Experimental`**

#### `expectContextual(name)`

> Stability: 1 - Experimental

* `name` {string}
* Returns: {void}

**`Experimental`**

#### `finishNode(node, type)`

> Stability: 1 - Experimental

* `node` {any}
* `type` {string}
* Returns: {any}

**`Experimental`**

#### `finishOp(type, size)`

> Stability: 1 - Experimental

* `type` {TokenType}
* `size` {number}
* Returns: {void}

**`Experimental`**

#### `finishToken(type[, value])`

> Stability: 1 - Experimental

* `type` {TokenType}
* `value` {any}
* Returns: {void}

**`Experimental`**

#### `followsDot()`

> Stability: 1 - Experimental

* Returns: {boolean}

**`Experimental`**

Whether the token before the current one is a `.` or a `?.`, read from
the text, as the parser no longer holds the type.

#### `fullCharCodeAt(pos)`

> Stability: 1 - Experimental

* `pos` {number}
* Returns: {number}

**`Experimental`**

#### `fullCharCodeAtPos()`

> Stability: 1 - Experimental

* Returns: {number}

**`Experimental`**

#### `getToken()`

> Stability: 1 - Experimental

* Returns: {Token}

**`Experimental`**

#### `getTokenFromCode(code)`

> Stability: 1 - Experimental

* `code` {number}
* Returns: {void}

**`Experimental`**

#### `inGeneratorContext()`

> Stability: 1 - Experimental

* Returns: {boolean}

**`Experimental`**

Whether the enclosing function is a generator. A parse reads its scope: a
method's `*` pushes no `function` context, which only the tokenizer reads.
The tokenizer alone enters no function scope, so it reads its contexts.

#### `initialContext()`

> Stability: 1 - Experimental

* Returns: {TokContextLike[]}

**`Experimental`**

#### `insertSemicolon()`

> Stability: 1 - Experimental

* Returns: {boolean}

**`Experimental`**

#### `invalidStringToken(position, message)`

> Stability: 1 - Experimental

* `position` {number}
* `message` {string}
* Returns: {void}

**`Experimental`**

Report a bad escape, unless it sits in a tagged template, where the raw
text is still well-formed and only the cooked value is lost.

#### `isAsyncFunction()`

> Stability: 1 - Experimental

* Returns: {boolean}

**`Experimental`**

Whether `async` here heads a function declaration, which no line break may
separate from the `function` keyword.

#### `isAsyncProp([prop])`

> Stability: 1 - Experimental

* `prop` {any}
* Returns: {boolean}

**`Experimental`**

#### `isAwaitUsing([isFor])`

> Stability: 1 - Experimental

* `isFor` {boolean}
* Returns: {boolean}

**`Experimental`**

#### `isClassElementNameStart()`

> Stability: 1 - Experimental

* Returns: {boolean}

**`Experimental`**

#### `isContextual(name)`

> Stability: 1 - Experimental

* `name` {string}
* Returns: {boolean}

**`Experimental`**

#### `isLet([context])`

> Stability: 1 - Experimental

* `context` {string}
* Returns: {boolean}

**`Experimental`**

Whether a `let` here opens a lexical declaration rather than naming a
variable, which needs a look-ahead past the keyword.

#### `isSimpleAssignTarget([expr])`

> Stability: 1 - Experimental

* `expr` {any}
* Returns: {boolean}

**`Experimental`**

#### `isUsing([isFor])`

> Stability: 1 - Experimental

* `isFor` {boolean}
* Returns: {boolean}

**`Experimental`**

#### `isUsingKeyword(isAwaitUsing[, isFor])`

> Stability: 1 - Experimental

* `isAwaitUsing` {boolean}
* `isFor` {boolean}
* Returns: {boolean}

**`Experimental`**

Whether `using` (or `await using`) here heads a declaration rather than
naming a variable.

#### `next([ignoreEscapeSequenceInKeyword])`

> Stability: 1 - Experimental

* `ignoreEscapeSequenceInKeyword` {boolean}
* Returns: {void}

**`Experimental`**

Move past the current token.
acorn source: https://github.com/acornjs/acorn/blob/8.18.0/acorn/src/tokenize.js

#### `nextToken()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

#### `overrideContext(tokenCtx)`

> Stability: 1 - Experimental

* `tokenCtx` {TokContextLike}
* Returns: {void}

**`Experimental`**

#### `parse()`

> Stability: 1 - Experimental

* Returns: {any}

**`Experimental`**

#### `parseArrowExpression(node, params, isAsync[, forInit])`

> Stability: 1 - Experimental

* `node` {any}
* `params` {any[]}
* `isAsync` {boolean}
* `forInit` {string|boolean}
* Returns: {any}

**`Experimental`**

#### `parseAssignableListItem([allowModifiers])`

> Stability: 1 - Experimental

* `allowModifiers` {boolean}
* Returns: {any}

**`Experimental`**

#### `parseAwait([forInit])`

> Stability: 1 - Experimental

* `forInit` {string|boolean}
* Returns: {any}

**`Experimental`**

#### `parseBindingAtom()`

> Stability: 1 - Experimental

* Returns: {any}

**`Experimental`**

#### `parseBindingList(close, allowEmpty, allowTrailingComma[, allowModifiers])`

> Stability: 1 - Experimental

* `close` {TokenType}
* `allowEmpty` {boolean}
* `allowTrailingComma` {boolean}
* `allowModifiers` {boolean}
* Returns: {any[]}

**`Experimental`**

#### `parseBindingListItem([param])`

> Stability: 1 - Experimental

* `param` {any}
* Returns: {any}

**`Experimental`**

#### `parseBlock([createNewLexicalScope][, node][, exitStrict])`

> Stability: 1 - Experimental

* `createNewLexicalScope` {boolean}
* `node` {any}
* `exitStrict` {boolean}
* Returns: {any}

**`Experimental`**

#### `parseCatchClauseParam()`

> Stability: 1 - Experimental

* Returns: {any}

**`Experimental`**

#### `parseClass([node][, isStatement])`

> Stability: 1 - Experimental

* `node` {any}
* `isStatement` {string|boolean}
* Returns: {any}

**`Experimental`**

#### `parseClassElement(constructorAllowsSuper)`

> Stability: 1 - Experimental

* `constructorAllowsSuper` {boolean}
* Returns: {any}

**`Experimental`**

#### `parseClassElementName([element])`

> Stability: 1 - Experimental

* `element` {any}
* Returns: {void}

**`Experimental`**

#### `parseClassField([field])`

> Stability: 1 - Experimental

* `field` {any}
* Returns: {any}

**`Experimental`**

#### `parseClassId([node][, isStatement])`

> Stability: 1 - Experimental

* `node` {any}
* `isStatement` {string|boolean}
* Returns: {void}

**`Experimental`**

#### `parseClassMethod(method, isGenerator, isAsync, allowsDirectSuper)`

> Stability: 1 - Experimental

* `method` {any}
* `isGenerator` {boolean}
* `isAsync` {boolean}
* `allowsDirectSuper` {boolean}
* Returns: {any}

**`Experimental`**

#### `parseClassStaticBlock(start)`

> Stability: 1 - Experimental

* `start` {number}
* Returns: {any}

**`Experimental`**

#### `parseClassSuper([node])`

> Stability: 1 - Experimental

* `node` {any}
* Returns: {void}

**`Experimental`**

#### `parseDynamicImport([node])`

> Stability: 1 - Experimental

* `node` {any}
* Returns: {any}

**`Experimental`**

#### `parseExport([node][, exports])`

> Stability: 1 - Experimental

* `node` {any}
* `exports` {any}
* Returns: {any}

**`Experimental`**

#### `parseExportAllDeclaration([node][, exports])`

> Stability: 1 - Experimental

* `node` {any}
* `exports` {any}
* Returns: {any}

**`Experimental`**

#### `parseExportDeclaration([node])`

> Stability: 1 - Experimental

* `node` {any}
* Returns: {any}

**`Experimental`**

#### `parseExportDefaultDeclaration()`

> Stability: 1 - Experimental

* Returns: {any}

**`Experimental`**

#### `parseExportSpecifier([exports])`

> Stability: 1 - Experimental

* `exports` {any}
* Returns: {any}

**`Experimental`**

#### `parseExportSpecifiers([exports])`

> Stability: 1 - Experimental

* `exports` {any}
* Returns: {any[]}

**`Experimental`**

#### `parseExprAtom([refDestructuringErrors][, forInit][, forNew])`

> Stability: 1 - Experimental

* `refDestructuringErrors` {any}
* `forInit` {string|boolean}
* `forNew` {boolean}
* Returns: {any}

**`Experimental`**

Read an expression that no operator binds into: a token that is an
expression on its own, or one that punctuation encloses.

#### `parseExpression([forInit][, refDestructuringErrors])`

> Stability: 1 - Experimental

* `forInit` {string|boolean}
* `refDestructuringErrors` {any}
* Returns: {any}

**`Experimental`**

Read a full expression, including the comma operator.
acorn source: https://github.com/acornjs/acorn/blob/8.18.0/acorn/src/expression.js

#### `parseExprImport([forNew])`

> Stability: 1 - Experimental

* `forNew` {boolean}
* Returns: {any}

**`Experimental`**

#### `parseExprOp(left, leftStartPos, leftStartLoc, minPrec[, forInit])`

> Stability: 1 - Experimental

* `left` {any}
* `leftStartPos` {number}
* `leftStartLoc` {PositionLike}
* `minPrec` {number}
* `forInit` {string|boolean}
* Returns: {any}

**`Experimental`**

Read binary operators by precedence climbing, stopping where an operator
binds less tightly than the caller is parsing.

#### `parseExprOps([forInit][, refDestructuringErrors])`

> Stability: 1 - Experimental

* `forInit` {string|boolean}
* `refDestructuringErrors` {any}
* Returns: {any}

**`Experimental`**

#### `parseExprSubscripts([refDestructuringErrors][, forInit])`

> Stability: 1 - Experimental

* `refDestructuringErrors` {any}
* `forInit` {string|boolean}
* Returns: {any}

**`Experimental`**

#### `parseFunction(node, statement[, allowExpressionBody][, isAsync][, forInit])`

> Stability: 1 - Experimental

* `node` {any}
* `statement` {number}
* `allowExpressionBody` {boolean}
* `isAsync` {boolean}
* `forInit` {string|boolean}
* Returns: {any}

**`Experimental`**

#### `parseFunctionBody([node][, isArrowFunction][, isMethod][, forInit])`

> Stability: 1 - Experimental

* `node` {any}
* `isArrowFunction` {boolean}
* `isMethod` {boolean}
* `forInit` {string|boolean}
* Returns: {void}

**`Experimental`**

#### `parseFunctionParams([node])`

> Stability: 1 - Experimental

* `node` {any}
* Returns: {void}

**`Experimental`**

#### `parseGetterSetter([prop])`

> Stability: 1 - Experimental

* `prop` {any}
* Returns: {void}

**`Experimental`**

#### `parseIdent([liberal])`

> Stability: 1 - Experimental

* `liberal` {boolean}
* Returns: {any}

**`Experimental`**

#### `parseImport([node])`

> Stability: 1 - Experimental

* `node` {any}
* Returns: {any}

**`Experimental`**

#### `parseImportAttribute()`

> Stability: 1 - Experimental

* Returns: {any}

**`Experimental`**

#### `parseImportDefaultSpecifier()`

> Stability: 1 - Experimental

* Returns: {any}

**`Experimental`**

#### `parseImportMeta([node])`

> Stability: 1 - Experimental

* `node` {any}
* Returns: {any}

**`Experimental`**

#### `parseImportNamespaceSpecifier()`

> Stability: 1 - Experimental

* Returns: {any}

**`Experimental`**

#### `parseImportSpecifier()`

> Stability: 1 - Experimental

* Returns: {any}

**`Experimental`**

#### `parseImportSpecifiers()`

> Stability: 1 - Experimental

* Returns: {any[]}

**`Experimental`**

#### `parseLabeledStatement([node][, maybeName][, expr][, context])`

> Stability: 1 - Experimental

* `node` {any}
* `maybeName` {any}
* `expr` {any}
* `context` {string}
* Returns: {any}

**`Experimental`**

#### `parseLiteral([value])`

> Stability: 1 - Experimental

* `value` {any}
* Returns: {any}

**`Experimental`**

#### `parseMaybeAssign([forInit][, refDestructuringErrors][, afterLeftParse])`

> Stability: 1 - Experimental

* `forInit` {string|boolean}
* `refDestructuringErrors` {any}
* `afterLeftParse` {any}
* Returns: {any}

**`Experimental`**

#### `parseMaybeConditional([forInit][, refDestructuringErrors])`

> Stability: 1 - Experimental

* `forInit` {string|boolean}
* `refDestructuringErrors` {any}
* Returns: {any}

**`Experimental`**

#### `parseMaybeDefault(startPos[, startLoc][, left])`

> Stability: 1 - Experimental

* `startPos` {number}
* `startLoc` {PositionLike}
* `left` {any}
* Returns: {any}

**`Experimental`**

#### `parseMaybeUnary([refDestructuringErrors][, sawUnary][, incDec][, forInit])`

> Stability: 1 - Experimental

* `refDestructuringErrors` {any}
* `sawUnary` {boolean}
* `incDec` {boolean}
* `forInit` {string|boolean}
* Returns: {any}

**`Experimental`**

#### `parseMethod([isGenerator][, isAsync][, allowDirectSuper])`

> Stability: 1 - Experimental

* `isGenerator` {boolean}
* `isAsync` {boolean}
* `allowDirectSuper` {boolean}
* Returns: {any}

**`Experimental`**

#### `parseModuleExportName()`

> Stability: 1 - Experimental

* Returns: {any}

**`Experimental`**

#### `parseNew()`

> Stability: 1 - Experimental

* Returns: {any}

**`Experimental`**

Read a `new` expression, whose callee takes subscripts but not a call -
the argument list belongs to the `new` itself.

#### `parseObj(isPattern[, refDestructuringErrors])`

> Stability: 1 - Experimental

* `isPattern` {boolean}
* `refDestructuringErrors` {any}
* Returns: {any}

**`Experimental`**

#### `parseParenAndDistinguishExpression(canBeArrow[, forInit])`

> Stability: 1 - Experimental

* `canBeArrow` {boolean}
* `forInit` {string|boolean}
* Returns: {any}

**`Experimental`**

Read a parenthesized expression, which is only known to be an arrow's
parameter list once the `=>` after the closing paren is seen.

#### `parseParenArrowList(startPos, startLoc, exprList[, forInit])`

> Stability: 1 - Experimental

* `startPos` {number}
* `startLoc` {PositionLike}
* `exprList` {any[]}
* `forInit` {string|boolean}
* Returns: {any}

**`Experimental`**

#### `parseParenExpression()`

> Stability: 1 - Experimental

* Returns: {any}

**`Experimental`**

#### `parseParenItem([item])`

> Stability: 1 - Experimental

* `item` {any}
* Returns: {any}

**`Experimental`**

#### `parsePrivateIdent()`

> Stability: 1 - Experimental

* Returns: {any}

**`Experimental`**

Reads the current token, a private name, as every caller checked.

#### `parseProperty(isPattern[, refDestructuringErrors])`

> Stability: 1 - Experimental

* `isPattern` {boolean}
* `refDestructuringErrors` {any}
* Returns: {any}

**`Experimental`**

#### `parsePropertyName([prop])`

> Stability: 1 - Experimental

* `prop` {any}
* Returns: {any}

**`Experimental`**

#### `parsePropertyValue(prop, isPattern, isGenerator, isAsync, startPos, startLoc, refDestructuringErrors, containsEsc)`

> Stability: 1 - Experimental

* `prop` {any}
* `isPattern` {boolean}
* `isGenerator` {boolean}
* `isAsync` {boolean}
* `startPos` {number}
* `startLoc` {PositionLike}
* `refDestructuringErrors` {any}
* `containsEsc` {boolean}
* Returns: {void}

**`Experimental`**

#### `parseRestBinding()`

> Stability: 1 - Experimental

* Returns: {any}

**`Experimental`**

#### `parseSpread([refDestructuringErrors])`

> Stability: 1 - Experimental

* `refDestructuringErrors` {any}
* Returns: {any}

**`Experimental`**

#### `parseStatement([context][, topLevel][, exports])`

> Stability: 1 - Experimental

* `context` {string}
* `topLevel` {boolean}
* `exports` {any}
* Returns: {any}

**`Experimental`**

Read one statement. A statement head that is only a keyword by position -
`let`, `async`, `using` - is settled by the probes above.

#### `parseSubscript(baseExpr, startPos, startLoc, noCalls, maybeAsyncArrow, optionalChained[, forInit])`

> Stability: 1 - Experimental

* `baseExpr` {any}
* `startPos` {number}
* `startLoc` {PositionLike}
* `noCalls` {boolean}
* `maybeAsyncArrow` {boolean}
* `optionalChained` {boolean}
* `forInit` {string|boolean}
* Returns: {any}

**`Experimental`**

#### `parseSubscriptAsyncArrow(startPos, startLoc, exprList[, forInit])`

> Stability: 1 - Experimental

* `startPos` {number}
* `startLoc` {PositionLike}
* `exprList` {any[]}
* `forInit` {string|boolean}
* Returns: {any}

**`Experimental`**

#### `parseSubscripts(baseExpr, startPos, startLoc, noCalls[, forInit])`

> Stability: 1 - Experimental

* `baseExpr` {any}
* `startPos` {number}
* `startLoc` {PositionLike}
* `noCalls` {boolean}
* `forInit` {string|boolean}
* Returns: {any}

**`Experimental`**

#### `parseTemplate([opts])`

> Stability: 1 - Experimental

* `opts` {object}
* Returns: {any}

**`Experimental`**

#### `parseTemplateElement(opts)`

> Stability: 1 - Experimental

* `opts` {object}
* Returns: {any}

**`Experimental`**

#### `parseTopLevel([node])`

> Stability: 1 - Experimental

* `node` {any}
* Returns: {any}

**`Experimental`**

Read statements until the end of input and wrap them in a `Program`.
acorn source: https://github.com/acornjs/acorn/blob/8.18.0/acorn/src/statement.js

#### `parseWithClause()`

> Stability: 1 - Experimental

* Returns: {any[]}

**`Experimental`**

#### `parseYield([forInit])`

> Stability: 1 - Experimental

* `forInit` {string|boolean}
* Returns: {any}

**`Experimental`**

#### `raise(pos, message)`

> Stability: 1 - Experimental

* `pos` {number}
* `message` {string}
* Returns: {never}

**`Experimental`**

Report a parse error, naming where in the source it was found.
acorn source: https://github.com/acornjs/acorn/blob/8.18.0/acorn/src/location.js

#### `raiseRecoverable(pos, message)`

> Stability: 1 - Experimental

* `pos` {number}
* `message` {string}
* Returns: {void}

**`Experimental`**

An error the parse can go on past: `parseProgram` reports it and goes on.

#### `readCodePoint()`

> Stability: 1 - Experimental

* Returns: {number}

**`Experimental`**

#### `readEscapedChar(inTemplate)`

> Stability: 1 - Experimental

* `inTemplate` {boolean}
* Returns: {string}

**`Experimental`**

#### `readHexChar(len)`

> Stability: 1 - Experimental

* `len` {number}
* Returns: {number}

**`Experimental`**

#### `readHtmlOpenAsOperators(pos)`

> Stability: 1 - Experimental

* `pos` {number}
* Returns: {void}

**`Experimental`**

A module reads `<!--` as `<`, `!` and `--`, where a script, as webpack
emits a module into, reads an HTML-style comment.

#### `readInt(radix[, len][, maybeLegacyOctalNumericLiteral])`

> Stability: 1 - Experimental

* `radix` {number}
* `len` {number}
* `maybeLegacyOctalNumericLiteral` {boolean}
* Returns: {number}

**`Experimental`**

Read digits in the given radix, or `null` where none were there or the
count did not match what an escape asked for.

#### `readInvalidTemplateToken()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

#### `readNumber(startsWithDot)`

> Stability: 1 - Experimental

* `startsWithDot` {boolean}
* Returns: {void}

**`Experimental`**

#### `readRadixNumber(radix)`

> Stability: 1 - Experimental

* `radix` {number}
* Returns: {void}

**`Experimental`**

#### `readRegexp()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

#### `readString(quote)`

> Stability: 1 - Experimental

* `quote` {number}
* Returns: {void}

**`Experimental`**

#### `readTmplToken()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

#### `readToken(code)`

> Stability: 1 - Experimental

* `code` {number}
* Returns: {void}

**`Experimental`**

#### `readTokenCaret()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

#### `readTokenDot()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

#### `readTokenEqExcl(code)`

> Stability: 1 - Experimental

* `code` {number}
* Returns: {void}

**`Experimental`**

#### `readTokenLtGt(code)`

> Stability: 1 - Experimental

* `code` {number}
* Returns: {void}

**`Experimental`**

#### `readTokenMultModuloExp(code)`

> Stability: 1 - Experimental

* `code` {number}
* Returns: {void}

**`Experimental`**

#### `readTokenNumberSign()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

#### `readTokenPipeAmp(code)`

> Stability: 1 - Experimental

* `code` {number}
* Returns: {void}

**`Experimental`**

#### `readTokenPlusMin(code)`

> Stability: 1 - Experimental

* `code` {number}
* Returns: {void}

**`Experimental`**

#### `readTokenQuestion()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

#### `readTokenSlash()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

#### `readWord()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

#### `readWord1()`

> Stability: 1 - Experimental

* Returns: {string}

**`Experimental`**

Read an identifier's text, recording in `containsEsc` whether any of it
was written as an escape - which stops it reading as a keyword.

#### `semicolon()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

#### `shouldParseArrow(exprList)`

> Stability: 1 - Experimental

* `exprList` {any[]}
* Returns: {boolean}

**`Experimental`**

#### `shouldParseAsyncArrow()`

> Stability: 1 - Experimental

* Returns: {boolean}

**`Experimental`**

#### `shouldParseExportStatement()`

> Stability: 1 - Experimental

* Returns: {boolean}

**`Experimental`**

#### `skipBlockComment()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

#### `skipLineComment(startSkip)`

> Stability: 1 - Experimental

* `startSkip` {number}
* Returns: {void}

**`Experimental`**

#### `skipSpace()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

#### `startNode()`

> Stability: 1 - Experimental

* Returns: {any}

**`Experimental`**

#### `startNodeAt(pos[, loc])`

> Stability: 1 - Experimental

* `pos` {number}
* `loc` {PositionLike}
* Returns: {any}

**`Experimental`**

#### `strictDirective(start)`

> Stability: 1 - Experimental

* `start` {number}
* Returns: {boolean}

**`Experimental`**

Whether a directive prologue starting at `start` opens with `"use strict"`.
acorn source: https://github.com/acornjs/acorn/blob/8.19.0/acorn/src/parseutil.js

#### `toAssignable([node][, isBinding][, refDestructuringErrors])`

> Stability: 1 - Experimental

* `node` {any}
* `isBinding` {boolean}
* `refDestructuringErrors` {any}
* Returns: {any}

**`Experimental`**

Rewrite an expression as the binding pattern it turns out to be, which is
only known once the `=` or `of` after it has been read.
acorn source: https://github.com/acornjs/acorn/blob/8.18.0/acorn/src/lval.js

#### `toAssignableList(exprList[, isBinding])`

> Stability: 1 - Experimental

* `exprList` {any[]}
* `isBinding` {boolean}
* Returns: {any[]}

**`Experimental`**

#### `treatFunctionsAsVarInScope(scope)`

> Stability: 1 - Experimental

* `scope` {object}
* Returns: {number|boolean}

**`Experimental`**

#### `tryReadTemplateToken()`

> Stability: 1 - Experimental

* Returns: {void}

**`Experimental`**

#### `unexpected([pos])`

> Stability: 1 - Experimental

* `pos` {number}
* Returns: {never}

**`Experimental`**

#### `updateContext(prevType)`

> Stability: 1 - Experimental

* `prevType` {TokenType}
* Returns: {void}

**`Experimental`**

#### `validateRegExpFlags(state)`

> Stability: 1 - Experimental

* `state` {RegExpValidationState}
* Returns: {void}

**`Experimental`**

Check a regexp literal's flags.
acorn source: https://github.com/acornjs/acorn/blob/8.18.0/acorn/src/regexp.js

#### `validateRegExpPattern(state)`

> Stability: 1 - Experimental

* `state` {RegExpValidationState}
* Returns: {void}

**`Experimental`**

Check a regexp literal's pattern, re-reading it once a group name shows
that the named-capture goal symbol was the right one.

#### Static method: `tokenizer(input[, options])`

> Stability: 1 - Experimental

* `input` {string}
* `options` {Partial}
* Returns: {JavascriptSyntaxParser}

**`Experimental`**

***

## `A`

> **A**: {JavascriptSyntaxPath}

**`Experimental`**

***

## `codePointToString`

> **codePointToString**: {object}

**`Experimental`**

* `code` {number}
* Returns: {string}

***

## `collectCjsRequireSpecifiers`

> **collectCjsRequireSpecifiers**: {object}

**`Experimental`**

* `source` {string}
* `options` {object}
* Returns: {Set}

***

## `collectEsmImportSpecifiers`

> **collectEsmImportSpecifiers**: {object}

**`Experimental`**

* `source` {string}
* `options` {object}
* Returns: {Map}

***

## `Field`

> **Field**: {Readonly}

**`Experimental`**

***

## `Flag`

> **Flag**: {Readonly}

**`Experimental`**

***

## `fromEstreeObject`

> **fromEstreeObject**: {object}

**`Experimental`**

* `program` {Program}
* `input` {string}
* Returns: {number}

***

## `getLineInfo`

> **getLineInfo**: {object}

**`Experimental`**

* `input` {string}
* `offset` {number}
* Returns: {Position}

***

## `getOptions`

> **getOptions**: {object}

**`Experimental`**

* `opts` {null|Partial}
* Returns: {ResolvedOptionsSyntaxParser}

***

## `grammar`

> **grammar**: {object}

**`Experimental`**

* `input` {string|KeptTree}
* `visitors` {CompiledVisitorBucket[]}
* `writer` {undefined|PrintContext}
* `options` {JavascriptProcessOptions}
* `path` {JavascriptSyntaxPath}
* Returns: {undefined|object}

***

## `hasOctalEscape`

> **hasOctalEscape**: {object}

**`Experimental`**

* `raw` {string}
* Returns: {boolean}

***

## `isIdentifierChar`

> **isIdentifierChar**: {object}

**`Experimental`**

* `code` {number}
* `astral` {boolean}
* Returns: {boolean}

***

## `isIdentifierStart`

> **isIdentifierStart**: {object}

**`Experimental`**

* `code` {number}
* `astral` {boolean}
* Returns: {boolean}

***

## `isNewLine`

> **isNewLine**: {object}

**`Experimental`**

* `code` {number}
* Returns: {boolean}

***

## `isWalkingSyntaxTree`

> **isWalkingSyntaxTree**: {object}

**`Experimental`**

* Returns: {boolean}

***

## `keywordTypes`

> **keywordTypes**: {Record}

**`Experimental`**

***

## `lazyObjectOfSource`

> **lazyObjectOfSource**: {object}

**`Experimental`**

* `source` {LazySource}
* `node` {number}
* Returns: {null|ImportDeclaration|ExportNamedDeclaration|ExportAllDeclaration|ImportExpressionImport|UnaryExpression|AssignmentProperty|Property|CatchClause|ClassDeclaration|ClassExpression|ClassBody|Identifier|SimpleLiteral|RegExpLiteral|BigIntLiteral|ArrayExpression|ArrowFunctionExpression|AssignmentExpression|AwaitExpression|BinaryExpression|SimpleCallExpression|NewExpression|ChainExpression|ConditionalExpression|FunctionExpression|LogicalExpression|MemberExpression|MetaProperty|ObjectExpression|SequenceExpression|TaggedTemplateExpression|TemplateLiteral|ThisExpression|UpdateExpression|YieldExpression|FunctionDeclaration|MethodDefinition|ExportDefaultDeclaration|ImportSpecifier|ImportDefaultSpecifier|ImportNamespaceSpecifier|ExportSpecifier|ObjectPattern|ArrayPattern|RestElement|AssignmentPattern|PrivateIdentifier|Program|PropertyDefinition|SpreadElement|ExpressionStatement|BlockStatement|StaticBlock|EmptyStatement|DebuggerStatement|WithStatement|ReturnStatement|LabeledStatement|BreakStatement|ContinueStatement|IfStatement|SwitchStatement|ThrowStatement|TryStatement|WhileStatement|DoWhileStatement|ForStatement|ForInStatement|ForOfStatement|VariableDeclaration|Super|SwitchCase|TemplateElement|VariableDeclarator}

***

## `LEGACY_ASSERT_ATTRIBUTES`

> `const` **LEGACY\_ASSERT\_ATTRIBUTES**: {symbol}

**`Experimental`**

***

## `lineBreak`

> **lineBreak**: {RegExp}

**`Experimental`**

***

## `nextLineBreak`

> **nextLineBreak**: {object}

**`Experimental`**

* `code` {string}
* `from` {number}
* `end` {number}
* Returns: {number}

***

## `NodeType`

> **NodeType**: {Readonly}

**`Experimental`**

***

## `nonASCIIwhitespace`

> **nonASCIIwhitespace**: {RegExp}

**`Experimental`**

***

## `parsedTree`

> **parsedTree**: {object}

**`Experimental`**

* Returns: {null|JavascriptSyntaxTree}

***

## `parseErrorCode`

> **parseErrorCode**: {object}

**`Experimental`**

* `message` {string}
* `input` {string}
* `pos` {number}
* `strict` {boolean}
* Returns: {string}

***

## `parseProgram`

> **parseProgram**: {_functionSyntaxParserFunction_1}

**`Experimental`**

***

## `Part`

> **Part**: {Readonly}

**`Experimental`**

***

## `printEarlyIn`

> **printEarlyIn**: {object}

**`Experimental`**

* `early` {Map}
* Returns: {void}

***

## `readParsedTree`

> **readParsedTree**: {object}

**`Experimental`**

* `tree` {JavascriptSyntaxTree}
* `input` {string}
* Returns: {void}

***

## `releaseParserCaches`

> **releaseParserCaches**: {object}

**`Experimental`**

* Returns: {void}

***

## `STATEMENT_TYPES_WITHOUT_BINDINGS`

> **STATEMENT\_TYPES\_WITHOUT\_BINDINGS**: {Set}

**`Experimental`**

***

## `syntaxTreeOfEstree`

> **syntaxTreeOfEstree**: {object}

**`Experimental`**

* `program` {NodeEstreeIndex}
* `input` {string}
* Returns: {object}

***

## `takeParsedTree`

> **takeParsedTree**: {object}

**`Experimental`**

* Returns: {null|JavascriptSyntaxTree}

***

## `toEstreeObject`

> **toEstreeObject**: {object}

**`Experimental`**

* `node` {number}
* `options` {EstreeObjectOptions}
* Returns: {null|ImportDeclaration|ExportNamedDeclaration|ExportAllDeclaration|ImportExpressionImport|UnaryExpression|AssignmentProperty|Property|CatchClause|ClassDeclaration|ClassExpression|ClassBody|Identifier|SimpleLiteral|RegExpLiteral|BigIntLiteral|ArrayExpression|ArrowFunctionExpression|AssignmentExpression|AwaitExpression|BinaryExpression|SimpleCallExpression|NewExpression|ChainExpression|ConditionalExpression|FunctionExpression|LogicalExpression|MemberExpression|MetaProperty|ObjectExpression|SequenceExpression|TaggedTemplateExpression|TemplateLiteral|ThisExpression|UpdateExpression|YieldExpression|FunctionDeclaration|MethodDefinition|ExportDefaultDeclaration|ImportSpecifier|ImportDefaultSpecifier|ImportNamespaceSpecifier|ExportSpecifier|ObjectPattern|ArrayPattern|RestElement|AssignmentPattern|PrivateIdentifier|Program|PropertyDefinition|SpreadElement|ExpressionStatement|BlockStatement|StaticBlock|EmptyStatement|DebuggerStatement|WithStatement|ReturnStatement|LabeledStatement|BreakStatement|ContinueStatement|IfStatement|SwitchStatement|ThrowStatement|TryStatement|WhileStatement|DoWhileStatement|ForStatement|ForInStatement|ForOfStatement|VariableDeclaration|Super|SwitchCase|TemplateElement|VariableDeclarator}

***

## `walkSyntaxTree`

> **walkSyntaxTree**: {object}

**`Experimental`**

* `tree` {JavascriptSyntaxTree}
* `program` {number}
* `input` {string}
* `visitors` {CompiledVisitorBucket[]}
* `writer` {PrintContext}
* `inlined` {Uint8Array}
* `path` {JavascriptSyntaxPath}
* Returns: {void}

***

## `wordsRegexp`

> **wordsRegexp**: {object}

**`Experimental`**

* `words` {string}
* Returns: {RegExp}

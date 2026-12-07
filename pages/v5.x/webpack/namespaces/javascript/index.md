# javascript

## Namespaces

- [ChunkHelpers](namespaces/ChunkHelpers.md)
- [jsMinify](namespaces/jsMinify.md)
- [syntax](namespaces/syntax/index.md)

## Class: `EnableChunkLoadingPlugin`

### Constructors

#### `new EnableChunkLoadingPlugin(type)`

* `type` {string}
* Returns: {EnableChunkLoadingPlugin}

Creates an instance of EnableChunkLoadingPlugin.

### Properties

* `type` {string}

### Methods

#### `apply(compiler)`

* `compiler` {Compiler}
* Returns: {void}

Applies the plugin by registering its hooks on the compiler.

#### Static method: `checkEnabled(compiler, type)`

* `compiler` {Compiler}
* `type` {string}
* Returns: {void}

Checks enabled.

#### Static method: `setEnabled(compiler, type)`

* `compiler` {Compiler}
* `type` {string}
* Returns: {void}

Updates enabled using the provided compiler.

***

## Class: `JavascriptParser`

### Extends

- {Parser}

### Constructors

#### `new JavascriptParser([sourceType][, options])`

* `sourceType` {"auto"|"script"|"module"}
* `options` {object}
* Returns: {JavascriptParser}

Creates an instance of JavascriptParser.

### Properties

* `comments` {CommentJavascriptParser[]}
* `currentTagData` {TagData}
* `destructuringAssignmentProperties` {WeakMap}
* `hooks` {Readonly}
* `magicCommentContext` {Context}
* `options` {object}
* `prevStatement` {ExpressionStatement|BlockStatement|StaticBlock|EmptyStatement|DebuggerStatement|WithStatement|ReturnStatement|LabeledStatement|BreakStatement|ContinueStatement|IfStatement|SwitchStatement|ThrowStatement|TryStatement|WhileStatement|DoWhileStatement|ForStatement|ForInStatement|ForOfStatement|FunctionDeclaration|MaybeNamedFunctionDeclaration|VariableDeclaration|ClassDeclaration|MaybeNamedClassDeclaration|ImportDeclaration|ExportNamedDeclaration|ExportDefaultDeclaration|ExportAllDeclaration|Identifier|SimpleLiteral|RegExpLiteral|BigIntLiteral|FunctionExpression|ArrowFunctionExpression|ClassExpression|MemberExpression|SimpleCallExpression|NewExpression|BinaryExpression|LogicalExpression|AssignmentExpression|AwaitExpression|YieldExpression|UnaryExpression|UpdateExpression|ArrayExpression|ObjectExpression|ThisExpression|ConditionalExpression|TemplateLiteral|TaggedTemplateExpression|SequenceExpression|ChainExpression|ImportExpression|MetaProperty} The statement walked last before the current one, as its object.
* `scope` {ScopeInfo}
* `semicolons` {Map}
* `sourceType` {"auto"|"script"|"module"}
* `state` {JavascriptParserState}
* `statementDepth` {number} How many statements the walk is in, as `statementPath.length` counts them
without making their objects: `1` at a top-level statement.
* `statementPath` {StatementPathItem[]} The statements the walk is in, innermost last, each as its object.
* `ALLOWED_MEMBER_TYPES_ALL` {number}
* `ALLOWED_MEMBER_TYPES_CALL_EXPRESSION` {number}
* `ALLOWED_MEMBER_TYPES_EXPRESSION` {number}
* `getImportAttributes` {object}
* `VariableInfo` {VariableInfo}
* `VariableInfoFlags` {Readonly}

### Methods

#### `blockPreWalkClassDeclaration(statement)`

* `statement` {ClassDeclaration|MaybeNamedClassDeclaration}
* Returns: {void}

Block pre walk class declaration.

#### `blockPreWalkExportDefaultDeclaration(statement)`

* `statement` {ExportDefaultDeclaration}
* Returns: {void}

Block pre walk export default declaration.

#### `blockPreWalkExportNamedDeclaration(statement)`

* `statement` {ExportNamedDeclaration}
* Returns: {void}

Block pre walk export named declaration.

#### `blockPreWalkExpressionStatement(statement)`

* `statement` {ExpressionStatement}
* Returns: {void}

Block pre walk expression statement.

#### `blockPreWalkFunctionDeclaration(statement)`

* `statement` {FunctionDeclaration|MaybeNamedFunctionDeclaration}
* Returns: {void}

Bind a function declaration in the block holding it, when it does not
hoist to the enclosing scope.

#### `blockPreWalkStatement(statement)`

* `statement` {ExpressionStatement|BlockStatement|StaticBlock|EmptyStatement|DebuggerStatement|WithStatement|ReturnStatement|LabeledStatement|BreakStatement|ContinueStatement|IfStatement|SwitchStatement|ThrowStatement|TryStatement|WhileStatement|DoWhileStatement|ForStatement|ForInStatement|ForOfStatement|FunctionDeclaration|MaybeNamedFunctionDeclaration|VariableDeclaration|ClassDeclaration|MaybeNamedClassDeclaration|ImportDeclaration|ExportNamedDeclaration|ExportDefaultDeclaration|ExportAllDeclaration}
* Returns: {void}

Block pre walk statement.

#### `blockPreWalkStatements(statements)`

> Stability: 0 - Deprecated: TODO in the next major release: remove, with the `blockPreStatement` hook

* `statements` {ExpressionStatement|BlockStatement|StaticBlock|EmptyStatement|DebuggerStatement|WithStatement|ReturnStatement|LabeledStatement|BreakStatement|ContinueStatement|IfStatement|SwitchStatement|ThrowStatement|TryStatement|WhileStatement|DoWhileStatement|ForStatement|ForInStatement|ForOfStatement|FunctionDeclaration|VariableDeclaration|ClassDeclaration|ImportDeclaration|ExportNamedDeclaration|ExportDefaultDeclaration|ExportAllDeclaration[]}
* Returns: {void}

Walk every statement of a list to declare what it binds. Only a tap on the
deprecated `blockPreStatement` hook asks for this.

#### `blockPreWalkVariableDeclaration(statement)`

* `statement` {VariableDeclaration}
* Returns: {void}

Block pre walk variable declaration.

#### `callHooksForExpression(hookMap, expr, args)`

###### T

`T`

###### R

`R`
* `hookMap` {HooksByName}
* `expr` {Identifier|SimpleLiteral|RegExpLiteral|BigIntLiteral|Super|FunctionExpression|ArrowFunctionExpression|ClassExpression|MemberExpression|SimpleCallExpression|NewExpression|BinaryExpression|LogicalExpression|AssignmentExpression|AwaitExpression|YieldExpression|UnaryExpression|UpdateExpression|ArrayExpression|ObjectExpression|ThisExpression|ConditionalExpression|TemplateLiteral|TaggedTemplateExpression|SequenceExpression|ChainExpression|ImportExpression|MetaProperty}
* `args` {AsArray}
* Returns: {R}

Call hooks for expression.

#### `callHooksForExpressionWithFallback(hookMap, expr, fallback, defined, args)`

###### T

`T`

###### R

`R`
* `hookMap` {HooksByName}
* `expr` {Identifier|SimpleLiteral|RegExpLiteral|BigIntLiteral|Super|FunctionExpression|ArrowFunctionExpression|ClassExpression|MemberExpression|SimpleCallExpression|NewExpression|BinaryExpression|LogicalExpression|AssignmentExpression|AwaitExpression|YieldExpression|UnaryExpression|UpdateExpression|ArrayExpression|ObjectExpression|ThisExpression|ConditionalExpression|TemplateLiteral|TaggedTemplateExpression|SequenceExpression|ChainExpression|ImportExpression|MetaProperty}
* `fallback` {object}
* `defined` {object}
* `args` {AsArray}
* Returns: {R}

Call hooks for expression with fallback.

#### `callHooksForInfo(hookMap, info, args)`

###### T

`T`

###### R

`R`
* `hookMap` {HooksByName}
* `info` {ExportedVariableInfo}
* `args` {AsArray}
* Returns: {R}

Call hooks for info.

#### `callHooksForInfoWithFallback(hookMap, info, fallback, defined, args)`

###### T

`T`

###### R

`R`
* `hookMap` {HooksByName}
* `info` {ExportedVariableInfo}
* `fallback` {object}
* `defined` {object}
* `args` {AsArray}
* Returns: {R}

Call hooks for info with fallback.

#### `callHooksForName(hookMap, name, args)`

###### T

`T`

###### R

`R`
* `hookMap` {HooksByName}
* `name` {string}
* `args` {AsArray}
* Returns: {R}

Call hooks for name.

#### `callHooksForNameWithFallback(hookMap, name, fallback, defined, args)`

###### T

`T`

###### R

`R`
* `hookMap` {HooksByName}
* `name` {string}
* `fallback` {object}
* `defined` {object}
* `args` {AsArray}
* Returns: {R}

Call hooks for name with fallback.

#### `defineVariable(name)`

* `name` {string}
* Returns: {void}

Processes the provided name.

#### `destructuringAssignmentPropertiesFor(node)`

* `node` {number|Identifier|SimpleLiteral|RegExpLiteral|BigIntLiteral|FunctionExpression|ArrowFunctionExpression|ClassExpression|MemberExpression|SimpleCallExpression|NewExpression|BinaryExpression|LogicalExpression|AssignmentExpression|AwaitExpression|YieldExpression|UnaryExpression|UpdateExpression|ArrayExpression|ObjectExpression|ThisExpression|ConditionalExpression|TemplateLiteral|TaggedTemplateExpression|SequenceExpression|ChainExpression|ImportExpression|MetaProperty}
* Returns: {Set}

Destructuring assignment properties for.

#### `detectMode(statements)`

* `statements` {ExpressionStatement|BlockStatement|StaticBlock|EmptyStatement|DebuggerStatement|WithStatement|ReturnStatement|LabeledStatement|BreakStatement|ContinueStatement|IfStatement|SwitchStatement|ThrowStatement|TryStatement|WhileStatement|DoWhileStatement|ForStatement|ForInStatement|ForOfStatement|FunctionDeclaration|VariableDeclaration|ClassDeclaration|ImportDeclaration|ExportNamedDeclaration|ExportDefaultDeclaration|ExportAllDeclaration|Directive[]}
* Returns: {void}

Processes the provided statement.

#### `enterArrayPattern(pattern, onIdent)`

* `pattern` {ArrayPattern}
* `onIdent` {object}
* Returns: {void}

Enter array pattern.

#### `enterAssignmentPattern(pattern, onIdent)`

* `pattern` {AssignmentPattern}
* `onIdent` {object}
* Returns: {void}

Enter assignment pattern.

#### `enterDeclaration(declaration, onIdent)`

* `declaration` {Declaration}
* `onIdent` {object}
* Returns: {void}

Processes the provided declaration.

#### `enterDestructuringAssignment(pattern, expression)`

* `pattern` {Pattern}
* `expression` {Expression}
* Returns: {Identifier|SimpleLiteral|RegExpLiteral|BigIntLiteral|FunctionExpression|ArrowFunctionExpression|ClassExpression|MemberExpression|SimpleCallExpression|NewExpression|BinaryExpression|LogicalExpression|AssignmentExpression|AwaitExpression|YieldExpression|UnaryExpression|UpdateExpression|ArrayExpression|ObjectExpression|ThisExpression|ConditionalExpression|TemplateLiteral|TaggedTemplateExpression|SequenceExpression|ChainExpression|ImportExpression|MetaProperty}

Enter destructuring assignment.

#### `enterIdentifier(pattern, onIdent)`

* `pattern` {Identifier}
* `onIdent` {object}
* Returns: {void}

Processes the provided pattern.

#### `enterObjectPattern(pattern, onIdent)`

* `pattern` {ObjectPattern}
* `onIdent` {object}
* Returns: {void}

Enter object pattern.

#### `enterPattern(pattern, onIdent)`

##### Call Signature

* `pattern` {number}
* `onIdent` {object}
* Returns: {void}

Processes the provided pattern, by id in the tree walk.

##### Call Signature

* `pattern` {Identifier|Property|MemberExpression|ObjectPattern|ArrayPattern|RestElement|AssignmentPattern}
* `onIdent` {object}
* Returns: {void}

Processes the provided pattern.

#### `enterPatterns(patterns, onIdent)`

* `patterns` {string|Identifier|Property|MemberExpression|ObjectPattern|ArrayPattern|RestElement|AssignmentPattern[]}
* `onIdent` {object}
* Returns: {void}

Processes the provided pattern.

#### `enterRestElement(pattern, onIdent)`

* `pattern` {RestElement}
* `onIdent` {object}
* Returns: {void}

Enter rest element.

#### `evaluate(source)`

* `source` {string}
* Returns: {BasicEvaluatedExpression}

Returns evaluation result.

#### `evaluatedVariable(tagInfo)`

* `tagInfo` {TagInfo}
* Returns: {VariableInfo}

Evaluated variable.

#### `evaluateExpression(expression)`

* `expression` {number|Identifier|PrivateIdentifier|SimpleLiteral|RegExpLiteral|BigIntLiteral|SpreadElement|Super|FunctionExpression|ArrowFunctionExpression|ClassExpression|MemberExpression|SimpleCallExpression|NewExpression|BinaryExpression|LogicalExpression|AssignmentExpression|AwaitExpression|YieldExpression|UnaryExpression|UpdateExpression|ArrayExpression|ObjectExpression|ThisExpression|ConditionalExpression|TemplateLiteral|TaggedTemplateExpression|SequenceExpression|ChainExpression|ImportExpression|MetaProperty}
* Returns: {BasicEvaluatedExpression}

Evaluate expression.

#### `extractMemberExpressionChain(expression)`

* `expression` {Identifier|SimpleLiteral|RegExpLiteral|BigIntLiteral|Super|FunctionExpression|ArrowFunctionExpression|ClassExpression|MemberExpression|SimpleCallExpression|NewExpression|BinaryExpression|LogicalExpression|AssignmentExpression|AwaitExpression|YieldExpression|UnaryExpression|UpdateExpression|ArrayExpression|ObjectExpression|ThisExpression|ConditionalExpression|TemplateLiteral|TaggedTemplateExpression|SequenceExpression|ChainExpression|ImportExpression|MetaProperty}
* Returns: {object}

Extract member expression chain.

#### `getAttachedCommentsStart(statement)`

* `statement` {number|ExpressionStatement|BlockStatement|StaticBlock|EmptyStatement|DebuggerStatement|WithStatement|ReturnStatement|LabeledStatement|BreakStatement|ContinueStatement|IfStatement|SwitchStatement|ThrowStatement|TryStatement|WhileStatement|DoWhileStatement|ForStatement|ForInStatement|ForOfStatement|FunctionDeclaration|MaybeNamedFunctionDeclaration|VariableDeclaration|ClassDeclaration|MaybeNamedClassDeclaration|ImportDeclaration|ExportNamedDeclaration|ExportDefaultDeclaration|ExportAllDeclaration|Identifier|SimpleLiteral|RegExpLiteral|BigIntLiteral|FunctionExpression|ArrowFunctionExpression|ClassExpression|MemberExpression|SimpleCallExpression|NewExpression|BinaryExpression|LogicalExpression|AssignmentExpression|AwaitExpression|YieldExpression|UnaryExpression|UpdateExpression|ArrayExpression|ObjectExpression|ThisExpression|ConditionalExpression|TemplateLiteral|TaggedTemplateExpression|SequenceExpression|ChainExpression|ImportExpression|MetaProperty}
* Returns: {number}

Where the comments written for `statement` begin: the run of comments
before it that whitespace alone separates from it and from each other.

#### `getComments(range)`

* `range` {number|number}
* Returns: {CommentJavascriptParser[]}

Returns comments in the range.

#### `getDirective(statement)`

* `statement` {ExpressionStatement|BlockStatement|StaticBlock|EmptyStatement|DebuggerStatement|WithStatement|ReturnStatement|LabeledStatement|BreakStatement|ContinueStatement|IfStatement|SwitchStatement|ThrowStatement|TryStatement|WhileStatement|DoWhileStatement|ForStatement|ForInStatement|ForOfStatement|FunctionDeclaration|VariableDeclaration|ClassDeclaration|ImportDeclaration|ExportNamedDeclaration|ExportDefaultDeclaration|ExportAllDeclaration|Directive}
* Returns: {string}

The directive a statement spells, or `undefined` when it is not one. An
AST webpack did not parse may leave the metadata off a directive, so the
spelling is recovered from the literal itself there.

#### `getFreeInfoFromVariable(varName)`

* `varName` {string}
* Returns: {object}

Gets free info from variable.

#### `getLocation(node)`

* `node` {number|object}
* Returns: {DependencyLocation}

Returns the location of a node or comment, computed from its offsets so
ASTs from parsers without location support work too. Falls back to the
node's own `loc` only when no source text is available (preparsed ASTs).
Offsets can only be mapped while parsing - callbacks deferred past the
`parse()` call must take the location upfront.

#### `getMemberExpressionInfo(expression, allowedTypes)`

* `expression` {Identifier|SimpleLiteral|RegExpLiteral|BigIntLiteral|Super|FunctionExpression|ArrowFunctionExpression|ClassExpression|MemberExpression|SimpleCallExpression|NewExpression|BinaryExpression|LogicalExpression|AssignmentExpression|AwaitExpression|YieldExpression|UnaryExpression|UpdateExpression|ArrayExpression|ObjectExpression|ThisExpression|ConditionalExpression|TemplateLiteral|TaggedTemplateExpression|SequenceExpression|ChainExpression|ImportExpression|MetaProperty}
* `allowedTypes` {number}
* Returns: {CallExpressionInfo|ExpressionExpressionInfo}

Gets member expression info.

#### `getMemberExpressionRoot(expression)`

* `expression` {Identifier|SimpleLiteral|RegExpLiteral|BigIntLiteral|Super|FunctionExpression|ArrowFunctionExpression|ClassExpression|MemberExpression|SimpleCallExpression|NewExpression|BinaryExpression|LogicalExpression|AssignmentExpression|AwaitExpression|YieldExpression|UnaryExpression|UpdateExpression|ArrayExpression|ObjectExpression|ThisExpression|ConditionalExpression|TemplateLiteral|TaggedTemplateExpression|SequenceExpression|ChainExpression|ImportExpression|MetaProperty}
* Returns: {Identifier|SimpleLiteral|RegExpLiteral|BigIntLiteral|Super|FunctionExpression|ArrowFunctionExpression|ClassExpression|MemberExpression|SimpleCallExpression|NewExpression|BinaryExpression|LogicalExpression|AssignmentExpression|AwaitExpression|YieldExpression|UnaryExpression|UpdateExpression|ArrayExpression|ObjectExpression|ThisExpression|ConditionalExpression|TemplateLiteral|TaggedTemplateExpression|SequenceExpression|ChainExpression|ImportExpression|MetaProperty}

Finds the root object of a member expression chain without allocating the
member arrays. The traversal/break logic must stay in sync with
`extractMemberExpressionChain`; it lets `getMemberExpressionInfo` reject
unrecognized roots (~77% of calls) before paying for the arrays.

#### `getNameForExpression(expression)`

* `expression` {Expression}
* Returns: {object}

Gets name for expression.

#### `getNameInfoFromVariable(varName)`

* `varName` {string}
* Returns: {object}

Gets name info from variable.

#### `getRenameIdentifier(expr)`

* `expr` {Identifier|SimpleLiteral|RegExpLiteral|BigIntLiteral|SpreadElement|FunctionExpression|ArrowFunctionExpression|ClassExpression|MemberExpression|SimpleCallExpression|NewExpression|BinaryExpression|LogicalExpression|AssignmentExpression|AwaitExpression|YieldExpression|UnaryExpression|UpdateExpression|ArrayExpression|ObjectExpression|ThisExpression|ConditionalExpression|TemplateLiteral|TaggedTemplateExpression|SequenceExpression|ChainExpression|ImportExpression|MetaProperty}
* Returns: {string|VariableInfo}

Gets rename identifier.

#### `getTagData(name, tag)`

###### T

`T` *extends* {TagData} = {TagData}
* `name` {string}
* `tag` {symbol|Tag}
* Returns: {T}

Returns tag data, typed by the tag it was stored under.

#### `getVariableInfo(name)`

* `name` {string}
* Returns: {ExportedVariableInfo}

Gets variable info.

#### `inBlockScope(fn[, inExecutedPath])`

* `fn` {object}
* `inExecutedPath` {boolean}
* Returns: {void}

Processes the provided fn.

#### `inClassScope(hasThis, params, fn)`

* `hasThis` {boolean}
* `params` {Identifier[]}
* `fn` {object}
* Returns: {void}

Processes the provided has thi.

#### `inFunctionScope(hasThis, params, fn)`

* `hasThis` {boolean}
* `params` {string|Identifier|MemberExpression|ObjectPattern|ArrayPattern|RestElement|AssignmentPattern[]}
* `fn` {object}
* Returns: {void}

Processes the provided has thi.

#### `inScope(params, fn)`

> Stability: 0 - Deprecated

* `params` {string|Identifier|Property|MemberExpression|ObjectPattern|ArrayPattern|RestElement|AssignmentPattern[]}
* `fn` {object}
* Returns: {void}

Processes the provided param.

#### `isAsiPosition(pos)`

* `pos` {number}
* Returns: {boolean}

Checks whether this javascript parser is asi position.

#### `isFollowedByContinuableToken(pos)`

* `pos` {number}
* Returns: {boolean}

Whether the token after an expression ending at `pos` both starts a
statement and could continue other code put in its place: a bare `yield`
or a block-bodied arrow function ends a statement before `(`, `[` or `/`.

#### `isPure(expr, commentsStartPos)`

* `expr` {number|FunctionDeclaration|MaybeNamedFunctionDeclaration|VariableDeclaration|ClassDeclaration|MaybeNamedClassDeclaration|Identifier|PrivateIdentifier|SimpleLiteral|RegExpLiteral|BigIntLiteral|FunctionExpression|ArrowFunctionExpression|ClassExpression|MemberExpression|SimpleCallExpression|NewExpression|BinaryExpression|LogicalExpression|AssignmentExpression|AwaitExpression|YieldExpression|UnaryExpression|UpdateExpression|ArrayExpression|ObjectExpression|ThisExpression|ConditionalExpression|TemplateLiteral|TaggedTemplateExpression|SequenceExpression|ChainExpression|ImportExpression|MetaProperty}
* `commentsStartPos` {number}
* Returns: {boolean}

Checks whether this javascript parser is pure.

#### `isStatementLevelExpression(expr)`

* `expr` {number|Identifier|SimpleLiteral|RegExpLiteral|BigIntLiteral|FunctionExpression|ArrowFunctionExpression|ClassExpression|MemberExpression|SimpleCallExpression|NewExpression|BinaryExpression|LogicalExpression|AssignmentExpression|AwaitExpression|YieldExpression|UnaryExpression|UpdateExpression|ArrayExpression|ObjectExpression|ThisExpression|ConditionalExpression|TemplateLiteral|TaggedTemplateExpression|SequenceExpression|ChainExpression|ImportExpression|MetaProperty}
* Returns: {boolean}

Checks whether this javascript parser is statement level expression.

#### `isVariableDefined(name)`

* `name` {string}
* Returns: {boolean}

Checks whether this javascript parser is variable defined.

#### `modulePreWalkExportAllDeclaration(statement)`

* `statement` {ExportAllDeclaration}
* Returns: {void}

Module pre walk export all declaration.

#### `modulePreWalkExportNamedDeclaration(statement)`

* `statement` {ExportNamedDeclaration}
* Returns: {void}

Module pre walk export named declaration.

#### `modulePreWalkImportDeclaration(statement)`

* `statement` {ImportDeclaration}
* Returns: {void}

Module pre walk import declaration.

#### `modulePreWalkStatements(statements)`

> Stability: 0 - Deprecated: TODO in the next major release: remove

* `statements` {ExpressionStatement|BlockStatement|StaticBlock|EmptyStatement|DebuggerStatement|WithStatement|ReturnStatement|LabeledStatement|BreakStatement|ContinueStatement|IfStatement|SwitchStatement|ThrowStatement|TryStatement|WhileStatement|DoWhileStatement|ForStatement|ForInStatement|ForOfStatement|FunctionDeclaration|VariableDeclaration|ClassDeclaration|ImportDeclaration|ExportNamedDeclaration|ExportDefaultDeclaration|ExportAllDeclaration[]}
* Returns: {void}

Scan every top-level statement for the program's module declarations.
The parser records them now, so nothing inside webpack scans for them.

#### `nodeOfPath(path, node)`

> Stability: 1 - Experimental

###### T

`T` *extends* {NodeEstreeIndex} = {Expression}
* `path` {JavascriptNodeReader}
* `node` {number}
* Returns: {T}

**`Experimental`**

The node an id a `{ path: true }` tap got stands for, as the parser's
methods take it: every parse walks a tree, so it is the id itself.
 the `{ path: true }` tap option; unstable API

#### `parse(source, state)`

* `source` {string|Buffer|object|JsonObjectFs|JsonValueFs[]}
* `state` {ParserState}
* Returns: {ParserState}

Parses the provided source and updates the parser state.

#### `parseCalculatedString(expression)`

* `expression` {Expression}
* Returns: {CalculatedStringResult}

Parses calculated string.

#### `parseCommentOptions(range)`

* `range` {number|number}
* Returns: {object}

Parses comment options.

#### `parseString(expression)`

* `expression` {Expression}
* Returns: {string}

Returns parsed string.

#### `preWalkAssignmentExpression(expression)`

* `expression` {AssignmentExpression}
* Returns: {void}

Pre walk assignment expression.

#### `preWalkBlockStatement(statement)`

> Stability: 0 - Deprecated: TODO in the next major release: remove, with the `preStatement` hook

* `statement` {BlockStatement}
* Returns: {void}

Pre walk block statement.

#### `preWalkCatchClause(catchClause)`

> Stability: 0 - Deprecated: TODO in the next major release: remove, with the `preStatement` hook

* `catchClause` {CatchClause}
* Returns: {void}

Pre walk catch clause.

#### `preWalkDoWhileStatement(statement)`

> Stability: 0 - Deprecated: TODO in the next major release: remove, with the `preStatement` hook

* `statement` {DoWhileStatement}
* Returns: {void}

Pre walk do while statement.

#### `preWalkForInStatement(statement)`

> Stability: 0 - Deprecated: TODO in the next major release: remove, with the `preStatement` hook

* `statement` {ForInStatement}
* Returns: {void}

Pre walk for in statement.

#### `preWalkForOfStatement(statement)`

> Stability: 0 - Deprecated: TODO in the next major release: remove, with the `preStatement` hook

* `statement` {ForOfStatement}
* Returns: {void}

Pre walk for of statement. `for await` is reported by the walk, not here.

#### `preWalkForStatement(statement)`

> Stability: 0 - Deprecated: TODO in the next major release: remove, with the `preStatement` hook

* `statement` {ForStatement}
* Returns: {void}

Pre walk for statement.

#### `preWalkFunctionDeclaration(statement)`

* `statement` {FunctionDeclaration|MaybeNamedFunctionDeclaration}
* Returns: {void}

Pre walk function declaration.

#### `preWalkIfStatement(statement)`

> Stability: 0 - Deprecated: TODO in the next major release: remove, with the `preStatement` hook

* `statement` {IfStatement}
* Returns: {void}

Pre walk if statement.

#### `preWalkLabeledStatement(statement)`

> Stability: 0 - Deprecated: TODO in the next major release: remove, with the `preStatement` hook

* `statement` {LabeledStatement}
* Returns: {void}

Pre walk labeled statement.

#### `preWalkStatement(statement)`

* `statement` {ExpressionStatement|BlockStatement|StaticBlock|EmptyStatement|DebuggerStatement|WithStatement|ReturnStatement|LabeledStatement|BreakStatement|ContinueStatement|IfStatement|SwitchStatement|ThrowStatement|TryStatement|WhileStatement|DoWhileStatement|ForStatement|ForInStatement|ForOfStatement|FunctionDeclaration|MaybeNamedFunctionDeclaration|VariableDeclaration|ClassDeclaration|MaybeNamedClassDeclaration|ImportDeclaration|ExportNamedDeclaration|ExportDefaultDeclaration|ExportAllDeclaration}
* Returns: {void}

Walking iterates the statements and expressions and processes them

#### `preWalkStatements(statements)`

> Stability: 0 - Deprecated: TODO in the next major release: remove, with the `preStatement` hook

* `statements` {ExpressionStatement|BlockStatement|StaticBlock|EmptyStatement|DebuggerStatement|WithStatement|ReturnStatement|LabeledStatement|BreakStatement|ContinueStatement|IfStatement|SwitchStatement|ThrowStatement|TryStatement|WhileStatement|DoWhileStatement|ForStatement|ForInStatement|ForOfStatement|FunctionDeclaration|VariableDeclaration|ClassDeclaration|ImportDeclaration|ExportNamedDeclaration|ExportDefaultDeclaration|ExportAllDeclaration[]}
* Returns: {void}

Walk every statement of a scope to declare what hoists to it. Only a tap
on the deprecated `preStatement` hook asks for this.

#### `preWalkSwitchCases(switchCases)`

> Stability: 0 - Deprecated: TODO in the next major release: remove, with the `preStatement` hook

* `switchCases` {SwitchCase[]}
* Returns: {void}

Pre walk switch cases.

#### `preWalkSwitchStatement(statement)`

> Stability: 0 - Deprecated: TODO in the next major release: remove, with the `preStatement` hook

* `statement` {SwitchStatement}
* Returns: {void}

Pre walk switch statement.

#### `preWalkTryStatement(statement)`

> Stability: 0 - Deprecated: TODO in the next major release: remove, with the `preStatement` hook

* `statement` {TryStatement}
* Returns: {void}

Pre walk try statement.

#### `preWalkVariableDeclaration(statement)`

* `statement` {VariableDeclaration}
* Returns: {void}

Pre walk variable declaration.

#### `preWalkVariableDeclarator(declarator)`

* `declarator` {VariableDeclarator}
* Returns: {void}

Pre walk variable declarator.

#### `preWalkWhileStatement(statement)`

> Stability: 0 - Deprecated: TODO in the next major release: remove, with the `preStatement` hook

* `statement` {WhileStatement}
* Returns: {void}

Pre walk while statement.

#### `preWalkWithStatement(statement)`

> Stability: 0 - Deprecated: TODO in the next major release: remove, with the `preStatement` hook

* `statement` {WithStatement}
* Returns: {void}

Pre walk with statement.

#### `readsText()`

* Returns: {boolean}

Whether this parser reads its source as text, so a source fetched with a declared
charset (as a `data:` URI's) is decoded to UTF-8 for it rather than kept as bytes.

#### `setAsiPosition(pos)`

* `pos` {number}
* Returns: {void}

Updates asi position using the provided po.

#### `setVariable(name, variableInfo)`

* `name` {string}
* `variableInfo` {ExportedVariableInfo}
* Returns: {void}

Updates variable using the provided name.

#### `sourceMayContainIdentifier(range, identifier)`

* `range` {number|number}
* `identifier` {string}
* Returns: {boolean}

Reports whether `identifier` may occur as a word in the source text of
`range`. A conservative pre-filter for expensive AST scans: `false` means
it certainly does not occur, while a match inside a comment or a string
yields `true`. Also `true` when no source text is available (preparsed
AST), so callers must stay correct without the filter.

#### `tagVariable(name, tag[, data][, flags])`

###### T

`T` *extends* {TagData} = {TagData}
* `name` {string}
* `tag` {symbol|Tag}
* `data` {T}
* `flags` {0|1|2|4}
* Returns: {void}

Processes the provided name.

#### `undefineVariable(name)`

* `name` {string}
* Returns: {void}

Processes the provided name.

#### `unsetAsiPosition(pos)`

* `pos` {number}
* Returns: {void}

Unset asi position.

#### `walkArrayExpression(expression)`

* `expression` {ArrayExpression}
* Returns: {void}

Walk array expression.

#### `walkArrayPattern(pattern)`

* `pattern` {ArrayPattern}
* Returns: {void}

Walk array pattern.

#### `walkArrowFunctionExpression(expression)`

* `expression` {ArrowFunctionExpression}
* Returns: {void}

Walk arrow function expression.

#### `walkAssignmentExpression(expression)`

* `expression` {AssignmentExpression}
* Returns: {void}

Walk assignment expression.

#### `walkAssignmentPattern(pattern)`

* `pattern` {AssignmentPattern}
* Returns: {void}

Walk assignment pattern.

#### `walkAwaitExpression(expression)`

* `expression` {AwaitExpression}
* Returns: {void}

Walk await expression.

#### `walkBinaryExpression(expression)`

* `expression` {BinaryExpression}
* Returns: {void}

Walk binary expression.

#### `walkBlockStatement(statement)`

* `statement` {BlockStatement|StaticBlock}
* Returns: {void}

Walk block statement.

#### `walkCallExpression(expression)`

* `expression` {CallExpression}
* Returns: {void}

Walk call expression.

#### `walkCatchClause(catchClause)`

* `catchClause` {CatchClause}
* Returns: {void}

Processes the provided catch clause.

#### `walkChainExpression(expression)`

* `expression` {ChainExpression}
* Returns: {void}

Walk chain expression.

#### `walkClass(classy)`

* `classy` {ClassDeclaration|MaybeNamedClassDeclaration|ClassExpression}
* Returns: {void}

Processes the provided classy.

#### `walkClassDeclaration(statement)`

* `statement` {ClassDeclaration|MaybeNamedClassDeclaration}
* Returns: {void}

Walk class declaration.

#### `walkClassExpression(expression)`

* `expression` {ClassExpression}
* Returns: {void}

Walk class expression.

#### `walkConditionalExpression(expression)`

* `expression` {ConditionalExpression}
* Returns: {void}

Walk conditional expression.

#### `walkDoWhileStatement(statement)`

* `statement` {DoWhileStatement}
* Returns: {void}

Walk do while statement.

#### `walkExportDefaultDeclaration(statement)`

* `statement` {ExportDefaultDeclaration}
* Returns: {void}

Walk export default declaration.

#### `walkExportNamedDeclaration(statement)`

* `statement` {ExportNamedDeclaration}
* Returns: {void}

Walk export named declaration.

#### `walkExpression(expression)`

* `expression` {number|Identifier|PrivateIdentifier|SimpleLiteral|RegExpLiteral|BigIntLiteral|SpreadElement|Super|FunctionExpression|ArrowFunctionExpression|ClassExpression|MemberExpression|SimpleCallExpression|NewExpression|BinaryExpression|LogicalExpression|AssignmentExpression|AwaitExpression|YieldExpression|UnaryExpression|UpdateExpression|ArrayExpression|ObjectExpression|ThisExpression|ConditionalExpression|TemplateLiteral|TaggedTemplateExpression|SequenceExpression|ChainExpression|ImportExpression|MetaProperty}
* Returns: {void}

Processes the provided expression.

#### `walkExpressions(expressions)`

* `expressions` {Identifier|SimpleLiteral|RegExpLiteral|BigIntLiteral|SpreadElement|FunctionExpression|ArrowFunctionExpression|ClassExpression|MemberExpression|SimpleCallExpression|NewExpression|BinaryExpression|LogicalExpression|AssignmentExpression|AwaitExpression|YieldExpression|UnaryExpression|UpdateExpression|ArrayExpression|ObjectExpression|ThisExpression|ConditionalExpression|TemplateLiteral|TaggedTemplateExpression|SequenceExpression|ChainExpression|ImportExpression|MetaProperty[]}
* Returns: {void}

Processes the provided expression.

#### `walkExpressionStatement(statement)`

* `statement` {ExpressionStatement}
* Returns: {void}

Walk expression statement.

#### `walkForInStatement(statement)`

* `statement` {ForInStatement}
* Returns: {void}

Walk for in statement.

#### `walkForOfStatement(statement)`

* `statement` {ForOfStatement}
* Returns: {void}

Walk for of statement.

#### `walkForStatement(statement)`

* `statement` {ForStatement}
* Returns: {void}

Walk for statement.

#### `walkFunctionDeclaration(statement)`

* `statement` {FunctionDeclaration|MaybeNamedFunctionDeclaration}
* Returns: {void}

Walk function declaration.

#### `walkFunctionExpression(expression)`

* `expression` {FunctionExpression}
* Returns: {void}

Walk function expression.

#### `walkGuardedBranch(frame, walk)`

* `frame` {GuardFrame}
* `walk` {object}
* Returns: {void}

Walks a conditional branch with its guard frame (if any) pushed onto the
parser-state guard stack for the duration of the branch body.

#### `walkIdentifier(expression)`

* `expression` {Identifier}
* Returns: {void}

Processes the provided expression.

#### `walkIfStatement(statement)`

* `statement` {IfStatement}
* Returns: {void}

Processes the provided statement.

#### `walkImportExpression(expression)`

* `expression` {ImportExpressionJavascriptParser}
* Returns: {void}

Walk import expression.

#### `walkLabeledStatement(statement)`

* `statement` {LabeledStatement}
* Returns: {void}

Walk labeled statement.

#### `walkLeftRightExpression(expression)`

* `expression` {BinaryExpression|LogicalExpression}
* Returns: {void}

Walk left right expression.

#### `walkLogicalExpression(expression)`

* `expression` {LogicalExpression}
* Returns: {void}

Walk logical expression.

#### `walkMemberExpression(expression)`

* `expression` {MemberExpression}
* Returns: {void}

Walk member expression.

#### `walkMemberExpressionWithExpressionName(expression, name, rootInfo, members, onUnhandled)`

###### R

`R`
* `expression` {MemberExpression}
* `name` {string}
* `rootInfo` {string|VariableInfo}
* `members` {string[]}
* `onUnhandled` {object}
* Returns: {void}

Walk member expression with expression name.

#### `walkMetaProperty(metaProperty)`

* `metaProperty` {MetaProperty}
* Returns: {void}

Walk meta property.

#### `walkNestedStatement(statement)`

* `statement` {Statement}
* Returns: {void}

Walks a statements that is nested within a parent statement
and can potentially be a non-block statement.
This enforces the nested statement to never be in ASI position.

#### `walkNewExpression(expression)`

* `expression` {NewExpression}
* Returns: {void}

Walk new expression.

#### `walkObjectExpression(expression)`

* `expression` {ObjectExpression}
* Returns: {void}

Walk object expression.

#### `walkObjectPattern(pattern)`

* `pattern` {ObjectPattern}
* Returns: {void}

Walk object pattern.

#### `walkPattern(pattern)`

* `pattern` {Pattern}
* Returns: {void}

Processes the provided pattern.

#### `walkProperty(prop)`

* `prop` {Property|SpreadElement}
* Returns: {void}

Processes the provided prop.

#### `walkRestElement(pattern)`

* `pattern` {RestElement}
* Returns: {void}

Processes the provided pattern.

#### `walkReturnStatement(statement)`

* `statement` {ReturnStatement}
* Returns: {void}

Walk return statement.

#### `walkSequenceExpression(expression)`

* `expression` {SequenceExpression}
* Returns: {void}

Walk sequence expression.

#### `walkSpreadElement(expression)`

* `expression` {SpreadElement}
* Returns: {void}

Walk spread element.

#### `walkStatement(statement)`

* `statement` {ExpressionStatement|BlockStatement|StaticBlock|EmptyStatement|DebuggerStatement|WithStatement|ReturnStatement|LabeledStatement|BreakStatement|ContinueStatement|IfStatement|SwitchStatement|ThrowStatement|TryStatement|WhileStatement|DoWhileStatement|ForStatement|ForInStatement|ForOfStatement|FunctionDeclaration|MaybeNamedFunctionDeclaration|VariableDeclaration|ClassDeclaration|MaybeNamedClassDeclaration|ImportDeclaration|ExportNamedDeclaration|ExportDefaultDeclaration|ExportAllDeclaration}
* Returns: {void}

Processes the provided statement.

#### `walkStatements(statements)`

* `statements` {ExpressionStatement|BlockStatement|StaticBlock|EmptyStatement|DebuggerStatement|WithStatement|ReturnStatement|LabeledStatement|BreakStatement|ContinueStatement|IfStatement|SwitchStatement|ThrowStatement|TryStatement|WhileStatement|DoWhileStatement|ForStatement|ForInStatement|ForOfStatement|FunctionDeclaration|VariableDeclaration|ClassDeclaration|ImportDeclaration|ExportNamedDeclaration|ExportDefaultDeclaration|ExportAllDeclaration[]}
* Returns: {void}

Walking iterates the statements and expressions and processes them

#### `walkSwitchCases(switchCases)`

* `switchCases` {SwitchCase[]}
* Returns: {void}

Processes the provided switch case.

#### `walkSwitchStatement(statement)`

* `statement` {SwitchStatement}
* Returns: {void}

Walk switch statement.

#### `walkTaggedTemplateExpression(expression)`

* `expression` {TaggedTemplateExpression}
* Returns: {void}

Walk tagged template expression.

#### `walkTemplateLiteral(expression)`

* `expression` {TemplateLiteral}
* Returns: {void}

Walk template literal.

#### `walkTerminatingStatement(statement)`

* `statement` {ReturnStatement|ThrowStatement}
* Returns: {void}

Walk terminating statement.

#### `walkThisExpression(expression)`

* `expression` {ThisExpression}
* Returns: {void}

Walk this expression.

#### `walkThrowStatement(statement)`

* `statement` {ThrowStatement}
* Returns: {void}

Walk throw statement.

#### `walkTryStatement(statement)`

* `statement` {TryStatement}
* Returns: {void}

Walk try statement.

#### `walkUnaryExpression(expression)`

* `expression` {UnaryExpression}
* Returns: {void}

Walk unary expression.

#### `walkUpdateExpression(expression)`

* `expression` {UpdateExpression}
* Returns: {void}

Walk update expression.

#### `walkVariableDeclaration(statement)`

* `statement` {VariableDeclaration}
* Returns: {void}

Walk variable declaration.

#### `walkWhileStatement(statement)`

* `statement` {WhileStatement}
* Returns: {void}

Walk while statement.

#### `walkWithStatement(statement)`

* `statement` {WithStatement}
* Returns: {void}

Walk with statement.

#### `walkYieldExpression(expression)`

* `expression` {YieldExpression}
* Returns: {void}

Walk yield expression.

#### Static method: `isVariableInfo([value])`

* `value` {string|VariableInfo|ScopeInfo}
* Returns: {boolean}

Whether a definition is a variable rather than a free name or a scope.

#### Static method: `parseScopesBatch(items)`

* `items` {string|ScopeParseOptions[]}
* Returns: {ScopeLogData[]}

Runs [JavascriptParser.parseScopesForThread](#parsescopesforthread) over a batch, in one
thread job: one job per module would cost more than the parse it saves.

#### Static method: `parseScopesForThread(code, options)`

* `code` {string}
* `options` {ScopeParseOptions}
* Returns: {ScopeLogData}

Parses a concatenated module's generated code for its scopes on a thread,
and returns the scope log the parse wrote: plain arrays, which the main
thread turns into the scope tree without parsing again.

***

## `jsMinify(input[, sourceMap][, minimizerOptions][, extractComments])`

* `input` {object}
* `sourceMap` {Partial}
* `minimizerOptions` {MinifyOptions|object}
* `extractComments` {string|boolean|RegExp|object|object}
* Returns: {Promise}

***

## `JavascriptModulesPlugin`

Re-exports [JavascriptModulesPlugin](../../../globals.md#javascriptmodulesplugin)

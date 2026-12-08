# parser

**`Experimental`**

exposed as `webpack.html.syntax.parser`; unstable API

## Namespaces

- [Field](namespaces/Field.md)
- [Flag](namespaces/Flag.md)
- [Namespace](namespaces/Namespace.md)
- [NodeType](namespaces/NodeType.md)
- [Part](namespaces/Part.md)
- [Quote](namespaces/Quote.md)

## Class: `Parser`

**`Experimental`**

The state of the parse, walk and print reading one HTML document: the
tokenizer and tree builder, the per-run options and cursors; the columns are
its `SyntaxTree`. A run a visitor starts parks it in a spare (see `swapTrees`).
 exposed as `webpack.html.syntax.parser.Parser`; unstable API

### Extends

- {HtmlTokenizer}

### Constructors

#### `new Parser()`

> Stability: 1 - Experimental

* Returns: {HtmlSyntaxParser}

**`Experimental`**

### Properties

* `eofInTag` {boolean} 
* `fosterParenting` {boolean} 
* `framesetOk` {boolean} 
* `head` {number} 
* `inputHasCr` {boolean} 
* `inputHasNul` {boolean} 
* `mode` {number} the insertion mode, a `MODE_*`
* `nextAmpersand` {number} 
* `pendAttrDropped` {boolean} 
* `pendAttrStart` {number} 
* `selfClosingAcknowledged` {boolean} 
* `skipText` {boolean} 
* `swallowNextNewline` {boolean} 
* `tokenEnd` {number} 

### Methods

#### `isForeign()`

> Stability: 1 - Experimental

* Returns: {boolean}

**`Experimental`**

Whether the adjusted current node is in a foreign (SVG/MathML) namespace,
where a `<![CDATA[` opens a CDATA section.

#### `onAttribute(input, nameStart, nameEnd, valueStart, valueEnd, quoteType, next)`

> Stability: 1 - Experimental

* `input` {string}
* `nameStart` {number}
* `nameEnd` {number}
* `valueStart` {number}
* `valueEnd` {number}
* `quoteType` {number}
* `next` {number}
* Returns: {number}

**`Experimental`**

Handles an attribute of the tag being read. Returns where to tokenize on
from, `next` (past the value's closing quote, if any) when it reads on.

#### `onCloseTag(input, start, end, nameStart, nameEnd)`

> Stability: 1 - Experimental

* `input` {string}
* `start` {number}
* `end` {number}
* `nameStart` {number}
* `nameEnd` {number}
* Returns: {number}

**`Experimental`**

Handles an end tag token. Returns where to tokenize on from.

#### `onComment(input, start, end, dataStart, dataEnd)`

> Stability: 1 - Experimental

* `input` {string}
* `start` {number}
* `end` {number}
* `dataStart` {number}
* `dataEnd` {number}
* Returns: {number}

**`Experimental`**

Handles a comment token, which a CDATA section and a bogus comment also are.

#### `onDoctype(input, start, end, nameStart, nameEnd, publicStart, publicEnd, systemStart, systemEnd, forceQuirks)`

> Stability: 1 - Experimental

* `input` {string}
* `start` {number}
* `end` {number}
* `nameStart` {number}
* `nameEnd` {number}
* `publicStart` {number}
* `publicEnd` {number}
* `systemStart` {number}
* `systemEnd` {number}
* `forceQuirks` {boolean}
* Returns: {number}

**`Experimental`**

Handles a DOCTYPE token. Returns where to tokenize on from.

#### `onOpenTag(input, start, end, nameStart, nameEnd, selfClosing)`

> Stability: 1 - Experimental

* `input` {string}
* `start` {number}
* `end` {number}
* `nameStart` {number}
* `nameEnd` {number}
* `selfClosing` {boolean}
* Returns: {number}

**`Experimental`**

Handles a start tag token. Returns where to tokenize on from.

#### `onParseError(input, code, start, end, severity)`

> Stability: 1 - Experimental

* `input` {string}
* `code` {string}
* `start` {number}
* `end` {number}
* `severity` {ParseErrorSeverity}
* Returns: {void}

**`Experimental`**

Handles a parse error the tokenizer found.

#### `onText(input, start, end)`

> Stability: 1 - Experimental

* `input` {string}
* `start` {number}
* `end` {number}
* Returns: {void}

**`Experimental`**

Handles a run of character tokens.

#### `onXmlAttribute(input, nameStart, nameEnd, valueStart, valueEnd, quoteType)`

> Stability: 1 - Experimental

* `input` {string}
* `nameStart` {number}
* `nameEnd` {number}
* `valueStart` {number}
* `valueEnd` {number}
* `quoteType` {number}
* Returns: {void}

**`Experimental`**

Handles an attribute of the XML start tag being read.

#### `onXmlCloseTag(input, start, end, nameStart, nameEnd)`

> Stability: 1 - Experimental

* `input` {string}
* `start` {number}
* `end` {number}
* `nameStart` {number}
* `nameEnd` {number}
* Returns: {void}

**`Experimental`**

Handles an XML end tag.

#### `onXmlComment(input, start, end, dataStart, dataEnd)`

> Stability: 1 - Experimental

* `input` {string}
* `start` {number}
* `end` {number}
* `dataStart` {number}
* `dataEnd` {number}
* Returns: {void}

**`Experimental`**

Handles an XML comment, CDATA section or processing instruction.

#### `onXmlDoctype(input, start, end, nameStart, nameEnd, publicStart, publicEnd, systemStart, systemEnd, forceQuirks, subsetStart, subsetEnd)`

> Stability: 1 - Experimental

* `input` {string}
* `start` {number}
* `end` {number}
* `nameStart` {number}
* `nameEnd` {number}
* `publicStart` {number}
* `publicEnd` {number}
* `systemStart` {number}
* `systemEnd` {number}
* `forceQuirks` {boolean}
* `subsetStart` {number}
* `subsetEnd` {number}
* Returns: {void}

**`Experimental`**

Handles an XML document type declaration.

#### `onXmlOpenTag(input, start, end, nameStart, nameEnd, selfClosing)`

> Stability: 1 - Experimental

* `input` {string}
* `start` {number}
* `end` {number}
* `nameStart` {number}
* `nameEnd` {number}
* `selfClosing` {boolean}
* Returns: {void}

**`Experimental`**

Handles an XML start tag, after its attributes.

#### `onXmlText(input, start, end)`

> Stability: 1 - Experimental

* `input` {string}
* `start` {number}
* `end` {number}
* Returns: {void}

**`Experimental`**

Handles a run of XML character data.

#### `tokenize(input, pos[, fragmentContext])`

> Stability: 1 - Experimental

* `input` {string}
* `pos` {number}
* `fragmentContext` {string}
* Returns: {number}

**`Experimental`**

Tokenize `input` from `pos`, calling this tokenizer's handlers. The input is
released afterwards, also when a handler throws.

#### `tokenizeXml(input, pos)`

> Stability: 1 - Experimental

* `input` {string}
* `pos` {number}
* Returns: {number}

**`Experimental`**

Tokenize XML 1.0 markup (§2.4-§4.1) into its `onXml*` handlers, so one
tree builder serves both. Never throws: a document that is not well-formed
reads on the way a lenient processor would, reporting nothing.

#### `vetoesContentMode(name)`

> Stability: 1 - Experimental

* `name` {string}
* Returns: {boolean}

**`Experimental`**

Whether the tree builder will not switch the content mode for this start
tag, so the tokenizer stays in the data state.

***

## `A`

> **A**: {HtmlSyntaxPath}

**`Experimental`**

***

## `asciiLowercase`

> **asciiLowercase**: {object}

**`Experimental`**

* `value` {string}
* Returns: {string}

***

## `baseTag`

> **baseTag**: {object}

**`Experimental`**

* `base` {string|object}
* Returns: {string}

***

## `buildHeadTags`

> **buildHeadTags**: {object}

**`Experimental`**

* `opts` {OutputHtmlOptions}
* Returns: {string}

***

## `collapseWhitespaceRuns`

> **collapseWhitespaceRuns**: {object}

**`Experimental`**

* `s` {string}
* Returns: {string}

***

## `declaredCharset`

> **declaredCharset**: {object}

**`Experimental`**

* `input` {string}
* Returns: {undefined|string}

***

## `declaredEncoding`

> **declaredEncoding**: {object}

**`Experimental`**

* `input` {string}
* Returns: {undefined|"utf8"|"other"}

***

## `declaresUtf8`

> **declaresUtf8**: {object}

**`Experimental`**

* `input` {string}
* Returns: {boolean}

***

## `decodeEntities`

> **decodeEntities**: {_functionSyntaxParserFunction_2}

**`Experimental`**

***

## `decodeXmlAttribute`

> **decodeXmlAttribute**: {object}

**`Experimental`**

* `value` {string}
* Returns: {string}

***

## `decodeXmlEntities`

> **decodeXmlEntities**: {object}

**`Experimental`**

* `value` {string}
* Returns: {string}

***

## `EMBEDDED_STYLESHEET`

> **EMBEDDED\_STYLESHEET**: {"embedded-stylesheet"}

**`Experimental`**

***

## `escapeAttribute`

> **escapeAttribute**: {object}

**`Experimental`**

* `s` {string}
* `delimiter` {number}
* `minimal` {boolean}
* Returns: {string}

***

## `escapeText`

> **escapeText**: {object}

**`Experimental`**

* `s` {string}
* Returns: {string}

***

## `escapeXmlAttribute`

> **escapeXmlAttribute**: {object}

**`Experimental`**

* `value` {string}
* `quote` {string}
* Returns: {string}

***

## `escapeXmlText`

> **escapeXmlText**: {object}

**`Experimental`**

* `data` {string}
* Returns: {string}

***

## `FLAG_FOSTER_REGION`

> **FLAG\_FOSTER\_REGION**: {128}

**`Experimental`**

***

## `FOREIGN_ELEMENT`

> **FOREIGN\_ELEMENT**: {"foreign-element"}

**`Experimental`**

***

## `grammar`

> **grammar**: {object}

**`Experimental`**

* `input` {string|KeptTree}
* `visitors` {CompiledVisitorBucket[]}
* `writer` {undefined|PrintContext}
* `options` {HtmlProcessOptions}
* `path` {HtmlSyntaxPath}
* Returns: {undefined|HtmlSyntaxTree}

***

## `isAllAsciiWhitespace`

> **isAllAsciiWhitespace**: {object}

**`Experimental`**

* `s` {string}
* Returns: {boolean}

***

## `isAsciiAlphanumeric`

> **isAsciiAlphanumeric**: {object}

**`Experimental`**

* `cc` {number}
* Returns: {boolean}

***

## `isAsciiWhitespace`

> **isAsciiWhitespace**: {object}

**`Experimental`**

* `cc` {number}
* Returns: {boolean}

***

## `isXmlWellFormedText`

> **isXmlWellFormedText**: {object}

**`Experimental`**

* `raw` {string}
* Returns: {boolean}

***

## `keepTemplateOpenersEscaped`

> **keepTemplateOpenersEscaped**: {object}

**`Experimental`**

* `text` {string}
* `source` {string}
* `isAttribute` {boolean}
* `dropsText` {boolean}
* Returns: {string}

***

## `metaTag`

> **metaTag**: {object}

**`Experimental`**

* `name` {string}
* `content` {string}
* Returns: {string}

***

## `parseCssUrls`

> **parseCssUrls**: {object}

**`Experimental`**

* `input` {string}
* Returns: {string|number|number[]}

***

## `parseHtml`

> **parseHtml**: {object}

**`Experimental`**

* `input` {string}
* `pos` {number}
* `options` {HtmlParseOptions}
* Returns: {number}

***

## `parseMsapplicationTask`

> **parseMsapplicationTask**: {object}

**`Experimental`**

* `input` {string}
* Returns: {string|number|number[]}

***

## `parseSrc`

> **parseSrc**: {object}

**`Experimental`**

* `input` {string}
* Returns: {string|number|number[]}

***

## `parseSrcset`

> **parseSrcset**: {object}

**`Experimental`**

* `input` {string}
* Returns: {string|number|number[]}

***

## `pickTransforms`

> **pickTransforms**: {object}

**`Experimental`**

* `options` {HtmlTransformOptions}
* Returns: {undefined|HtmlTransformOptions}

***

## `readParsedTree`

> **readParsedTree**: {object}

**`Experimental`**

* `tree` {HtmlSyntaxTree}
* Returns: {void}

***

## `startsWithAsciiWhitespace`

> **startsWithAsciiWhitespace**: {object}

**`Experimental`**

* `s` {string}
* Returns: {boolean}

***

## `stripAsciiWhitespace`

> **stripAsciiWhitespace**: {object}

**`Experimental`**

* `value` {string}
* Returns: {string}

***

## `takeParsedTree`

> **takeParsedTree**: {object}

**`Experimental`**

* Returns: {null|HtmlSyntaxTree}

***

## `tokenize`

> **tokenize**: {object}

**`Experimental`**

* `input` {string}
* `pos` {number}
* `callbacks` {HtmlTokenCallbacks}
* Returns: {number}

***

## `tokenizeXml`

> **tokenizeXml**: {object}

**`Experimental`**

* `input` {string}
* `pos` {number}
* `callbacks` {HtmlTokenCallbacks}
* Returns: {number}

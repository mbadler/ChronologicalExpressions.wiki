# Chronological Expressions Developmental Road-map

ChronEx is both a specification and a reference implementation

The actual specification is currently a work in progress and is [on the repo readme](https://github.com/mbadler/ChronologicalExpressions)

## Reference Implementation

The reference implementation will be written in .net core c#


***


## Releases

### 0.1 The Foundation (Completed)

This is a the basic foundational work to get the concept up and running.

**Features**

This release will support reading a IEnumerable of Events and will support specific named selectors and wildcard selectors. IsMatch and MatchCount methods are provided

_Implementation Notes_

This release is very raw and has a very primitive parser , the parser just splits by line breaks and looks at the text to create the element type. There is a very primitive AST that will serve as the basis for future releases

***

### 0.2 Regex (Completed)

Will add a selector that is defined as a regex to match event names. Also added the capability to single quote a selector 

**Features**

The Main change in this release will be to allow the addition of an element that is a regex expression to match event names

_Implementation Notes_

The AST and Runner will not change much however this release will require the creation of the Lexer and Tokenizer to allow the parsing of the regex 

***

_Note: Change in development plan = groups are pushed out for now_

### 0.3 Groups (Completed)

Adding Negations

**Features**

This feature will add the ability to specify that a selector is a negating selector by prepending a ! to the selector

_Implementation Notes_

The AST will become a real tree as the negated token will contain children. Additionally the Tokenizer and Parser are going to upgraded to deal with nested groupings.  The runner will change slightly to be able to deal with nested groups   

***

### 0.4 Quantifiers (In Progress)

Will add regex style quantifiers to selectors, additionally wadding automatic capturing of events that match using the Matches function

**Features**

Selectors will be able to specify quantities of event instances that need to match them 

_Implementation Notes_

Nothing yet 



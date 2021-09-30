GramScript is the extension language of Semagrams, and takes care of the details of rendering, editing, and layouting a Semagram.

There is a pure core of GramScript that is shared across these three tasks, that handles logic and math.

Then there are specialized constructs in GramScript for rendering, editing, and layouting.

Rendering has a JSX-like syntax for constructing SVGs that are automatically reactive.

Editing has side-effects encapsulated in a do-notation syntax.

Layouting has a query syntax for expressing queries to an acset.

ACSet schemas themselves also must be defined in GramScript, along with morphisms between them. In theory, this may allow us to type-check acset mutation code, though this is not a requirement.

GramScript is going to look roughly like julia, with infix operators, function calls with parentheses, and language constructs deliminated by `<construct>...end` blocks. Also like julia, the syntax will map transparently into a lisp.
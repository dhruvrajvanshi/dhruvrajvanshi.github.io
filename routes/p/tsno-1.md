# ts-no: Beating Go with optimized typescript

> A little bit of this also has to do to stick it to all those Luddites on the internet who post "that's impossible" or "you're doing it wrong" ... or other dumb stuff like that.

> I am completely uninterested in your opinions of what is or is not possible. This is computer science. There aren't restrictions. I can do anything I want. It's just bits. You don't own me.
> - cnlohr

[Words to live by](https://github.com/cnlohr/rawdrawandroid#why)

This article is a draft that i'm still working on

The Typescript team managed to port tsc to go and got a 10x faster compiler. 2x was from just general single core speedup and the rest from parallelism. Now, impressive as that is, I found it a bit underwhelming. If you've stared at enough JIT output, you know that modern JS engines have state of the art optimizing compilers within them. They are comparable to LLVM and GCC. So, I find no reason why they can't be made to emit faster code.

*But what about parallelism?* You say. *Isn't Javascript single threaded?*
No. No it's not and I'm tired of pretending it is. In nodejs, we have [node:worker_threads](https://nodejs.org/api/worker_threads.html) API. They can share data using [SharedArrayBuffer](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/SharedArrayBuffer) objects. In any case, the most interesting speedups for me came from data structures, not parallelism.

So, how does it work? Without getting too deep into how compilers work, the central data structure in typescript compiler is the AST. It's a tree representation of a source file. A SourceFile object holds an array of Node objects. An IfStatement object holds a condition expression, a trueBranch Statement object and an optional falseBranch StatementObject
```js
interface SourceFile {
  statements: Node[]
}

// discriminated union of all specific interfaces that extend nodes
interface Node {
  kind: SyntaxKind;
}
interface IfStatement extends Node {
  kind: SyntaxKind.IfStatement
  condition: Node
  trueBranch: Node
  falseBranch?: Node
}

enum SyntaxKind {
  IfStatement,
  Block,
  // and so on
}
```
Now, when we have a source file in memory, typescript compiler keeps track of a lot of these Node objects all with different shapes depending on what their kind is.
A simplified view of the type checker is a switch statement over the node kind and traversing over all these objects and running checking on them

```js
function checkSourceFile(sourceFile: SourceFile) {
  for (const stmt of sourceFile.statements)
    checkStatement(stmt)
}

function checkStatement(stmt: Node) {
  switch (stmt.kind) {
    case SyntaxKind.IfStatement: {
      const conditionType = checkExpression(stmt.condition)
      if (!isBooleanLikeType(conditionType)) {
        reportError("If condition must be a boolean like type")
      }

    }
    // and so on for other types
  }
}
```
This is fine from a logical perspective, but when the JS runtime has to execute `checkStatement`, it doesn't really know about what stmt is and what stmt.kind is. so the actual code it generates would be something like this

```js
function checkStatement(stmt) {
  if (!stmt) throw new Error('TypeError: stmt has no property named kind')

  const kind = __runtimeGetProperty(stmt, 'kind')
  if (!kind) throw new Error('TypeError: stmt has no property named kind')

  switch (kind) {
    case __runtimeGetProperty(SyntaxKind, "IfStatement"):
      const conditionType = checkExpression(__runtimeGetProperty(stmt, "condition"))
      // omitting the rest. but there's a lot of hash map lookups for seemingly simple code
  }
}


function __runtimeGetProperty(obj, key) {
  // obj[key] is looking up key in the object's hash map
  // we go up the prototype chain till we find an object which actually has key
  // an actual engine also will have to deal with calling `getter` properties and other
  // error checking
  while (obj && !__runtimeHashMapLookup(obj, key)) {
    obj = Object.getPrototypeOf(obj)
  }
  return __runtimeHashMapLookup(obj, key)
}
```
object.property access is JS is not a simple operation. It's checking for the runtime type of the value, doing hash map lookups by string, potentially walking up the prototype chain and all sorts of other things that JS langauge semantics forces the runtime to do. On top of that, each object is something that the garbage collector has to keep track of.
Now JS engines are amazing at converting all of this into something that runs fast enough. But they aren't magic. If you give them objects, they'll deal with object semantics, prototypes, GC and all of that complicated stuff. However, if you give them numbers, especially small ones, they'll do the same `add`/ `sub`/`mul` instructions that a C or Go compiler emits.

## Enter the arena
The core idea of ts-no is this. Instead of writing `node.kind`, let's write `kindOf(node)`. Instead of writing `stmt.condition`, let's write `conditionOf(stmt)`

Our checker looks pretty much the same except for the superficial differences
```js
function checkStatement(stmt) {
  switch (kindOf(stmt)) {
    case SyntaxKind.IfStatement: {
      const conditionType = checkExpression(conditionOf(stmt))
      if (!isBooleanLikeType(conditionType)) {
        reportError("If condition must be a boolean like type")
      }

    }
    // and so on for other types
  }
}

```

How does this help? Well it doesn't if you still use an object for storing ast nodes.
`nodeKind(node)` will still do `node.kind` inside. But, we don't really have to store nodes
as objects at all.

```js
// a node id is a number that indexes into these arrays.
// we pass around node ids instead of node objects. we store each node's data in these
// arrays
type NodeId = number

const enum SyntaxKind {
  IfStmt = 1,
  Block = 2,
  // and so on
}

// all these arrays are pushed to at the same time.
// their lengths are always the same. You can look up for child1 of
// NodeId=n by doing `child1[n]`
// the meaning of child1/child2/child3 depends on the SyntaxKind of that node
const kinds: SyntaxKind[] = []
const child1: NodeId[] = []
const child2: NodeId[] = []
const child3: NodeId[] = []

function createIfStatement(condition, condition, trueBranch, falseBranch) {
  const id = kinds.length;
  kinds.push(SyntaxKind.IfStmt)
  child1.push(condition)
  child2.push(trueBranch)
  child3.push(falseBranch)
}

function conditionOf(node) {
  return child1[node]
}
```

Think about the number of JS objects we're dealing with now. Previously, a large file would allocate
hudreds of thousands of objects per file. Now, we have just 4.

Going even further, we don't really need to store these in JS arrays at all. JS arrays can store any
object within them, so the garbage collector still has to trace through the whole array.

Instead, we can use a `UInt32Array`. From the JS engine's POV, a `UInt32Array` is just an opaque
slab of memory which doesn't contain any JS objects.

```js
const kinds = new UInt32Array()
const child1 = new UInt32Array()
const child2 = new UInt32Array()
const child3 = new UInt32Array()
```

ts-no's whole schtick is just this. It keeps as much data as possible in flat and dense "columns".
The upshot of this is that it also uses much less memory. JS engines have to put an object header
on all JS objects, have a hash map for their properties, etc. You don't have that if you don't
allocate any objects.

If you parse and bind vscode's source code with ts6, it will use about 6.1GB of memory (it's a huge
project). For comparison, ts-no uses 1.6GB in single core mode and about 1.7GB in multicore mode.

A lot of the speedups can be explained by this. If you process fewer gigabytes, you finish work faster.


## Aren't you just writing C at this point
Kind of, but also kind of not. The data structures side of our code doesn't look like Javascript at all.
No one writes code like this. However, if you look at our parser, checker and binder. It looks...pretty
normal. It doesn't take a huge mental leap to mentally substitute `node.kind` with `kindOf(node)`.

One cool think about typescript is that we can use type level trickery to create distinct typescript
types for each type of index that we store.

The actual ast code in tsno looks more like this

```js
// sharedUint16Column helpers are just thin type wrappers over
// new Uint16Array(new SharedArrayBuffer(MAX_NODES))
const kind = sharedUint16Column<Node, SyntaxKind>('kind', MAX_NODES)
const flags = sharedUint32Column<Node, NodeFlags>('flags', MAX_NODES)
const pos = sharedUint32Column<Node, number>('pos', MAX_NODES)
const end = sharedUint32Column<Node, number>('end', MAX_NODES)
const parent = sharedUint32Column<Node, Node>('parent', MAX_NODES)
const a = sharedUint32Column<Node, number>('a', MAX_NODES)
const b = sharedUint32Column<Node, number>('b', MAX_NODES)
const c = sharedUint32Column<Node, number>('c', MAX_NODES)

type Node<Marker = unknown> = Branded<number, 'Node'> & Marker
const NO_NODE: 0 = 0
type OptionalNode<Marker = unknown> = Node<Marker> | typeof NO_NODE
type NodeList<Item = unknown> = Branded<number, 'NodeList'> & {
  readonly '~item'?: Item
}
const EMPTY_LIST = 1 as NodeList<never>
```

Most of the compiler just deals with getters and setters, which are typed correctly, even if the
actual columns store numbers. The type checker code will look very familiar to someone who's worked
on the typescript compiler. It's almost a line by line port.

## No, really. what's the point of writing this over C?
I'd be lying if I said anything other than, "Because it amuses me".
However, throughout this project, I did see a few benefits of writing this low level JS code
vs writing C.

For one, it's just super nice to not have to deal with the compilation loop. The JIT is compiling
it to highly optimized C like code, but after I've started the program. I can make small edits
and the JIT just deals with it.

Another one which I already mentioned is the stricter branded typing of typescript. Overall, ts-no
has fewer casts in the core logic than ts-6 even. You'd have thought that with everything represented
as numbers, there would have been casts everywhere but no. Most of the casting is in the ast module
and the rest of the compiler deals with strong types.

For example, here's the actual `getIfStmtCondition` from ts-no

```js
export function getIfStmtCondition(n: Node<IfStmt>): Node {
  return a[n] as Node
}
```
`Node<IfStmt>` is really a `number`. But since we're using this "Phantom" generic parameter,
there's no way to pass a `Node<CallExpr>` to it. Both are numbers. Both index into the same
array. However, the meaning of the `a` column is different for both, so it's important that
we don't mix these up.
This is correctness is enforced within the ast module.


## This is object oriented programming
One thing that I find fascinating is to distill the essence of various programming styles and separate
them from superficial syntatic nonsense.

When we went from `node.kind` to `kindOf(node)`. You might not see that as the epitome of OOP.
However, one of the key principles of OOP is to abstract away storage from access.
You see, when you're acessing a node's kind through this "getter", you free the insides of the
node storage from being tied to the object representation. If I wanted to, I can change the
storage layer back to using objects and the calling side doesn't have to care.

It's just that applying OOP at too fine grained level is a mistake. So, the way I see it, instead
of the each node kind being its own "Object", we have one big and deep AST object. You can call its
methods to ask questions about its individual parts but the whole AST has abstracted away that complexity
from you.

This style of programming is actually known as "Data oriented programming" where you design your
data structures based on the access patterns instead of based on domain. However, fundamentally,
I don't see this as something that's at odds with OOP. It's just applied at a different level.


# ts-no: Beating Go with optimized typescript
The Typescript team managed to port tsc to go and got a 10x faster compiler. 2x was from just general single core speedup and the rest from parallelism. Now, impressive as that is, I found it a bit underwhelming. If you've stared at enough JIT output, you know that modern JS engines have state of the art optimizing compilers within them. They are comparable to LLVM and GCC. So, I find no reason why they can't be made to emit faster code.

*But what about parallelism?* You say. *Isn't Javascript single threaded?*
No. No it's not and I'm tired of pretending it is. In nodejs, we have [node:worker_threads](https://nodejs.org/api/worker_threads.html) API. They can share data using [SharedArrayBuffer](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/SharedArrayBuffer) objects. In any case, the most interesting speedups for me came from data structures, not parallelism.

So, how does it work? Without getting too deep into how compilers work, the central data structure in typescript compiler is the AST. It's a tree representation of a source file. A SourceFile object holds an array of Statement objects. An IfStatement object holds a condition expression, a trueBranch Statement object and an optional falseBranch StatementObject
```ts
interface SourceFile {
  statements: Statement[]
}

// discriminated union of all specific statement types
interface Statement {
  kind: SyntaxKind;
}
interface IfStatement extends Statement {
  kind: SyntaxKind.IfStatement
  condition: Expression
  trueBranch: Statement
  falseBranch?: Statement
}

interface Expression {
  kind: SyntaxKind
}

enum SyntaxKind {
  IfStatement,
  Block,
  // and so on
}
```

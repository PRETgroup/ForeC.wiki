# Front-end
1. Lexical analysis and tokenisation using `Flex`
2. Construction of abstract syntax tree (AST) of ForeC source program and header file using `Bison`
3. Semantic analysis: mostly recursive depth-first search (DFS) of AST
   1. Symbol table of variables, inputs, outputs, shared, typedefs, enums, labels, functions, threads
   2. Computation of each thread's variable accesses (read/write). At each `par` statement, 
      merge the variable access information of its threads together. Propagate access information up 
      thread hierarchy until the `main` thread is reached. If a variable is associated with
      multiple threads, then it is a shared variable.
   3. Computation of a finer-grained notion of shared accesses to determine necessity of combine functions.
      A variable does not need a combine function if it never has multiple parallel writers
      (sequential writers are inherently mutually exclusive).
   4. Check that all defined threads have a core allocation, and that all allocated threads have been defined.
   5. Check for instantaneous loops. Conservatively evaluate the reaching of `pause` statements in 
      `if-else`, `switch`, and `abort` statements, or that loops have a defined upper-bound.
4. Construct abstract control-flow graph from the AST showing the forking-joining of threads, conditionals, 
   pauses, and abort scopes. Threads and functions are linked to their "call sites".

# Middle-end
1. Check that threads do not recursive fork each other. DFS of CFG and identifying revisited threads.
2. Derive a CFG for each core, based on their allocated threads. Create stubs for parent threads. 
   Helps in defining the master and slave cores of each `par` statement and the inter-core communication
   required to synchronise the forking and joining of threads.
3. Create static thread schedule for each `par` statement.

# Back-end
1. 
## Roadmap

This is a list of features or work items for the Reko decompiler. The tasks are divided into categories
* **Short term** work items: these are being worked on right now.
* **Medium term** work items: items that developers can start working on
* **Long term** work items: items that are not high priority right now, but may be later.

***

### Short term work items
* User interface for editing procedure properties (specifically, their signatures) [@uxmal]
* Repair metadata loading mechanism [@uxmal]
* AmigaOS platform designer user interface [@nemerle]

### Medium term work items
* Fix the `TypedExpressionRewriter` to handle arrays of segmented pointers.
* Use SSA to discover the ''MODIFIES'' set of trashed registers for each procedure.
* Finish the implementation of heuristic scanning.
* Make the Scanner smarter about propagating values when it is discovering code. In particular, if constants are propagated into a procedure parameter whose signature is `(ptr code)` or `(ptr (function ...))`, it should realize the constant is a pointer to executable code, and add that pointer to its scanning queue.
* Finish the MIPS and the Sparc rewriters. These are complicated by the presence of [delay slots](https://en.wikipedia.org/wiki/Delay_slot) in the respective processor architectures.

### Long term work items
* Moar processors architectures, moar platforms!

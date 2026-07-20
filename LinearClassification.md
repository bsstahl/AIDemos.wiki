## Linear Classification — 20 Questions Demo

[This C# console demo](https://github.com/bsstahl/AIDemos/tree/master/LinearClassification) plays a "20 Questions"-style guessing game to demonstrate **linear classification** via a **binary decision tree**.

The program traverses a tree of yes/no questions to classify the object the user is thinking of. Each internal node asks a single binary question — a linear split on one feature — and each leaf holds a guess. Because every decision boundary is a single axis-aligned split, the tree produces a piecewise-linear decision boundary, the defining property of this family of classifiers.

When the program guesses wrong it learns: it asks the user for a distinguishing question, then replaces the incorrect leaf with a new question node, attaching the old guess and the new object as its two children. The updated tree is saved to `knowledge.json` and reloaded on the next run, so the model improves permanently with each mistake.

Key files to review:

- **[Node.cs](https://github.com/bsstahl/AIDemos/blob/master/LinearClassification/Node.cs)** — the dual-purpose binary tree node that represents both question nodes and leaf (guess) nodes.
- **[GameEngine.cs](https://github.com/bsstahl/AIDemos/blob/master/LinearClassification/GameEngine.cs)** — tree traversal (inference) and the online learning algorithm that grows the tree on failure.
- **[TreeRepository.cs](https://github.com/bsstahl/AIDemos/blob/master/LinearClassification/TreeRepository.cs)** — JSON serialization of the trained model and the seed tree that initializes first-run state.

Run the demo from the AIDemos repository root:

```powershell
dotnet run --project .\LinearClassification\LinearClassification.csproj
```

To reset the classifier to its initial state, delete `knowledge.json` from the working directory.

Project file: [LinearClassification.csproj](https://github.com/bsstahl/AIDemos/blob/master/LinearClassification/LinearClassification.csproj)

## Axiom Clustering Demo

[This .NET 10 console demo](https://github.com/bsstahl/AIDemos/tree/master/Clustering) demonstrates **k-Means clustering** on axioms represented as 768-dimensional embedding vectors.

It groups semantically similar axioms and reports three cluster-quality metrics so you can compare results across different values of `k`:

* **Silhouette Score** (higher is better)
* **Davies-Bouldin Index** (lower is better)
* **Calinski-Harabasz Score** (higher is better)

Run the demo from the AIDemos repository root:

```powershell
dotnet run --project .\Clustering\src\AxiomClusteringDemo -- <k>
```

If `<k>` is omitted, the demo uses a default of `4`. You can also pass a second argument to override the data file path.

Code and docs:

* [Clustering README](https://github.com/bsstahl/AIDemos/blob/master/Clustering/README.md)
* [Program.cs](https://github.com/bsstahl/AIDemos/blob/master/Clustering/src/AxiomClusteringDemo/Program.cs)

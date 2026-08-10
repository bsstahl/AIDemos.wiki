## Semantic Similarity Demo

[This C# console demo](https://github.com/bsstahl/AIDemos/blob/master/Chunking/SimilarityScorer/Program.cs) compares sentence-level similarity so you can infer which sentences likely belong in the same chunk and where chunk boundaries should be.

The demo sends 5 hardcoded sentences to a local LM Studio server at `http://localhost:1234/v1/` using the OpenAI-compatible embeddings endpoint with model `text-embedding-nomic-embed-text-v2`.

**Note:** Unlike the [[Embeddings|Embeddings]] test suite, this demo does not use cached embeddings and is not wired to Azure OpenAI. It requires LM Studio running locally with the embedding model available.

After requesting embeddings for each sentence, it computes pairwise cosine similarity and cosine distance for every sentence pair, writes `embeddings.json` and `similarity-matrix.json`, prints a cosine similarity grid to the console, and uses dynamic programming to choose the best contiguous sentence chunks.

Project file: [SimilarityScorer.csproj](https://github.com/bsstahl/AIDemos/blob/master/Chunking/SimilarityScorer/SimilarityScorer.csproj)

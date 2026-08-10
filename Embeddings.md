## Embeddings Demos

This code demonstrates a variety of ways that embeddings can be used to represent and reason about textual data. It also exposes just a few of the many biases inherent in the model and demonstrates a few methods of using embeddings in operational contexts.

All of these demos come in the form of XUnit tests.  To run them, open the `Embeddings.sln` solution in Visual Studio and run the tests in the `ADA2.Embeddings.Test` project, or execute the `dotnet test` command from the `ADA2.Embeddings.Tests` directory.

**Note:** These demos will run without the need for an Azure account because all of the specified embeddings have been cached in the `ADA2.Client.Entities.EmbeddingCache` provider. Any changes to the words or phrases that need to be embedded will require access to an Azure OpenAI service deployment. See [[Configuring the OpenAI Service|ConfiguringOpenAIService]] for more information.

For a local, non-cached embeddings workflow that compares sentence similarity to reason about chunk boundaries, see [[Chunking|Chunking]].

### [[Distance Demos|EmbeddingsDistance]]

Demonstrates how embeddings encode both semantic and contextual information of words and phrases.

### [[Vector Math Demos|EmbeddingsMath]]

Demonstrates how vector math can be used to reason about the relationships between words and phrases.

### [[Model Bias Demos|EmbeddingsBias]]

Demonstrates how embeddings models can be biased and how to expose specific biases.

### [[Data Classification &amp; Normalization Demos|EmbeddingsNormalization]]

Demonstrates how unstructured data can be categorized into known groups using embeddings models.

### [[Polarity Detection|EmbeddingsPolarityDetection]]

Demonstrates how embeddings models can be used to detect the polarity of text.

### [[Sentiment Analysis|EmbeddingsSentimentAnalysis]]

Demonstrates how embeddings models can be used to perform sentiment analysis.

### [[Semantic Similarity|SemanticSimilarity]]

Demonstrates how embeddings models can be used to compare sentence similarity and identify cohesive chunks of related text.

## Available Code Demos

### [[Crafting AI|CraftingAI]] &#x26A1; NEW &#x26A1;
Demo code illustrating the concepts underlying Machine Learning models, particularly neural networks. 
Note: these models perform iterative calculations rather than matrix operations to illustrate the underlying concepts, they are not intended for use in production.

### [[Embeddings|Embeddings]]
A set of demos showcasing the flexibility, intricacy, and some of the biases of GPT Embeddings using the `text-embedding-ada-002` model.

### [[Chunking|Chunking]]
A demo that uses local embeddings to compare sentence similarity and infer likely chunk boundaries.

### Tokenization
A sample [cl100k Tokenizer](https://github.com/bsstahl/AIDemos/blob/master/Tokenizer/Tokenizer/Model.cs), of the type used to encode text prior to processing by GPT models. This implementation was built in a way that it makes it easier to understand what is happening during the tokenization process. As such, it is wildly inefficient and should not be considered for use in production. Please use [SharpToken](https://github.com/dmitry-brazhenko/SharpToken) or [TikTokenSharp](https://github.com/aiqinxuancai/TiktokenSharp) for .NET production applications.

### [[Chutes & Ladders|ChutesAndLadders]]
A demonstration of a variety of AI techniques used to create different strategies for playing a variant of the Chutes & Ladders board game.

### [[Hybrid Conference Scheduler|HybridConferenceScheduler]]
A demonstration of an AI solution that is a Hybrid of Optimization and Logical techniques. This allows the AI to not only find the best possible solution, it can provide details as to why that solution was selected.

### [[Congressional Voting Model - Trained Using Amoeba Optimization|VotingAmoebas]]
A demonstration of using an alternative optimization mechanism to train an ML model. In this case, we use the bio-inspired Amoeba Optimization method to train a model that predicts the political party of a congressperson based on his or her pattern of voting.

### [[Retrieval Augmented Generation|Rag]] &#x1F477; WIP &#x1F477;
Demos showcasing the process of [Retrieval Augmented Generation](https://github.com/bsstahl/AIDemos/blob/master/RAG/RagDemo.sln).

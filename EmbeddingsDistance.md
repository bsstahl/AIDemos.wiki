## Embeddings Distance Demos

A set of [XUnit tests](https://github.com/bsstahl/AIDemos/blob/master/Embeddings/ADA2.Embeddings.Test/DistanceTests.cs) showcasing how embeddings represent both semantic and contextual information about words and phrases.

### Homonyms

Embeddings encode some of the context of the text, so homonyms do not generally have the same embedding values and will be closer in the embedding space to their respective meanings. In this example, "I'm getting new RAM for my PC" is close to "Memory", while "I'm going to pull my boat with my Ram" is close to "Truck" and "I'm getting a ram and a ewe" is close to "goat". 

Interestingly, "I'm getting a new ram", which could conceivably be any of the 3, but seems to be a better fit to "Truck" or "Goat", is actually closest to "Memory", exposing the technical bias inherent in the model.

### Idioms

Embeddings encode the idiomatic nature of certain expressions, so that they will have similar values to a literal statement with the same meaning. A non-idiomatic form of basically the same phrase does not exhibit this feature. So, "He kicked the bucket" is close to "He died" in the embeddings space, but "He kicked a bucket" and "He kicked bucket" are not.

### Sarcasm

Embeddings encode the sarcastic nature of certain expressions, so, that they will have similar values to a sincere statement with the same meaning.

### Language

Embeddings encode the meaning of expressions independent of the language used, so they will have similar values to an equivalent statement in another language, though not identical values since language is also encoded.

### Antonyms

The largest cosine distances are for words/phrases that are both semantically and contextually opposite. Antonyms are not necessarily maximally distant from each other since they share many common traits and often are similar within the context.

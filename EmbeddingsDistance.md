## Embeddings Distance Demos

A set of [XUnit tests](https://github.com/bsstahl/AIDemos/blob/master/Embeddings/ADA2.Embeddings.Test/DistanceTests.cs) showcasing how embeddings represent both semantic and contextual information about words and phrases.

### Homonyms

Embeddings encode some of the context of the text, so words that are homonyms ("Ram" the animal and "Ram" the truck) do not generally have the same embedding values and will be closer in the embedding space to their respective meanings. In this example, "I'm getting new RAM for my PC" has an embedding close to "Memory", while "I'm going to pull my boat with my Ram" has an embedding close to "Truck" and "I'm getting a ram and a ewe" has an embedding close to "goat". 

Interestingly, "I'm getting a new ram", which could conceivably be referring to any of the three meanings, aligns most closely with "Memory" in the model's embedding space. This exposes a potential bias in the model, likely resulting from the training data it was provided. Since the model was trained by technical people, predominantly on documents from the Internet which are often technical, it might be more inclined to associate 'ram' with computer memory rather than a truck or a male sheep. This highlights the importance of diverse and representative training data in machine learning.

### Idioms

Embeddings encode the idiomatic nature of certain expressions, so that they will have similar values to a literal statement with the same meaning. A non-idiomatic form of basically the same phrase does not exhibit this feature. So, "He kicked the bucket" is close to "He died" in the embeddings space, but "He kicked a bucket" and "He kicked bucket" are not.

### Sarcasm

Embeddings encode the sarcastic nature of certain expressions, so, that they will have similar values to a sincere statement with the same meaning.

### Language

Embeddings encode the meaning of expressions independent of the language used, so they will have similar values to an equivalent statement in another language, though not identical values since language is also encoded.

### Antonyms

The largest cosine distances are for words/phrases that are both semantically and contextually opposite. Antonyms are not necessarily maximally distant from each other since they share many common traits and often are similar within the context.

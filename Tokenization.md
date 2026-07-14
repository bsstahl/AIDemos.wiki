## Tokenization Demo

[This c# tokenizer demo](https://github.com/bsstahl/AIDemos/blob/master/Tokenizer/Tokenizer/Model.cs) shows how GPT-style tokenization works using a clarity-first implementation of a `cl100k` tokenizer.

The demo was intentionally built to make the tokenization process easier to understand, not to maximize runtime performance. You can use it to step through encoding/decoding behavior and see how text gets transformed into tokens before model processing.

For background and a detailed walkthrough of the approach, see [Understanding GPT Tokenization](https://cognitiveinheritance.com/Posts/understanding-gpt-tokenization.html).

**Note:** This implementation is educational and not intended for production use. For production .NET applications, prefer [SharpToken](https://github.com/dmitry-brazhenko/SharpToken) or [TikTokenSharp](https://github.com/aiqinxuancai/TiktokenSharp).

## Crafting AI - Code Maintainability Model

[This Excel workbook](https://github.com/bsstahl/AIDemos/blob/master/CraftingAI/Maintainability%20Model.xlsx) demonstrates a model configuration for a single-layer linear perceptron model with 2 inputs. In this example, we model a silly way to identify code that may not be maintainable based on the 2 inputs, Cyclomatic Complexity and Code Coverage.

The most interesting part of this model is how the relationship between complexity and maintainability is managed. Since maintainability is inversely proportional to complexity, we chose to normalize the complexity input values by inverting and scaling them appropriately. In models being trained, we might allow the training process to determine this relationship.

![2-Input Perceptron](/images/AI%20Models%20-%202%20Input%20Linear%20-%201280x720.png)

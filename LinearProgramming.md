## Linear Programming - Pete's Pottery Paradise

[This c# console demo](https://github.com/bsstahl/AIDemos/tree/master/LinearProgramming) demonstrates how to use [Google OR-Tools](https://developers.google.com/optimization) to solve a small Linear Programming optimization problem.

Pete's Pottery Paradise makes small and large vases. The model decides how many of each vase to produce so Pete can maximize revenue while staying within limited clay and glaze inventory.

The demo's `SolveProductionModel()` method creates the GLOP linear solver, defines continuous production decision variables, adds the clay and glaze constraints, sets the revenue-maximizing objective, and calls `Solve()` to find the optimal production plan.

Run the demo from the AIDemos repository root:

```powershell
dotnet run --project .\LinearProgramming\LinearProgramming.csproj
```

To experiment with the model, update the `ClayAvailable` and `GlazeAvailable` constants at the top of [Program.cs](https://github.com/bsstahl/AIDemos/blob/master/LinearProgramming/Program.cs). Changing those inventory levels changes the feasible production plans and can produce a different optimal mix of small and large vases.

Project file: [LinearProgramming.csproj](https://github.com/bsstahl/AIDemos/blob/master/LinearProgramming/LinearProgramming.csproj)

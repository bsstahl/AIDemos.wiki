## Genetic Distance Demo

This demo combines:

* a **genetic algorithm** that generates expression candidates,
* **Ollama** for chat and embedding generation,
* **Qdrant** for vector storage/retrieval,
* an ASP.NET API endpoint to run the workflow, and
* a CLI runner for console execution.

Source: [GeneticDistance folder](https://github.com/bsstahl/AIDemos/tree/master/GeneticDistance)

### Dependencies

1. **.NET 10 SDK** (the projects target `net10.0`)
2. **Aspire workload** for the AppHost  
   `dotnet workload install aspire`
3. **Docker Desktop** (or compatible Docker engine) to host Qdrant and Ollama containers

**Ollama note:** You do **not** need a separate local Ollama install when starting from the AppHost; Aspire provisions an Ollama container and exposes it on port `11434`.

### Run the demo

From the `AIDemos/GeneticDistance` directory:

1. Start the Aspire AppHost:

```powershell
dotnet run --project .\GeneticDistance.AppHost\GeneticDistance.AppHost.csproj
```

2. (Optional) Run the CLI variant in a second terminal:

```powershell
dotnet run --project .\GeneticDistance.CLI\GeneticDistance.CLI.csproj
```

3. Run the API workflow (for example):

```http
POST http://localhost:61651/genetic-algorithm/run
```

### Tuning simulation parameters

Both the API and CLI read the same `GeneticAlgorithm` config section, so you can tune the simulation without code changes.

Edit these files:

* `GeneticDistance.Api/appsettings.json`
* `GeneticDistance.CLI/appsettings.json`

Current parameters:

```json
"GeneticAlgorithm": {
  "PopulationSize": 10,
  "Generations": 100,
  "SurvivorRatio": 0.5,
  "MutationCountMin": 1,
  "MutationCountMax": 3,
  "MaxCandidateAttemptsPerIndividual": 8
}
```

What they control:

* `PopulationSize`: individuals per generation.
* `Generations`: number of evolutionary iterations.
* `SurvivorRatio`: fraction of top candidates retained each generation.
* `MutationCountMin` / `MutationCountMax`: mutation range used when creating new individuals.
* `MaxCandidateAttemptsPerIndividual`: retries for generating a valid candidate before moving on.

You can also override values per run with environment variables (double-underscore mapping), for example:

```powershell
$env:GeneticAlgorithm__Generations = "250"
$env:GeneticAlgorithm__PopulationSize = "20"
dotnet run --project .\GeneticDistance.CLI\GeneticDistance.CLI.csproj
```

### What AppHost provisions

When AppHost starts, it automatically provisions:

* **Qdrant** container on `6333` (HTTP) and `6334` (gRPC)
* **Ollama** container on `11434`
* Ollama model pulls for:
  * `nomic-embed-text` (embeddings)
  * `qwen2.5:7b` (candidate generation)

**First run note:** If these models are not already present in the Ollama data volume, they will be downloaded on startup. This makes the first startup noticeably slower than subsequent runs.

Container lifetimes are configured as persistent, so data and pulled models are retained between runs.

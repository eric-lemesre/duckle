# Glossary

The words Duckle uses in its interface and documentation, with the meaning they have here. The last column is for translators: it says what the word must not be confused with, or that it stays as it is.

| Term | Meaning in Duckle | For translators |
|---|---|---|
| **Canvas** | The board where you draw a pipeline by placing nodes and connecting them. | |
| **Component** | A type of building block offered in the palette, such as *CSV* or *Filter*. Placed on the canvas, it becomes a node. | |
| **Context** | A named set of values, such as hosts or credentials, for one environment (dev, staging, production). A pipeline refers to them as `${name}`. | Not "context" in the sense of a situation. |
| **Duckie** | The built-in AI assistant. It drafts pipelines from a description and runs on your machine. | Product name, keep it. |
| **Edge** | A connection between two nodes. It carries rows from an output port to an input port. | |
| **Engine** | The database that executes the pipeline's queries, DuckDB by default. | Not a motor. |
| **Lineage** | The path of an output column back to the source columns it comes from. | Not family ancestry. |
| **LLM** | Large language model: the kind of AI model behind Duckie and the AI transforms. | Keep the abbreviation if your language uses it. |
| **MCP** | Model Context Protocol, which lets an AI agent drive Duckle. See the [MCP guide](mcp.md). | Keep it. |
| **Node** | One step of a pipeline, on the canvas. | A point in a graph. |
| **Pipeline** | A series of connected steps that reads, transforms and writes data. | Software sense, never a physical pipe. |
| **Port** | The point of a node where an edge starts or ends. | Not a harbour or a network port. |
| **Reject port** | The output that carries the rows a check refused. | |
| **Run** | To execute a pipeline, or one execution of it. | Not running on foot. |
| **Runner** | `duckle-runner`, the program that executes pipelines without the desktop app: schedules, history, web console. | Not a person who runs. |
| **Runtime** | The environment that executes pipelines. The status bar shows its state after "Runtime:". | Not a length of time. |
| **Sink** | A node that writes data to a destination, such as a file or a table. | A destination, not a kitchen sink. |
| **Source** | A node that reads data into the pipeline. | |
| **Transform** | A node that changes the data between a source and a sink. | |
| **Workspace** | The folder that holds your pipelines, connections and contexts. | |

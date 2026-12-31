# LangGraph Sequential Greeting Example

A minimal LangGraph project that demonstrates a two-node sequential graph. The
graph accepts a person's name, passes that state through two greeting nodes,
and produces a final greeting.

## What the code does

The implementation lives in [`graph.py`](graph.py) and defines a `State`
`TypedDict` with:

- `name`: the input name
- `greeting`: the greeting produced by the graph

The graph has this flow:

```text
__start__ -> greeting1 -> greeting2 -> __end__
```

1. `greeting1` reads `state["name"]` and creates:
   `Hello <name>, How are you`
2. `greeting2` does not use the incoming name. It replaces the greeting with:
   `Hello rahul, How are you`
3. The graph returns the complete state, including the original `name` and the
   final `greeting`.

The current invocation is:

```python
result = graph.invoke({"name": "mohan"})
```

It prints:

```text
{'name': 'mohan', 'greeting': 'Hello rahul, How are you'}
```

The final greeting is `Hello rahul...` because `greeting2` deliberately
hardcodes `"rahul"` and overwrites the greeting created by `greeting1`.

## Project files

- [`graph.py`](graph.py): graph state, node functions, graph construction,
  invocation, and visualization output.
- [`requirements.txt`](requirements.txt): Python dependencies.
- [`graph.png`](graph.png): generated Mermaid graph image.
- [`langraphvenv/`](langraphvenv): local Windows virtual environment included
  with this workspace.

## Requirements

- Python 3.12 (the included virtual environment was created with Python 3.12)
- `langgraph`
- `grandalf`

`grandalf` is used by LangGraph's ASCII graph renderer. `langgraph` provides
the `StateGraph`, graph compilation, invocation, and visualization APIs.

## Setup

From the project directory, create and activate a virtual environment:

```powershell
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

If you want to use the included `langraphvenv` environment instead:

```powershell
langraphvenv\Scripts\Activate.ps1
```

The included environment is Windows-specific because its `Scripts` directory
and executable files were created for Windows.

## Run

With the virtual environment activated:

```powershell
python graph.py
```

The script performs three actions:

1. Invokes the compiled graph with `{"name": "mohan"}`.
2. Prints the resulting state.
3. Prints the graph as ASCII and attempts to regenerate `graph.png` with
   Mermaid.

The ASCII visualization is produced by:

```python
graph.get_graph().draw_ascii()
```

The PNG visualization is produced by:

```python
graph.get_graph().draw_mermaid_png(output_file_path="graph.png")
```

Regenerating the PNG may require internet access because Mermaid rendering can
use a remote Mermaid service. The existing [`graph.png`](graph.png) remains
available when the remote renderer cannot be reached.

## Modify the example

To use the input name in both nodes, change `greeting2` to:

```python
def greeting_node2(state: State):
    name = state["name"]
    greeting = f"Hello {name}, How are you"
    return {"greeting": greeting}
```

With this change, invoking the graph with `"mohan"` produces:

```text
{'name': 'mohan', 'greeting': 'Hello mohan, How are you'}
```

To try another input name, change the invocation:

```python
result = graph.invoke({"name": "your-name"})
```
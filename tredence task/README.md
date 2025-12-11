# Mini Workflow Engine (LangGraph-Lite)

A minimal workflow/agent engine inspired by LangGraph, implemented using **Python** and **FastAPI**.  
This project demonstrates the fundamentals of building a workflow engine with:

- Nodes as Python functions  
- Shared state that flows through nodes  
- Static edges defining the default workflow path  
- Dynamic branching based on state  
- Looping until a condition is satisfied  
- Complete execution logs  

The repository includes a fully working example workflow: **Code Review Mini-Agent**.

---

##  Features

### ✔ Nodes  
Each node is a simple Python function:

```python
def my_node(state, tools) -> str | None:
```

Nodes may:
- Read and modify shared `state`
- Return `None` → follow static edges
- Return a node name → dynamic branching or looping

### ✔ Shared State  
Nodes communicate entirely through a shared, mutable dictionary.

### ✔ Static Edges  
Define the default execution flow:

```
extract → check_complexity → detect_issues → suggest_improvements → evaluate_quality
```

### ✔ Branching  
Nodes may override the next step:

```python
return "suggest_improvements"
```

### ✔ Looping  
Nodes may repeatedly jump back to previous nodes until a condition is met.

### ✔ Execution Log  
For every step:

- Node executed  
- State before  
- State after  
- Dynamic transition (if any)

### ✔ FastAPI APIs  
The engine is accessible through:

| Method | Route | Description |
|--------|--------|-------------|
| POST | `/graph/create` | Register a new workflow graph |
| POST | `/graph/run` | Execute a graph synchronously |
| GET | `/graph/state/{run_id}` | Retrieve logged state + steps |

---

## Example Built-In Workflow: Code Review Agent

This sample workflow processes source code by:

1. Extracting function names  
2. Calculating simple complexity metrics  
3. Detecting issues (e.g., debug prints, TODOs, wildcard imports)  
4. Suggesting improvements and generating a quality score  
5. Looping until quality threshold is met or max iterations reached  

This demonstrates branching and looping as required.

---

##  How to Run

### 1. Install dependencies

```bash
pip install fastapi uvicorn
```

### 2. Start FastAPI

```bash
uvicorn app.main:app --reload
```

Server starts at:

```
http://127.0.0.1:8000
```

### 3. Open Swagger API UI

Visit:

```
http://127.0.0.1:8000/docs
```

Use it to run workflows and inspect state.

---

##  Run the Code Review Workflow

Use this JSON in `POST /graph/run`:

```json
{
  "graph_id": "code_review",
  "initial_state": {
    "code": "def add(a, b):\n    print(a+b)\n    return a+b",
    "threshold": 0.8,
    "max_loops": 3
  }
}
```

Retrieve the final state and logs:

```
GET /graph/state/{run_id}
```

---

##  Creating a Custom Graph

Example body for `/graph/create`:

```json
{
  "name": "quick_complexity_check",
  "nodes": [
    {"name": "extract", "function": "extract"},
    {"name": "check_complexity", "function": "check_complexity"}
  ],
  "edges": {
    "extract": "check_complexity",
    "check_complexity": null
  },
  "start_node": "extract"
}
```

You can then run it using `/graph/run`.

---

##  Possible Improvements

Given more time, the following enhancements would be added:

- **Async node execution**
- **WebSocket log streaming**
- **Database-backed graph storage**
- **UI for building graphs visually**
- **Error routing & retry logic**
- **Parallel branches**
- **Additional real-world workflows**

---


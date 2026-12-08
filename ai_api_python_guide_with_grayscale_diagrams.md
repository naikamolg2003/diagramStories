# Invoking AI APIs with Python: Mermaid Diagrams & Architectural Patterns

---

## 1. What Are These Diagram Patterns Called?

The diagram pattern you shared is known by a few standard industry names depending on context:

1. **System Architecture Diagram / Cloud Architecture Diagram (or Block Diagram):**
   * This is the most common industry term. It visualizes components, services, or modules as discrete boxes (nodes) and shows interactions, network flows, or dependencies via directional arrows (edges).
2. **C4 Model (specifically Container or Component Diagrams):**
   * In software architecture, the C4 standard defines four zoom levels (Context, Container, Component, Code). The block-and-arrow format mapping logical boundaries and subsystems is a classic **Container/Component Diagram**.
3. **Directed Graph (Graph Theory / Data Flow):**
   * Formally in computer science and diagram engines (like Mermaid, Graphviz/DOT, and PlantUML), this pattern is a **Directed Graph (DAG)** or **Node-Link Diagram**, where nodes represent entities and directed links represent relationships or data flows.

---

## 2. Antigravity IDE Setup: Do You Need Plugins?

**No.** To execute an AI API call:
* You only need the **standard Python environment** (Python 3.10+).
* You do **not** need complex AI orchestrators, agent frameworks, or heavy extensions inside Antigravity.
* Only the base package `google-genai` (or `requests`) installed in your active environment is needed.

---

## 3. Working Python Code (`invoke_ai.py`)

```python
import os
import sys
from google import genai

def generate_ai_response(prompt_text: str) -> str:
    api_key = os.environ.get("GEMINI_API_KEY")
    if not api_key:
        print("[Error] GEMINI_API_KEY environment variable is missing.", file=sys.stderr)
        sys.exit(1)

    # Initialize client
    client = genai.Client(api_key=api_key)

    # Invoke model
    response = client.models.generate_content(
        model="gemini-2.5-flash",
        contents=prompt_text,
    )
    return response.text

if __name__ == "__main__":
    user_prompt = "Explain in two sentences why the sky is blue."
    print(f"Prompt: {user_prompt}\n")
    output = generate_ai_response(user_prompt)
    print("AI Response:\n" + output)
```

---

## 4. Architectural Diagrams (Mermaid.js — Plain Grayscale, Solid Lines)

*Note: All diagrams use solid directional links (`-->` or `->>`). No dotted lines (`-.->`) are used.*

### Diagram 1: Context / Boundary Architecture (Mermaid Flowchart)

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryBorderColor': '#333333', 'primaryTextColor': '#111111', 'lineColor': '#333333', 'edgeLabelBackground':'#ffffff'}}}%%
flowchart LR
    User["Human User<br/>(Terminal / IDE)"]
    
    subgraph LocalMachine ["Local Machine Boundary"]
        App["Python Application<br/>(invoke_ai.py)"]
        Env["Environment<br/>(GEMINI_API_KEY)"]
    end
    
    Cloud["Remote Gemini Cloud<br/>(generativelanguage.googleapis.com)"]

    User -->|Prompts & Runs| App
    Env -->|Supplies Token| App
    App -->|HTTPS TLS POST / JSON| Cloud
    Cloud -->|HTTP 200 Stream / Payload| App
    App -->|Prints Output| User
```

---

### Diagram 2: Hub-and-Spoke Pattern (Mermaid Flowchart)

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryBorderColor': '#333333', 'primaryTextColor': '#111111', 'lineColor': '#333333'}}}%%
flowchart TD
    Hub["Core Client Engine<br/>(genai.Client)"]
    
    OS["Operating System<br/>(Environment Variables)"]
    SDK["Google GenAI SDK<br/>(Serialization & Transport)"]
    Caller["Caller Script<br/>(invoke_ai.py)"]
    Endpoint["Gemini Remote Server<br/>(gemini-2.5-flash)"]

    OS -->|Reads Auth Credentials| Hub
    SDK -->|Provides HTTP Transport| Hub
    Caller -->|Passes Prompt String| Hub
    Hub -->|Dispatches Network Request| Endpoint
    Endpoint -->|Returns Generated Text| Hub
    Hub -->|Yields Response String| Caller
```

---

### Diagram 3: Decomposition / Pipeline Pattern (Execution Blocks)

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#ffffff', 'primaryBorderColor': '#333333', 'primaryTextColor': '#111111', 'lineColor': '#333333'}}}%%
flowchart TD
    B1["Block 1: Credential Validation<br/>Read GEMINI_API_KEY from os.environ"]
    B2["Block 2: Client Instantiation<br/>Construct genai.Client(api_key=...)"]
    B3["Block 3: Request Serialization<br/>Package prompt into contents schema"]
    B4["Block 4: Network Dispatch<br/>POST via HTTPS TLS to Google endpoint"]
    B5["Block 5: Response Parsing<br/>Deserialize JSON & extract text property"]
    B6["Block 6: Output Emission<br/>Render text result to stdout"]

    B1 --> B2
    B2 --> B3
    B3 --> B4
    B4 --> B5
    B5 --> B6
```

---

### Diagram 4: Invocation Lifecycle (Mermaid Sequence Diagram)

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'actorBkg': '#ffffff', 'actorBorder': '#333333', 'actorTextColor': '#111111', 'signalColor': '#333333', 'signalTextColor': '#111111'}}}%%
sequenceDiagram
    autonumber
    actor User as Developer / CLI
    participant Script as invoke_ai.py
    participant OS as OS Environment
    participant API as Gemini Cloud API

    User->>Script: Run script
    Script->>OS: Read GEMINI_API_KEY
    OS->>Script: Return key string
    Script->>API: POST /v1beta/models/gemini-2.5-flash:generateContent
    API->>Script: 200 OK (JSON candidate response)
    Script->>User: Display response.text
```
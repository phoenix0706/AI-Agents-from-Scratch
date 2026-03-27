# AI Agents from Scratch (Core Patterns)

A hands-on collection of Jupyter notebooks implementing foundational AI agent patterns from scratch using Python and the OpenAI API. Each notebook is a self-contained deep-dive into one architectural pattern, built step-by-step without relying on agent frameworks.

## Notebooks

### 1. Simple ReAct Agent (`SimpleReactAgentfromScratch.ipynb`)

![alt text](./images/react.png)
Implements the **ReAct (Reasoning + Acting)** pattern — one of the most influential agent architectures.

The agent operates in a loop:

```
Thought → Action → PAUSE → Observation → ... → Answer
```

- Builds an `Agent` class that maintains chat history and calls the LLM
- Defines custom tools (`calculate`, `average_dog_weight`) as plain Python functions
- Adds a `query()` loop that parses LLM output with regex and dispatches tool calls automatically
- Model: `gpt-4o`

### 2. Reflection Pattern (`AIAgentsfromScratch_ReflectionPattern.ipynb`)

![alt text](./images/reflection.png)

Implements the **Reflection** pattern — where an LLM iteratively improves its own output through a generate-critique loop.

```
Generate → Reflect/Critique → Revise → Reflect → ... (n steps)
```

- Two separate chat histories: one for generation, one for reflection
- A `ReflectionAgent` class with `generate()` and `reflect()` methods
- Introduces `ChatHistory` and `FixedFirstChatHistory` — bounded queues that keep the system prompt pinned while sliding older messages out
- Demo task: generating and iteratively improving a Merge Sort implementation, with "Andrej Karpathy" as the reflection persona
- Model: `gpt-4o-mini`

### 3. Tool Use Pattern (`Tool_Use_Pattern.ipynb`)

![alt text](./images/tool_use_pattern.png)

Implements the **Tool Use** pattern — giving an LLM access to external functions via structured prompting.

- Wraps Python functions in a `Tool` class with auto-generated JSON signatures (from type annotations + docstrings)
- A `@tool` decorator transforms any function into a `Tool` object
- `ToolAgent` builds the system prompt dynamically from registered tools, parses `<tool_call>` XML tags in the LLM response, validates argument types, and feeds observations back
- Demo tool: fetches live top stories from the Hacker News API
- Model: `gpt-4o-mini`

### 4. Planning Pattern (`Planning_Pattern.ipynb`)

![alt text](./images/planning.png)

Implements a full **ReAct-based Planning** pattern — a more structured version where the agent explicitly reasons, plans tool calls, and loops until it arrives at a final answer, all driven by XML-tagged outputs.

```
<thought> → <tool_call> → <observation> → <thought> → ... → <response>
```

- `ReactAgent` class manages the full loop (up to `max_rounds`, default 10)
- The model outputs structured XML tags: `<thought>` for reasoning, `<tool_call>` for actions, `<observation>` for results, and `<response>` for the final answer
- `get_fn_signature()` auto-generates tool schemas from type annotations and docstrings; `validate_arguments()` handles type coercion before execution
- `extract_tag_content()` parses the LLM's tagged output at each step
- Demo: multi-step math problem — sum two numbers, multiply the result, then take the logarithm — using three simple math tools (`sum_two_elements`, `multiply_two_elements`, `compute_log`)
- Model: `gpt-4o`

## Patterns at a Glance

| Pattern    | Key Idea                                                      | Notebook                                      |
| ---------- | ------------------------------------------------------------- | --------------------------------------------- |
| ReAct      | Interleave reasoning and tool use in a loop                   | `SimpleReactAgentfromScratch.ipynb`           |
| Reflection | Self-critique loop to iteratively improve output              | `AIAgentsfromScratch_ReflectionPattern.ipynb` |
| Tool Use   | Structured function calling via prompts                       | `Tool_Use_Pattern.ipynb`                      |
| Planning   | Structured ReAct loop with XML-tagged thought/action/response | `Planning_Pattern.ipynb`                      |

## Setup

```bash
pip install openai colorama python-dotenv
```

Set your OpenAI API key:

```bash
# .env file (for local use)
OPENAI_API_KEY=sk-...

# or for Google Colab
# Store as a Colab secret named OPENAI_KEY
```

## Source of Inspiration

These notebooks are personal implementations built while studying:

- **"AI Agents in LangGraph"** — DeepLearning.AI short course (the ReAct agent structure closely follows the course material)
- **Simon Willison's ReAct pattern writeup** — [til.simonwillison.net/llms/python-react-pattern](https://til.simonwillison.net/llms/python-react-pattern) (referenced directly in the ReAct notebook)

The goal was to understand each pattern deeply by building it from the ground up — no LangChain, no LlamaIndex, just Python and the OpenAI API.

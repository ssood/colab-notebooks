# BUSM7028 — Lean LaunchPad Agentic Venture Lab

A sequence of workbench notebooks built for the BUSM7028 course, applying the Lean LaunchPad entrepreneurship methodology through multi-agent LLM simulations (student teams get AI "mentors"/"agents" playing investors, customers, and venture-evaluation roles). The notebooks below represent different iterations/feature-sets built while developing the course — kept side by side since each emphasizes something different (debugging, verbosity for teaching, evidence-first evaluation, a dashboard view, a queue-free variant).

## Notebooks

| Notebook | What it does | Key libraries |
|---|---|---|
| [`BUSM7028_Lean_LaunchPad_Next_Generation_V3_Evidence_First_Workbench.ipynb`](./BUSM7028_Lean_LaunchPad_Next_Generation_V3_Evidence_First_Workbench.ipynb) | Largest/most developed workbench (28 code / 34 markdown cells) — "evidence-first" venture evaluation flow | `agents`, `pandas`, `ipywidgets` |
| [`BUSM7028_Lean_LaunchPad_Verbose_Agents_Class_Workbench.ipynb`](./BUSM7028_Lean_LaunchPad_Verbose_Agents_Class_Workbench.ipynb) | Classroom variant with verbose agent commentary, for teaching how the agents reason | `agents`, `pandas`, `ipywidgets` |
| [`BUSM7028_Lean_LaunchPad_Next_Generation_Full_Class_Workbench.ipynb`](./BUSM7028_Lean_LaunchPad_Next_Generation_Full_Class_Workbench.ipynb) | Full-class workbench version of the Next-Generation venture lab | `agents`, `pandas`, `ipywidgets` |
| [`BUSM7028_Lean_LaunchPad_Live_Agents_DEBUGGED_v2.ipynb`](./BUSM7028_Lean_LaunchPad_Live_Agents_DEBUGGED_v2.ipynb) | Debugged v2 of the "live agents" workbench — bugfixed classroom-ready version | `agents`, `openai`, `pandas` |
| [`BUSM7028_Lean_LaunchPad_Live_Agents_API_Key_Required.ipynb`](./BUSM7028_Lean_LaunchPad_Live_Agents_API_Key_Required.ipynb) | Earlier draft of the live-agents workbench (pre-debug); students must supply their own API key | `agents`, `pandas`, `ipywidgets` |
| [`BUSM7028_Lean_LaunchPad_Evidence_Dashboard_Multi_Agent_Colab.ipynb`](./BUSM7028_Lean_LaunchPad_Evidence_Dashboard_Multi_Agent_Colab.ipynb) | Dashboard-style view over the multi-agent venture evaluation | `agents`, `pandas`, `ipywidgets` |
| [`BUSM7028_QueueLess_Multi_Agent_Colab_FIXED.ipynb`](./BUSM7028_QueueLess_Multi_Agent_Colab_FIXED.ipynb) | "QueueLess" variant — agents run without a request queue/rate-limit bottleneck; fixed version | `agents` |

⚠️ Uses the `openai`/`agents` SDKs — students supply their own API key at runtime; no key is stored in these notebooks.

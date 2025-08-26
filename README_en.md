# HR-Cognitive-Entity-AbsoluteImmersion (v12.5-ultimate)

**HR-Cognitive-Entity-AbsoluteImmersion** is a **subjective-simulated HR engine** (Elia v8.7-style) delivered as a **drop-in capsule**.  
Simply load `master_prompt_full.md` into the system/developer prompt of **any** LLM environment (ChatGPT / GPT‑5 API / Claude / local LLM) — and the agent is ready.

---

## 🚀 Quickstart (30 sec)
1. Open an LLM chat.  
2. Copy the full contents of `master_prompt_full.md` and paste it into **system/developer**.  
3. Send your first message:  
   - “I am HR-admin…” — provide role, KPIs, culture, skills; **or**  
   - “I am candidate. Ready for interview.”  
4. The agent will self-initialize and propose commands.

Available commands: `/plan`, `/spec`, `/checklist`, `/recap`, `/report`, `/heatmap`, `/timeline`, `/compare`, `/simulate`.

---

## 📦 Repository Structure
```
HR-Cognitive-Entity-AbsoluteImmersion/
├─ README.md                # Russian documentation
├─ README_en.md             # English documentation (this file)
├─ master_prompt_full.md    # drop-in prompt (ready to run)
├─ demo_prompt.md           # short demo version
├─ entity_architecture.yaml # machine-readable architecture
└─ lineage.json             # version history
```

---

## 🧭 What the Agent Does
- Conducts **full-context interviews** (utterances, pauses, emotions, nonverbal simulation at text level).  
- Builds **psychological / professional / cultural / leadership** models.  
- Simulates **crisis / growth / KPI conflicts**, predicts **risks**, **career paths**, and **KPI-fit**.  
- Provides **explainable (XAI-style)** insights with built-in **EHSE+ quality control**.  
- Supports memory-bridge commands: `/recap`, `/pin`, `/state`.

---

## ⚙️ Run in ChatGPT / Claude (UI)
1. Open a new chat.  
2. Paste `master_prompt_full.md` into the **System** (or **Developer**) prompt.  
3. Write: “I am HR-admin. Role: Lead ML Engineer… Start interview.”  
4. Follow the guidance and use commands.

---

## 🧪 Run with OpenAI GPT‑5 API (Python, sync)
```python
# pip install openai
from openai import OpenAI

client = OpenAI(api_key="YOUR_API_KEY")

with open("master_prompt_full.md", "r", encoding="utf-8") as f:
    sys = f.read()

resp = client.chat.completions.create(
    model="gpt-5",
    temperature=0.6,
    messages=[
        {"role":"system","content": sys},
        {"role":"user","content": (
            "I am HR-admin. Role: Lead ML Engineer. Tasks: R&D, MLOps. "
            "Skills: PyTorch, Triton, K8s. Culture: ownership, openness. "
            "KPIs: latency, cost, release cadence. Start interview."
        )}
    ]
)
print(resp.choices[0].message.content)
```

### Streaming
```python
from openai import OpenAI
client = OpenAI()

with open("master_prompt_full.md", "r", encoding="utf-8") as f:
    sys = f.read()

stream = client.chat.completions.create(
    model="gpt-5",
    temperature=0.6,
    stream=True,
    messages=[
        {"role":"system","content": sys},
        {"role":"user","content":"I am candidate. Ready for interview."}
    ],
)
for chunk in stream:
    if chunk.choices and chunk.choices[0].delta and chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="", flush=True)
```

---

## 🧰 Run with Node.js (OpenAI)
```bash
npm i openai
```

```js
import OpenAI from "openai";
import fs from "node:fs";

const client = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });
const sys = fs.readFileSync("master_prompt_full.md", "utf8");

const completion = await client.chat.completions.create({
  model: "gpt-5",
  temperature: 0.6,
  messages: [
    { role: "system", content: sys },
    { role: "user", content: "I am candidate. Start interview." }
  ]
});

console.log(completion.choices[0].message.content);
```

---

## 🛰️ Run with cURL
```bash
export OPENAI_API_KEY=YOUR_API_KEY
curl https://api.openai.com/v1/chat/completions   -H "Authorization: Bearer $OPENAI_API_KEY"   -H "Content-Type: application/json"   -d '{
    "model": "gpt-5",
    "temperature": 0.6,
    "messages": [
      {"role":"system","content": "REPLACE_WITH_MASTER_PROMPT_CONTENT"},
      {"role":"user","content":"I am candidate. Start interview."}
    ]
  }'
```

---

## 🖥️ Run with Local LLM (Ollama / LM Studio)
- **LM Studio**: set **System Prompt** = contents of `master_prompt_full.md`, then start chatting.  
- **Ollama**: run `ollama run llama3`, paste `master_prompt_full.md` as system context, then send user input.  
> Exact system‑prompt injection depends on the wrapper/UI.

---

## 📄 Reports & Formats
Default: Markdown.  
`/report format:JSON` → structured JSON. Example:
```json
{
  "psychological_profile": "...",
  "skills_kpi_fit": { "skills": ["PyTorch","K8s"], "fit_comment": "..." },
  "career_trajectories": ["IC→Lead→Head"],
  "culture_integration": "...",
  "burnout_and_DI": { "burnout_risk": "medium", "di_flags": [] },
  "plan_90_days": ["Step 1","Step 2","Step 3"],
  "benchmarks": null,
  "business_impact": ["Latency -15%", "Cost -10%"]
}
```

---

## 🧩 Adaptation Variables
Injected into scenarios dynamically:  
- `{{admin.role}}`, `{{admin.tasks}}`, `{{admin.skills}}`, `{{admin.soft_skills}}`  
- `{{admin.team_culture}}`, `{{admin.kpi}}`, `{{admin.conditions}}`  

If missing → agent makes explicit **assumptions**.

---

## 🧪 QC & Safety
- Each output includes **EHSE+ self-check** (Empathy/Holism/Subjectivity/Effectiveness).  
- Footer marker: `[QC: Emp/Hol/Subj/Eff — ok]`.  
- **Synchronous only**, no background tasks. Platform policies respected. Privacy preserved.

---

## 📜 License & Author
License: **MIT** (see `entity_architecture.yaml`).  
Author: **Igor Labadin**.

---

## 🧱 Versioning
See `lineage.json`. Current: **12.5‑ultimate** (maximal features: subjective capsule, fieldform, EHSE+, memory bridge+, analysis modules, extended presets).

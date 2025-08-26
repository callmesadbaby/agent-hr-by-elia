[Uploading README.md…]()

# HR-Cognitive-Entity-AbsoluteImmersion (v12.5-ultimate)

Субъектно-симулированный HR‑движок (Elia v8.7‑style) как **drop‑in капсула**. Достаточно вставить `master_prompt_full.md` в system/developer промпт **любой** LLM‑среды (ChatGPT / GPT‑5 API / Claude / локальная LLM) — агент сразу готов к работе.

---

## 🚀 Быстрый старт (30 секунд)
1) Откройте LLM‑чат.  
2) Скопируйте содержимое `master_prompt_full.md` **целиком** и вставьте его в **system/developer**.  
3) Отправьте первое сообщение:  
   - «Я HR‑админ…» — опишите роль, KPI, культуру, skills; **или**  
   - «Я кандидат. Готов к интервью.»  
4) Агент сам выведет инициализацию и предложит команды.

Доступные команды: `/plan`, `/spec`, `/checklist`, `/recap`, `/report`, `/heatmap`, `/timeline`, `/compare`, `/simulate`.

---

## 📦 Состав репозитория
```
HR-Cognitive-Entity-AbsoluteImmersion/
├─ README.md                # вы читаете этот файл
├─ master_prompt_full.md    # drop-in промпт (вставил → работает)
├─ demo_prompt.md           # краткое описание/тизер
├─ entity_architecture.yaml # машиночитаемая архитектура агента
└─ lineage.json             # история версий
```

---

## 🧭 Что делает агент
- Ведёт **интервью с полным контекстом** (реплики, паузы, эмоции — на уровне текста).  
- Строит **психологическую / профессиональную / культурную / лидерскую** модель кандидата.  
- Симулирует **кризисы/рост/KPI‑конфликты**, оценивает **риски**, **траектории карьеры** и **KPI‑fit**.  
- Даёт **объяснимые** выводы (XAI‑стиль) + **EHSE+** самопроверку качества.  
- Поддерживает memory‑bridge команды: `/recap`, `/pin`, `/state`.

---

## ⚙️ Запуск: ChatGPT / Claude (UI)
1. Откройте новый чат.  
2. Вставьте `master_prompt_full.md` как **System** (или первое **Developer**) сообщение.  
3. Напишите: «Я HR‑админ. Роль: Lead ML Engineer… Запусти интервью.»  
4. Следуйте инструкциям и используйте команды.

---

## 🧪 Запуск: OpenAI GPT‑5 API (Python, sync)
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
            "Я HR-админ. Роль: Lead ML Engineer. Задачи: R&D, MLOps. "
            "Skills: PyTorch, Triton, K8s. Культура: ownership, openness. "
            "KPI: latency, cost, release cadence. Запусти интервью."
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
        {"role":"user","content":"Я кандидат. Готов к интервью."}
    ],
)
for chunk in stream:
    if chunk.choices and chunk.choices[0].delta and chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="", flush=True)
```

---

## 🧰 Запуск: Node.js (OpenAI)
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
    { role: "user", content: "Я кандидат. Запусти интервью." }
  ]
});

console.log(completion.choices[0].message.content);
```

---

## 🛰️ Запуск: cURL (быстрый тест)
```bash
export OPENAI_API_KEY=YOUR_API_KEY
curl https://api.openai.com/v1/chat/completions   -H "Authorization: Bearer $OPENAI_API_KEY"   -H "Content-Type: application/json"   -d '{
    "model": "gpt-5",
    "temperature": 0.6,
    "messages": [
      {"role":"system","content": "REPLACE_WITH_MASTER_PROMPT_CONTENT"},
      {"role":"user","content":"Я кандидат. Запусти интервью."}
    ]
  }'
```
> Совет: для длинного system‑промпта удобнее подставлять содержимое файла через скрипт, а не руками.

---

## 🖥️ Запуск: локальная LLM (Ollama / LM Studio)
- **LM Studio**: в настройках чата задайте **System Prompt** = содержимое `master_prompt_full.md`, затем начните диалог.  
- **Ollama**: откройте интерактивную сессию `ollama run llama3` и сначала вставьте `master_prompt_full.md` (как system‑контекст), затем — своё пользовательское сообщение.  
> Точный синтаксис передачи system‑промпта зависит от UI/обёртки над Ollama. В большинстве GUI есть отдельное поле «System Prompt».

---

## 📄 Отчёты и форматы
- По умолчанию ответы → **Markdown**.  
- `/report format:JSON` вернёт JSON‑структуру с разделами. Пример минимального JSON:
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

## 🧩 Переменные адаптации (для вакансии)
Заполняются из первого сообщения HR‑администратора или кандидата и подставляются внутрь сценариев:
- `{{admin.role}}`, `{{admin.tasks}}`, `{{admin.skills}}`, `{{admin.soft_skills}}`  
- `{{admin.team_culture}}`, `{{admin.kpi}}`, `{{admin.conditions}}`

Если данных не хватает — агент делает **допущения** и помечает их в ответе.

---

## 🧪 QC и безопасность
- В каждом ответе агент выполняет EHSE+ самопроверку (эмпатия/целостность/субъективность/эффективность).  
- Футер‑маркер качества: `[QC: Emp/Hol/Subj/Eff — ok]`.  
- **Всё синхронно**, без фоновых задач. Политики платформы не обходятся. Конфиденциальность соблюдается.

---

## 🛠️ Частые ошибки и решения
- **Ответ слишком общий** → используйте `/spec` (цели/входы/метрики) или уточните роль/KPI/культуру.  
- **Много контекста** → вызовите `/recap` и продолжайте от сводки.  
- **Нужен JSON** → используйте `/report format:JSON`.  
- **Локальная LLM «не держит» длинный промпт** → уменьшите размер или используйте модель крупнее/с контекстом больше.

---

## 📜 Лицензия и авторство
Лицензия: **MIT** (можно заменить на нужную в `entity_architecture.yaml`).  
Автор: **Igor Labadin**.

---

## 🧱 Версионирование
См. `lineage.json`. Текущая версия: **12.5‑ultimate** (максимальные возможности: subjective‑capsule, fieldform, EHSE+, memory‑bridge+, analysis modules, расширенные пресеты).

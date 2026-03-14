Senior engineers often use **PyDeps** to visualize the **entire Python import dependency graph**. It shows **which file imports which module**, and it immediately exposes:

* circular imports
* missing modules
* broken import chains
* hidden dependencies

This is perfect for your project structure.

---

# 1️⃣ Install the Tool

Run inside your project environment:

```bash
pip install pydeps
```

(or if you use `uv`)

```bash
uv add pydeps
```

---

# 2️⃣ Run Dependency Analysis

From the **project root** (important):

```bash
pydeps src
```

This will generate a **dependency graph image** automatically.

Example output file:

```
src.svg
```

or

```
src.png
```

---

# 3️⃣ What the Graph Shows

Example simplified graph:

```
training_pipeline
        ↓
data_ingestion
        ↓
config_entity
        ↓
constants
```

If there is a **circular import**, it will show something like:

```
constants → config_entity → constants
```

That immediately tells you why Python fails.

---

# 4️⃣ Best Command for Large ML Projects

Use this:

```bash
pydeps src --max-bacon=2 --show-deps
```

Explanation:

| option          | meaning                        |
| --------------- | ------------------------------ |
| `--max-bacon=2` | limits graph depth             |
| `--show-deps`   | shows dependency relationships |

This keeps the graph readable.

---

# 5️⃣ Focus Only on the Broken Pipeline

You can inspect just your pipeline module:

```bash
pydeps src.pipeline.training_pipeline
```

This shows **only the imports related to the pipeline**.

Very helpful for debugging.

---

# 6️⃣ Detect Circular Imports Automatically

Run:

```bash
pydeps src --show-cycles
```

If Python detects circular imports, you'll see:

```
Cycle detected:
src.constants → src.entity.config_entity → src.constants
```

That is usually the **real cause of mysterious import errors**.

---

# 7️⃣ Real Example (Typical ML Pipeline)

Graph might look like this:

```
training_pipeline
     ↓
data_ingestion
     ↓
config_entity
     ↓
constants
```

If `constants` also imports something from `pipeline`, then:

```
constants
   ↓
pipeline
   ↓
constants   ❌ circular import
```

Your code crashes instantly.

---

# 8️⃣ Where This Helps the Most

For projects like yours:

```
src
 ├─ pipeline
 ├─ components
 ├─ entity
 ├─ configuration
 ├─ constants
 ├─ logger
 └─ exception
```

When imports start chaining, debugging manually becomes hard.

`pydeps` **visualizes everything in seconds**.

---

# 9️⃣ My Recommended Debug Workflow

When an import fails:

Step 1

```
pydeps src --show-cycles
```

Step 2

```
python -X importtime tests/test_training_pipeline.py
```

Step 3

```
python
>>> import src.constants
>>> dir(src.constants)
```

This **always finds the bug quickly**.

---

# 🔟 One More Tool Used in Production

Another powerful tool is **SnakeViz**.

It visualizes:

* import time
* execution time
* slow modules

Very helpful when ML pipelines become large.

---

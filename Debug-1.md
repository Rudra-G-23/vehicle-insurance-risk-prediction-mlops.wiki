<html>
<body>
<!--StartFragment--><html><head></head><body><p><strong>very powerful debugging technique</strong> that many senior Python engineers use to find <strong>import errors instantly</strong>, especially in large ML / MLOps projects like yours.</p><p>Your project already has many layers:</p><pre><code>src
 ├─ pipeline
 ├─ components
 ├─ entity
 ├─ configuration
 ├─ constants
 ├─ exception
 └─ logger
</code></pre><p>When an import fails, Python only shows <strong>the last error</strong>, but the real problem may be <strong>3–4 imports earlier</strong>.</p><p>So engineers use <strong>3 techniques</strong>.</p><hr><h1>1️⃣ The Fastest Debug Trick: <code inline="">python -X importtime</code></h1><p>Python has a built-in import debugger.</p><p>Run:</p><pre><code class="language-bash">python -X importtime tests/test_training_pipeline.py
</code></pre><p>You will see something like:</p><pre><code>import time: self [us] | cumulative | imported package
import time: 2000 | 2000 | src.constants
import time: 5000 | 7000 | src.entity.config_entity
import time: 3000 | 10000 | src.components.data_ingestion
</code></pre><p>The <strong>last module before the crash</strong> is the one causing the problem.</p><p>This instantly shows where the import breaks.</p><hr><h1>2️⃣ Check What Python Actually Sees</h1><p>Sometimes Python loads the <strong>wrong module</strong>.</p><p>Open Python shell:</p><pre><code class="language-bash">python
</code></pre><p>Then run:</p><pre><code class="language-python">import src.constants
print(src.constants.__file__)
</code></pre><p>Example output:</p><pre><code>C:\Users\Rudra\Desktop\vehicle-insurance-risk-prediction-mlops\src\constants\__init__.py
</code></pre><p>If it shows something unexpected, like:</p><pre><code>...site-packages/constants.py
</code></pre><p>then Python is importing the <strong>wrong module</strong>.</p><hr><h1>3️⃣ Inspect Available Variables</h1><p>To see what Python actually imported:</p><pre><code class="language-python">import src.constants

print(dir(src.constants))
</code></pre><p>Output example:</p><pre><code>['DATABASE_NAME', 'COLLECTION_NAME', 'MONGODB_URL_KEY']
</code></pre><p>If <code inline="">PIPELINE_NAME</code> is missing, Python never loaded it.</p><p>Possible reasons:</p><ul><li><p>file not saved</p></li><li><p>circular import</p></li><li><p>wrong module path</p></li></ul><hr><h1>4️⃣ The Senior Engineer Trick (Most Powerful)</h1><p>Force reload the module:</p><pre><code class="language-python">import importlib
import src.constants

importlib.reload(src.constants)
</code></pre><p>Then check:</p><pre><code class="language-python">dir(src.constants)
</code></pre><p>This bypasses <strong>Python import caching</strong>.</p><hr><h1>5️⃣ Debug Import Order</h1><p>Add temporary prints in <code inline="">constants/__init__.py</code>:</p><pre><code class="language-python">print("constants module loaded")
</code></pre><p>Then run your pipeline.</p><p>If you don't see the message, Python never loaded that module.</p><hr><h1>6️⃣ Visualize the Import Chain (Super Powerful)</h1><p>Run:</p><pre><code class="language-bash">pip install pydeps
</code></pre><p>Then:</p><pre><code class="language-bash">pydeps src --max-bacon=2
</code></pre><p>This generates a <strong>dependency graph</strong> showing:</p><pre><code>pipeline
   ↓
components
   ↓
entity
   ↓
constants
</code></pre><p>If there is a <strong>circular import</strong>, you'll see it immediately.</p><hr><h1>7️⃣ The Trick I Personally Recommend for Your Project</h1><p>Since your project is an <strong>MLOps pipeline</strong>, add this debug snippet temporarily in your test file:</p><pre><code class="language-python">import src.constants

print("Loaded constants:", dir(src.constants))
</code></pre><p>Then run:</p><pre><code>python tests/test_training_pipeline.py
</code></pre><p>You will instantly see if <code inline="">PIPELINE_NAME</code> exists.</p><hr><h1>🚀 Bonus Tip (Important for Your Repo)</h1><p>Instead of this:</p><pre><code class="language-python">from src.constants import PIPELINE_NAME
</code></pre><p>Use this:</p><pre><code class="language-python">import src.constants as constants
</code></pre><p>Then:</p><pre><code class="language-python">constants.PIPELINE_NAME
</code></pre><p>Why this is better:</p>
Method | Risk
-- | --
Direct import | breaks if constant missing
Module import | safer


</body>
</html>
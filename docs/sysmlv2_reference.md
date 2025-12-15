# 📘 SysML‑v2 Data Models

SysML‑v2 introduces a **formally defined, layered data model architecture** built on top of **KerML**, the Kernel Modeling Language. This foundation gives SysML‑v2 far more precision, consistency, and automation potential than SysML‑v1.

Below is a structured breakdown of the key data model layers and concepts.

---

# 🧱 1. KerML: The Foundational Metamodel

KerML defines the **core semantic data structures** used by SysML‑v2. It provides the abstract modeling constructs that everything else builds on.

### Core KerML concepts include:

- **[Types](guide://action?prefill=Tell%20me%20more%20about%3A%20Types)** — classifiers for elements
- **[Features](guide://action?prefill=Tell%20me%20more%20about%3A%20Features)** — properties, ports, parameters
- **[Relationships](guide://action?prefill=Tell%20me%20more%20about%3A%20Relationships)** — part-of, generalization, associations
- **[Behaviors](guide://action?prefill=Tell%20me%20more%20about%3A%20Behaviors)** — actions, states, interactions
- **[Expressions](guide://action?prefill=Tell%20me%20more%20about%3A%20Expressions)** — constraints, calculations

SysML‑v2 extends these KerML constructs to define system‑specific semantics.

---

# 🏗️ 2. SysML‑v2 Metamodel

The SysML‑v2 metamodel defines the **domain‑specific data structures** for systems engineering. It organizes system information into coherent, interoperable model elements.

### Major SysML‑v2 metamodel domains:

- **[Structure Modeling](guide://action?prefill=Tell%20me%20more%20about%3A%20Structure%20Modeling)**  
  Blocks, parts, interfaces, ports, item flows
- **[Behavior Modeling](guide://action?prefill=Tell%20me%20more%20about%3A%20Behavior%20Modeling)**  
  Actions, activities, state machines, interactions
- **[Requirements Modeling](guide://action?prefill=Tell%20me%20more%20about%3A%20Requirements%20Modeling)**  
  Requirement definitions, satisfaction, verification
- **[Parametrics & Analysis](guide://action?prefill=Tell%20me%20more%20about%3A%20Parametrics%20%26%20Analysis)**  
  Constraints, equations, analysis contexts
- **[Verification & Validation](guide://action?prefill=Tell%20me%20more%20about%3A%20Verification%20%26%20Validation)**  
  Test cases, results, conformance relationships

These domains are unified under a single semantic framework, eliminating inconsistencies common in SysML‑v1.

---

# 🧩 3. Abstract Syntax Model

This defines the **formal structure** of SysML‑v2 elements—essentially the “grammar” of the language.

Examples:

- A `part` must be a `Feature` of a `Type`
- A `requirement` is a specialized `Constraint`
- A `state` belongs to a `StateMachine`

This formalization enables:

- **[automated reasoning](guide://action?prefill=Tell%20me%20more%20about%3A%20automated%20reasoning)**
- **[model transformations](guide://action?prefill=Tell%20me%20more%20about%3A%20model%20transformations)**
- **[tool interoperability](guide://action?prefill=Tell%20me%20more%20about%3A%20tool%20interoperability)**

---

# 🖼️ 4. Concrete Syntax Models

SysML‑v2 provides **two concrete syntaxes**:

### **[Graphical Syntax](guide://action?prefill=Tell%20me%20more%20about%3A%20Graphical%20Syntax)**

Diagrams similar to SysML‑v1 but more consistent and semantically grounded.

### **[Textual Syntax](guide://action?prefill=Tell%20me%20more%20about%3A%20Textual%20Syntax)**

A modern, code‑like modeling language enabling:

- version control
- automation
- scriptability
- AI‑assisted modeling

The textual syntax is a major advancement highlighted in the official specification.

---

# 🔗 5. Serialization & Exchange Model (SysML‑v2 API & Services)

SysML‑v2 includes a standard **API and data exchange format**, enabling tools to interoperate using a shared representation.

This includes:

- **[Model repository services](guide://action?prefill=Tell%20me%20more%20about%3A%20Model%20repository%20services)**
- **[Query services](guide://action?prefill=Tell%20me%20more%20about%3A%20Query%20services)**
- **[Change management](guide://action?prefill=Tell%20me%20more%20about%3A%20Change%20management)**
- **[Interchange formats](guide://action?prefill=Tell%20me%20more%20about%3A%20Interchange%20formats)** (JSON‑based)

This is a major improvement over XMI‑based SysML‑v1 interchange.

---

# 📚 6. Example SysML‑v2 Models

A curated collection of real SysML‑v2 models is available on GitHub, showing how the data model is used in practice.

---

# Sources

GitHub SysML‑v2 Models Repository  
 OMG SysML‑v2 Specification Overview  
 INCOSE SysML‑v2 Overview Presentation

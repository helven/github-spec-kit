# GitHub Spec Kit

## Prerequisites

Spec Kit requires an AI coding agent to run its commands (e.g., `/specify.plan`). Supported agents include:
- GitHub Copilot
- Claude Code
- Amazon Q Developer
- Cursor
- Windsurf
- And other IDE-based AI agents

## CLI Installation

1. Install specify into this machine:
   ```bash
   uv tool install specify-cli --from git+https://github.com/github/spec-kit.git
   ```

2. Install spec kit to current directory and select your AI agent:
   ```bash
   specify init .
   ```
   
   This will check available tools and prompt you to select which AI agent you'll be using.

## Manual Installation

Download the latest release from: https://github.com/github/spec-kit/releases/tag/v0.0.90

---

## ⚡ 1. Standard Pipeline
**Optimized for: Rapid Prototyping & Simple Scripts.**
[View Workflow](Standard-pipeline.md)

### 🧩 The Standard "Happy Path"

*This is how the tool works out-of-the-box without your optimizations.*

| Step | Action | Output | Note |
| --- | --- | --- | --- |
| **1. Requirements** | `/specify` (Interactive Chat) | `spec.md` | You chat, it writes the doc. |
| **2. Review** | Human Check | `spec.md` (Approved) | You say "Looks good." |
| **3. Planning** | `/plan` (Agent Command) | `plan.md` & `tasks/` | It breaks the spec into a list. |
| **4. Execution** | Agent runs Tasks | Code (`src/*.ts`) | It executes the plan. |
| **5. Tada** | "Done" | App | You hope it works. |

The Standard Pipeline is the default "Happy Path" designed for speed and simplicity. It relies on the Agent's native autonomy to bridge the gap between requirements and code. It is a linear process best suited for MVPs, scripts, or projects where speed is prioritized over strict architectural control.

**Key Features:**
* **Interactive Drafting:** The user collaborates directly with the Agent via `/specify` to generate the specification in a single session.
* **Autonomous Planning:** Utilizes the built-in `/plan` command, allowing the Agent to determine the implementation strategy and task order without external templates.
* **Continuous Context:** The Agent maintains the full conversation history from drafting to execution, allowing for fluid but potentially less disciplined development.

## 🚀 2. Enhanced Pipeline
**Optimized for: Speed & Internal Tools.**
[View Workflow](Enhanced-pipeline.md)

### 🧩 The Enhanced "Double-Pass" Flow

*This workflow adds external architect planning and clean room execution.*

| Step | Action | Output | Note |
| --- | --- | --- | --- |
| **1. Requirements** | `/specify` (Interactive Chat) | `spec.md` (Draft) | You chat, it writes the doc. |
| **2. Analysis** | Human Check | `spec.md` (Reviewed) | Does it capture main features? |
| **3. Final Polish** | `/specify` (Re-process) | `spec.md` (Final Gold) | Re-process the entire logic tree. |
| **4. Architect** | External AI + Template | `implementation-plan.md` | Converts spec into atomic tasks. |
| **5. Clean Room** | DELETE code folders | Docs only | Remove hallucination baggage. |
| **6. Execution** | Copy-paste task payloads | Code (`src/*.ts`) | Execute atomic tasks one-by-one. |

The Enhanced Pipeline is a streamlined, rigorous process that forces the AI to "think twice" before planning. It introduces a **Refinement Loop** where the specification is generated, reviewed by a human, and then re-processed by Spec Kit to ensure structural integrity.

**Key Features:**
* **Double-Pass Spec:** Raw requirements are converted to a draft, checked by a human, and then fed back into Spec Kit to generate a "Final Gold" specification.
* **Clean Room Build:** The project folder is reset after planning to ensure no "hallucinated" artifacts remain from the drafting phase.
* **Architect Planning:** Uses an external AI to map the final spec into atomic, copy-pasteable payloads.

## 🛡️ 3. Zero Trust SDD Integration
**Optimized for: Complex Logic, High Reliability & "Zero Hallucination".**
[View Workflow](Zero-Trust-pipeline.md)

### 🧩 The Zero Trust "Adversarial" Flow

*This workflow adds adversarial audit and constraint injection before planning.*

| Step | Action | Output | Note |
| --- | --- | --- | --- |
| **1. Requirements** | `/specify` (Interactive Chat) | `spec.md` (Draft) | You chat, it writes the doc. |
| **2. Analysis** | Human Check | `spec.md` (Reviewed) | Does it capture main features? |
| **3. Audit** | ZT SDD Gem (External AI) | Non-Goals & Constraints | Red Team hunts for holes. |
| **4. Injection** | Human manually adds constraints | `spec.md` (Dirty + Complete) | You paste the "DO NOT" list. |
| **5. Final Polish** | `/specify` (Re-process) | `spec.md` (Final Gold) | Forces AI to acknowledge boundaries. |
| **6. Architect** | External AI + Template | `implementation-plan.md` | Converts hardened spec into tasks. |
| **7. Clean Room** | DELETE code folders | Docs only | Remove hallucination baggage. |
| **8. Execution** | Copy-paste task payloads | Code (`src/*.ts`) | Execute atomic tasks one-by-one. |

The Zero Trust pipeline integrates the **ZT SDD (Specification-Driven Development)** methodology into Spec Kit. It adds an **Adversarial Audit** step where an external "Red Team" AI specifically hunts for logical holes, missing constraints, and "Non-Goals."

**Key Features:**
* **Adversarial Audit:** An external ZT Gem analyzes the draft spec to generate strict "Non-Goals" and "Constraints."
* **Manual Injection:** Human manually injects these constraints into the draft, forcing the AI to acknowledge boundaries.
* **Strict Governance:** The final specification is explicitly "hardened" against scope creep and undefined behavior.
* **Includes all features of the Enhanced Pipeline.**

## ⚠️ The Difference (Why the Enhanced version is built)

The Standard Workflow has **Two Points of Failure** that your Enhanced Pipeline fixes:

1. **The "Blind" Plan:** In Standard, the internal AI writes the `plan.md` based on its own logic. If it decides to "build the UI before the Database," you are stuck with that bad plan.
* *Your Fix:* **External Architect** (Step 6) forces the "Skeleton-First" structure.
2. **The "Hallucination" Drift:** In Standard, if the `spec.md` is vague, the AI improvises during the `tasks` phase.
* *Your Fix:* **Clean Room & Atomic Payloads** (Step 8) force the AI to only look at *one specific instruction* at a time.

**Summary:**
* **Standard:** Fast, good for prototypes, risky for complexity.
* **Enhanced/ZT:** Strict, "Slow is Smooth, Smooth is Fast," reliability-focused.

## 🛡️ The "Zero Trust" Upgrade (Why ZT exists)

While the Enhanced Pipeline fixes structure and focus, it still leaves one critical gap that the **Zero Trust (ZT)** pipeline closes:

3. **The "Assumption" Gap:** Even with a perfect plan, AI models are trained to be "helpful." They often insert "standard features" that you didn't ask for (e.g., "I added a Sign Up page because all apps have one," even if you wanted an Invite-Only system).
    * *The Fix:* **Adversarial Audit** (Step 3). The ZT pipeline uses a specialized "Red Team" AI to hunt for missing **Non-Goals** and **Negative Constraints**. It explicitly injects a "DO NOT" list into the `spec.md`, forcing the building Agent to stop guessing.

**Summary Hierarchy:**
* **Standard:** Fast, good for prototypes, risky for complexity.
* **Enhanced:** Structured, "Skeleton-First," ensures the **Architecture** is correct.
* **Zero Trust:** Hardened, "Adversarial," ensures the **Behavior** is strictly bounded (No surprises).
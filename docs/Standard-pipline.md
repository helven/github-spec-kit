# ⚡ Standard Spec Kit Pipeline (SOP)
**Goal:** Rapid Prototyping & MVP Development.
**Tools:** Spec Kit (CLI) Only.
**Strategy:** Linear "Happy Path" (Draft ➡️ Plan ➡️ Build).

---

## 🏗️ Phase 1: Definition (The Draft)
*Goal: Define the project requirements.*

1.  **Step 1: Interactive Specification**
    * **Action:** Run `/specify` in Spec Kit.
    * **Input:** "I want to build a [Project Name]..."
    * **Process:** Answer the Agent's clarifying questions (Q&A Loop).
    * **Output:** `spec.md` (Native Draft).

2.  **Step 2: Human Review**
    * **Action:** Read `spec.md`.
    * **Check:** Does this generally cover what I want?
    * **Action:** If yes, proceed. If no, run `/specify` again to refine.

---

## 🗺️ Phase 2: Planning (Native Autonomy)
*Goal: Let the Agent decide how to build it.*

3.  **Step 3: Auto-Planning**
    * **Action:** Run `/plan` in Spec Kit.
    * **Context:** The Agent reads `spec.md` and your directory structure.
    * **Output:** * `plan.md` (The Agent's proposed strategy).
        * `tasks/` folder (Breakdown of individual task files).

4.  **Step 4: Plan Approval**
    * **Action:** Review `plan.md`.
    * **Check:** Does the order make sense? (e.g., Setup -> DB -> API -> UI).
    * **Action:** If yes, type "Proceed".

---

## ⚙️ Phase 3: Execution (The Build)
*Goal: Execute the tasks sequentially.*

5.  **Step 5: Task Execution**
    * **Action:** The Agent (or you) runs the tasks defined in `tasks/`.
    * **Command:** `/run` (or specific task execution commands depending on version).
    * **Process:** The Agent reads `tasks/task-01.md`, writes code, runs tests, and marks it complete.

6.  **Step 6: Completion**
    * **Action:** Verify the final output.
    * **Status:** Done.
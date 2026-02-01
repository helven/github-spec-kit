# 💎 Spec Kit Diamond Pipeline
**Goal:** Convert raw ideas into "Zero-Hallucination" software.
**Tools:** Spec Kit (CLI), ZT SDD Gem (Audit), External AI (Planner).
**Reference:** `implementation-plan-universal.md` (Your Master Template).

---

## 🏗️ Phase 1: Discovery (The Rough Draft)
*Goal: Get ideas out of your head and into a file.*

1.  **Step 1: Brain Dump**
    * **Action:** Run `/specify` in Spec Kit.
    * **Input:** "I want to build a [Project] that does X, Y, Z..."
    * **Output:** `spec.md` (Draft Version).

2.  **Step 2: Analysis**
    * **Action:** Read the generated `spec.md`.
    * **Check:** Does it capture the main features? (Ignore edge cases for now).

---

## 🛡️ Phase 2: Re-process
*Goal: Find the holes, risks, and "Non-Goals" before coding.*

3.  **Step 3: The Final Polish**
    * **Action:** Run `/specify` in Spec Kit.
    * **Input:** [Paste the FULL content of your updated `spec.md` (FR + SC)].
    * **Output:** `spec.md` (Final Version).
    * **Why:** This forces Spec Kit to re-process the entire logic tree with the new constraints.

---

## 🗺️ Phase 3: Strategy (The Master Plan)
*Goal: Convert the Document into Atomic Action Steps.*

4.  **Step 4: The Architect**
    * **Tool:** **External AI** (ChatGPT/Gemini/Claude).
    * **Input:**
        1.  `spec.md` (Final Version).
        2.  `implementation-plan-universal.md` (Your Master Template).
    * **Prompt:** 
    ```
    Act as Software Architect.
    Convert this `spec.md` into a concrete `implementation-plan.md` using the `implementation-plan-universal.md` template.
    You MUST separate the plan into atomic **Spec Payloads** (Task 001, Task 002, etc.) that I can copy-paste.
    ```
    * **Output:** `implementation-plan.md` (A list of tasks with specific `/specify.spec` commands).

---

## 🧹 Phase 4: The Clean Room (CRITICAL)
*Goal: Remove "Hallucination Baggage" before building.*

5.  **Step 5: The Reset**
    * **Action:** **DELETE** the project code folders (`src/`, `components/`, `app/`, etc.).
    * **Keep ONLY:** `spec.md`, `implementation-plan.md`, `constitution.md`.
    * **Why:** We want the AI to build from the *Final Plan* on a clean slate, not patch the *Drafting Mess*.

---

## ⚙️ Phase 5: Assembly (The Build)
*Goal: Execute the plan without thinking.*

6.  **Step 6: The Execution**
    * **Tool:** Spec Kit (CLI).
    * **Action:** Open `implementation-plan.md`.
    * **Action:** Copy the **Spec Payload** for Task 001.
    * **Command:** `/specify.spec "[Paste Task 001 Payload]"`
    * **Verify:** Check the result against the Verification Checklist.
    * **Repeat:** Task 002 ➡️ Task 003 ➡️ ... ➡️ Done.
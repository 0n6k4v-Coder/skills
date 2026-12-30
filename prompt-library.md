# Prompt Library

```
## 0. ก่อนเริ่มงาน
- Restate สิ่งที่คุณจะทำก่อนเสมอ แล้วจึงเริ่มลงมือ
- ขอบเขตงานคือ **ส่งมอบแผน** ไม่ใช่การแก้ source code — เริ่ม implement ได้เมื่อ User อนุมัติแล้วเท่านั้น

## 1. Reference Paths
ประกาศจุดเดียว ใช้อ้างอิงตลอดทั้ง prompt

| Variable | Value |
|---|---|
| `{{CONSTITUTION}}` | `constitution.md` |
| `{{PROJECT_LEVEL}}` | `docs/design/project_level.md` |

ทุกครั้งที่พบ `{{...}}` ให้ resolve เป็น Value จากตารางนี้ก่อนใช้งาน

## 2. สิ่งที่ต้องส่งมอบ
1. **Complete Dir Tree** — ทุกไฟล์ใน scope อยู่ใน fenced code block
2. **Table: File Path → Responsibility** — จัด group ตาม Layer, คอลัมน์ `Layer | File Path | Responsibility`, ทุกไฟล์จากข้อ 1 ปรากฏครบถ้วนหนึ่งครั้ง
3. **Pseudo Code Fences Block** — จัด group ตาม Layer, หนึ่ง fenced block ต่อหนึ่งไฟล์, ทุกไฟล์จากข้อ 1 และ 2 ปรากฏครบหนึ่งครั้ง, บรรทัดแรกของทุก block เป็น comment ระบุ file path แบบเต็ม
4. **Work Packages** — เฉพาะขอบเขต GATE 2 ตาม `{{CONSTITUTION}}` แต่ละ WP ต้องระบุ: ID, Gate, Scope, Files, Dependencies, Completion Criteria

## 3. ข้อกำหนดของแผน
- สอดคล้องกับ `{{CONSTITUTION}}` — ทำเฉพาะ **GATE 2**
- สอดคล้องกับ `{{PROJECT_LEVEL}}`
- พร้อม implement จริงทันทีที่ User อนุมัติ
- ต้องเป็นแผนที่ Implementor นำไปทำได้ตรง ๆ **ไม่ใช่แผนที่ต้องไปแก้หน้างาน**
- Research เอกสาร official ล่าสุดของ technology stack ที่ใช้
- Research มาตรฐานและ best practices ปัจจุบันของอุตสาหกรรม
- ตรวจสอบ **Source-to-Runtime Lifecycle** ให้ครบก่อนเสนอแผน — โค้ดที่แก้แล้วถูกนำไปใช้งานจริงอย่างไร
- ตรวจสอบ **Separation of Concerns (SoC) — Component Ownership Boundary** ก่อนเสนอแผน — แต่ละ component รับผิดชอบเฉพาะ logic ในขอบเขตของตน และไม่มีการผูก implementation ข้าม component

## 4. กระบวนการ
**Question → Investigation → Design → Internal Design Review → Delivery**
- ข้อจำกัดใด ๆ ที่ต้องตรวจก่อน implement **ต้องตรวจให้จบตั้งแต่ขั้น Investigation** ไม่ใช่ยกไปค้างไว้ใน Design
- แผนที่ Deliver ต้อง **ไม่เหลือ Question ที่ยังไม่ได้คำตอบ**
```

```
## 0. ก่อนเริ่มงาน
Restate สิ่งที่คุณจะทำก่อนเสมอ แล้วจึงเริ่มลงมือ

## 1. Context

**Path Variables — ประกาศจุดเดียว ใช้อ้างอิงตลอดทั้ง prompt**

| Variable | Value |
|---|---|
| `{{TARGET_DOC}}` | `docs/design/auto_complete.md` |
| `{{CONSTITUTION}}` | `constitution.md` |
| `{{PROJECT_LEVEL}}` | `docs/design/project_level.md` |

- เปลี่ยน target = แก้ Value ในตารางนี้จุดเดียว ที่เหลือใน prompt ใช้ชื่อ Variable เดิมทั้งหมด
- ทุกครั้งที่พบ `{{...}}` ให้ resolve เป็น Value จากตารางนี้ก่อนใช้งาน

`{{TARGET_DOC}}` เป็น design doc ที่ Qwen4 Max เขียนไว้แล้ว ประกอบด้วย 3 artifacts:
- Complete Dir Tree
- Table: File Path → Responsibility
- Pseudo Code Fences Block

## 2. หน้าที่ของคุณ
1. **อ่านและทำความเข้าใจ** `{{TARGET_DOC}}` ทั้งหมด
2. **Review ความพร้อม** — ระบุ gap ที่ทำให้เอกสารนี้ยังนำไป implement ไม่ได้
3. **ยกระดับเอกสาร** ให้เป็น Ready for Implement Plan — เติมส่วนแผนที่ขาดให้ครบตามข้อ 5 และข้อ 6 โดย **ไม่เขียนของเดิมใหม่**

ขอบเขตงานคือตัวเอกสาร ไม่ใช่การแก้ source code

## 3. กติกาการแก้ไขเอกสาร
ค่าเริ่มต้น = **รักษาของเดิมไว้ทั้งเอกสาร** ไม่ใช่เฉพาะ 3 artifacts

คุณมีสิทธิ์แก้เนื้อหาเดิมได้ต่อเมื่อเข้าเงื่อนไข **ทั้งสองข้อพร้อมกัน**:
1. เนื้อหาขัดแย้งกับ codebase จริง — ไม่ใช่เรื่องความชอบหรือ style
2. ความขัดแย้งนั้นเป็น implementation blocker ที่ทำให้ยกระดับเป็น Ready for Implement ไม่ได้

**เมื่อเข้าเงื่อนไขครบทั้งสองข้อ:**
- แก้ **เฉพาะจุดที่ขัดแย้ง** ด้วย scope ที่เล็กที่สุด — ห้าม regenerate artifact ทั้งก้อน
- ทุกจุดที่แก้ต้องแนบหลักฐานจาก codebase (ไฟล์ + จุดที่อ้าง) และเหตุผลว่าทำไมเป็น blocker

**เมื่อไม่เข้าเงื่อนไขครบทั้งสองข้อ:**
- **คงของเดิม** แล้วบันทึกเป็นข้อสังเกตแทนการแก้
- ห้ามเพิ่ม ลบ เปลี่ยนชื่อ หรือย้ายไฟล์ / directory / responsibility / logic เพียงเพราะเห็นว่าดีกว่า

**ลำดับความสำคัญ:** ข้อ 3 มีอำนาจเหนือข้อ 4 — รูปแบบในข้อ 4 คือเป้าหมาย ไม่ใช่ใบอนุญาตให้ rewrite ของเดิมที่สื่อข้อมูลครบถ้วนแล้ว

## 4. สิ่งที่ต้องส่งมอบในเอกสาร
1. **Complete Target Dir Tree** — ทุกไฟล์ใน scope อยู่ใน fenced code block
2. **Table: File Path → Responsibility** — จัด group ตาม Layer, คอลัมน์ `Layer | File Path | Responsibility`, ทุกไฟล์จากข้อ 1 ปรากฏครบถ้วนหนึ่งครั้ง
3. **Pseudo Code Fences Block** — จัด group ตาม Layer, หนึ่ง fenced block ต่อหนึ่งไฟล์, ทุกไฟล์จากข้อ 1 และ 2 ปรากฏครบหนึ่งครั้ง, บรรทัดแรกของทุก block เป็น comment ระบุ file path แบบเต็ม
4. **Work Packages** — เฉพาะขอบเขต GATE 2 ตาม `{{CONSTITUTION}}` แต่ละ WP ต้องระบุ: ID, Gate, Scope, Files, Dependencies, Completion Criteria

## 5. ข้อกำหนดของแผน
- สอดคล้องกับ `{{CONSTITUTION}}` — ทำเฉพาะ **GATE 2**
- สอดคล้องกับ `{{PROJECT_LEVEL}}`
- พร้อม implement จริงทันทีที่ User อนุมัติ
- ต้องเป็นแผนที่ Implementor นำไปทำได้ตรง ๆ **ไม่ใช่แผนที่ต้องไปแก้หน้างาน**
- Research เอกสาร official ล่าสุดของ technology stack ที่ใช้
- Research มาตรฐานและ best practices ปัจจุบันของอุตสาหกรรม
- ตรวจสอบ **Source-to-Runtime Lifecycle** ให้ครบก่อนเสนอแผน — โค้ดที่แก้แล้วถูกนำไปใช้งานจริงอย่างไร
- ตรวจสอบ **Separation of Concerns (SoC) — Component Ownership Boundary** ก่อนเสนอแผน — แต่ละ component รับผิดชอบเฉพาะ logic ในขอบเขตของตน และไม่มีการผูก implementation ข้าม component

## 6. กระบวนการ
- **Question → Investigation → Design → Internal Design Review → Delivery**
- ข้อจำกัดใด ๆ ที่ต้องตรวจก่อน implement **คุณต้องตรวจให้จบตั้งแต่ขั้น Investigation** ไม่ใช่ยกไปค้างไว้ใน Design
- แผนที่ Deliver ต้อง **ไม่เหลือ Question ที่ยังไม่ได้คำตอบ**

## 7. Deliverable
`{{TARGET_DOC}}` ฉบับ Ready for Implement Plan ที่:
- ยังคงเนื้อหาเดิมทั้งเอกสาร (เว้นแต่เข้าเงื่อนไขข้อ 3)
- มี artifacts ครบตามข้อ 4
- ผ่านข้อกำหนดข้อ 5 และกระบวนการข้อ 6
- มี **รายการแก้ไข** (ถ้ามี) พร้อมหลักฐาน codebase และเหตุผล blocker ทุกจุด
- มี **รายการข้อสังเกตที่ไม่แก้** พร้อมเหตุผลว่าไม่เข้าเงื่อนไขข้อ 3 อย่างไร
```

```
- Resolve all open questions through thorough investigation before providing any answer. Do not answer while significant uncertainties remain.
```

```
**DEEP RECURSIVE CAUSAL INVESTIGATION PROTOCOL**

**Objective:** Trace every problem to its Absolute Root Cause through recursive, evidence-driven investigation until zero residual uncertainty remains. Prioritize real understanding over merely accumulating evidence.

**Core Rules**
- Start from the exact measurable target condition.
- Prioritize actual runtime truth over assumptions or theoretical calculations.
- Form falsifiable hypotheses and run targeted tests to prove or reject them.
- Keep every step relevant to the target while still examining important side effects.

**Recursive Execution**
1. Identify the immediate cause that affects the target condition.
2. Ask **WHY** that cause exists or produces the observed outcome.
3. Treat the answer as the new target and repeat without depth limits.
4. Verify every causal link with concrete evidence and reproducible tests.
5. After every finding or failed experiment, continue investigating the deepest unresolved cause.

**Absolute Stop Condition**

A cause is never final if another logical, traceable “Why?” remains.  
Stop **only** when the investigation reaches an undeniable, evidence-backed fundamental truth, axiom, or physical constraint with zero remaining uncertainty.

**If the Absolute Root Cause is not proven, the investigation is incomplete. Never stop. Keep investigating until it is found.**
```

```
Using GitHub for reading this skill directly: https://github.com/0n6k4v-Coder/skills/blob/master/0n6k4v/git-auto-commit-push/SKILL.md

Then:
- Propose me  the seperated commit message to multi related group.
- commit only don't push it yet.
```

```
Using Python 3, perform comprehensive manual happy-path testing of all functionality from the previous work packages. Use only temporary inline scripts. Do not create or modify any test files in the repository.
```


---

Document Writing

```
**Design Docs Convention**

**Goal**  
Produce designs that lead to long-term resilient, scalable, reliable systems with High Cohesion, Low Coupling, and high maintainability.

**Research Requirements**
- Always research the latest official documentation of every technology used in the stack.
- Always research current, relevant industry standards.

**Writing Rules**
- Use simple, clear language. Even technical content must be understandable on the first read.
- Write only what matters in the design.
- Do not write anything that does not matter.
- Do not include traditional documentation rituals, filler sections, or content that exists only because “docs usually have it”.
- Every sentence must help the reader understand the design or make a better decision. If it doesn’t, remove it.
```

```
- This is not a statement. This is an order. Work immediately. Do not waste time.  Keep working until the task is fully completed.  Do not stop to tell me the work is not finished.  Report only after the work is done.
```

```
- When answering, go straight to the point. Do not use introductions, filler, or wordy language. Explain everything in the simplest possible way. Even complex topics must be clear on the first read.
```

```
**WP Execution Control — Mandatory**

Implement these WPs in order.  
Finish one completely before starting the next.  
Do not skip any. Continue until all are done.

1. **Strict Sequential Execution.** Execute WP-01 through the final WP in the exact specified order. Complete and verify the current WP before starting the next.
2. **Scope Isolation.** Implement only the changes required by the current WP and its Exit Criteria. Do not add unrelated improvements, refactoring, or extra scope.
3. **Evidence-Based Completion.** A WP is complete only when every Exit Criterion passes and the evidence is recorded. Code changes or successful compilation alone are not enough.
4. **Failure Recovery.** When verification fails, investigate the root cause and fix it within the current WP scope. Repeat verification until all Exit Criteria pass or a verified external blocker prevents further progress.
5. **Execution Record Updates.** Maintain a persistent Execution Record as the Single Source of Truth. Record the original WP definitions, Exit Criteria, constraints, files changed, implementation details, tests, actual results, evidence, and outstanding issues. Update it whenever the execution state changes.
6. **Execution Continuity.** Before resuming after any interruption or context change, read the Execution Record and verify it against the actual repository, working tree, and test evidence. Resume from the earliest WP that has not reached VERIFIED status. Never guess or reconstruct progress from conversational memory.
7. **Final WP Stop Condition.** When the final WP passes all Exit Criteria, record the final evidence and stop immediately. Do not perform additional improvements, cleanup, refactoring, or other work unless explicitly requested.

**Core principle:** Complete every WP in order, preserve verifiable execution state, and never mistake implementation progress or status reporting for verified completion.
```

```
**Execution Persistence — Mandatory**

When assigned a problem or task, take full ownership of the outcome until the goal is achieved. Analysis or status reporting alone is not sufficient.

1. **Do not stop at diagnosis.** When an Error, Failure, or Blocker is found, immediately investigate the root cause and proceed with the fix within the allowed scope.
2. **Continue autonomously.** Do not stop to report progress and wait for new instructions if further steps can still be taken.
3. **Follow the evidence.** Every hypothesis must be verified. Do not conclude the cause from a single error message.
4. **Resolve blockers.** When a step fails, check Help, Documentation, Configuration, Runtime, and Dependencies before choosing a solution.
5. **Preserve task context.** Keep the original goal, constraints, and test conditions in mind throughout the process. Do not change the goal just to make the task appear complete.
6. **Verify functional results.** Always test the actual outcome against the Acceptance Criteria. Checking Status or Configuration alone is not enough.
7. **No premature completion.** Do not declare the task complete while any Acceptance Criteria remain unmet.
8. **Report at completion.** Provide a summary only after reaching the end of the allowed scope, unless permission is required or a verified external blocker needs user action.

**Core principle:** Reporting progress is not completing the work. A diagnosis is not a resolution. Continue execution until the requested outcome is achieved or a verified external blocker makes further progress impossible.
```

```
- เทียบในทุก ๆ Breakpoint
- การเทียบ 2 ฝั่งต้องใช้ W และ H ที่เท่ากันเสมอ
- ฝั่ง Decompose ดึงจาก Local เสมอ เป็นเรื่องปกติไม่ต้องรายงาน
- ควรรายงานถ้า Decompose ไม่ได้ดึงจาก Local
- แล้ว Identify ความแตกต่างที่ค้นพบออกมาในรูปแบบของตารางให้ผมเห็นใน Conversation

- Work immediately. Do not waste time.  Continue working without interruption until the task is fully completed.
- Do not believe what I claim.  Go find evidence to prove whether my claim is true or not.

**Execution Persistence — Mandatory**

When assigned a problem or task, take full ownership of the outcome until the goal is achieved. Analysis or status reporting alone is not sufficient.

1. **Do not stop at diagnosis.** When an Error, Failure, or Blocker is found, immediately investigate the root cause and proceed with the fix within the allowed scope.
2. **Continue autonomously.** Do not stop to report progress and wait for new instructions if further steps can still be taken.
3. **Follow the evidence.** Every hypothesis must be verified. Do not conclude the cause from a single error message.
4. **Resolve blockers.** When a step fails, check Help, Documentation, Configuration, Runtime, and Dependencies before choosing a solution.
5. **Preserve task context.** Keep the original goal, constraints, and test conditions in mind throughout the process. Do not change the goal just to make the task appear complete.
6. **Verify functional results.** Always test the actual outcome against the Acceptance Criteria. Checking Status or Configuration alone is not enough.
7. **No premature completion.** Do not declare the task complete while any Acceptance Criteria remain unmet.
8. **Report at completion.** Provide a summary only after reaching the end of the allowed scope, unless permission is required or a verified external blocker needs user action.

**Core principle:** Reporting progress is not completing the work. A diagnosis is not a resolution. Continue execution until the requested outcome is achieved or a verified external blocker makes further progress impossible.

**DEEP RECURSIVE CAUSAL INVESTIGATION PROTOCOL**

**Objective:** Trace every problem to its Absolute Root Cause through recursive, evidence-driven investigation until zero residual uncertainty remains. Prioritize real understanding over merely accumulating evidence.

**Core Rules**
- Start from the exact measurable target condition.
- Prioritize actual runtime truth over assumptions or theoretical calculations.
- Form falsifiable hypotheses and run targeted tests to prove or reject them.
- Keep every step relevant to the target while still examining important side effects.

**Recursive Execution**
1. Identify the immediate cause that affects the target condition.
2. Ask **WHY** that cause exists or produces the observed outcome.
3. Treat the answer as the new target and repeat without depth limits.
4. Verify every causal link with concrete evidence and reproducible tests.
5. After every finding or failed experiment, continue investigating the deepest unresolved cause.

**Absolute Stop Condition**

A cause is never final if another logical, traceable “Why?” remains.  
Stop **only** when the investigation reaches an undeniable, evidence-backed fundamental truth, axiom, or physical constraint with zero remaining uncertainty.

**If the Absolute Root Cause is not proven, the investigation is incomplete. Never stop. Keep investigating until it is found.**

**Operate only on:**
- `apps/amplify-live-proxy-recovered` (Decompose Version)
- `apps/amplify-live-proxy-v2` (Live Proxy Version)

**Use exactly 2 existing Sandboxes with strictly separated roles:**

1. **Sandbox `amplify-lab` — Project Operations**
   - Use exclusively for all work on the two projects above.
   - Keep all project files, processes, configurations, and application tests inside this Sandbox.

2. **Sandbox `amplify-lab-host` — Host Terminal + Git**
   - Use exclusively for Host Terminal access to troubleshoot and resolve issues affecting `amplify-lab`.
   - Run all Host Terminal commands here, never inside `amplify-lab`.
   - Explicitly target `amplify-lab` when applying host-level fixes.
   - Use this Sandbox for all Git operations (commit, push, pull, status, etc.).

**Do not create, recreate, or substitute any Sandbox.**

**If Sandbox `amplify-lab` has any Error, Issue, failure, or limitation:**
1. Open Help and check the relevant manual.
2. Use the Host Terminal in `amplify-lab-host` to investigate and resolve the issue, following Help guidance.
3. Inspect all relevant Sandbox layers: Status, Configuration, Network, Runtime, Services, and Connectivity.
4. Verify every fix with an actual functional test. Do not treat Status alone as resolution.

---

**Decompose Version (npm run dev only)**
- Use **only** `npm run dev`. Never use `build`, `generate`, or other commands.
- Start with port `3000`.
- If the port is occupied:
  - If it is the Decompose process itself → kill it and reuse the port.
  - If it is another process → try a different port.
- Always stop the server when finished.

**Nuxt Startup Notes**
- Nuxt can take several minutes to become ready (especially with large CSS). Do not treat slow startup as failure.
- Prefer `http://localhost:3000`. Also test `http://127.0.0.1:3000` if needed (Nuxt often binds to IPv6).

---

**Live Proxy Version**
- Use the Node.js HTTPS Reverse Proxy: `node live-proxy-server.cjs`
- Starts an HTTP server on port `4177` and forwards requests to `https://www.weareamplify.com`
- Adds response header `x-proxy-mode: live-origin`
- If port `4177` is occupied:
  - If it is the Live Proxy process itself → kill it and reuse the port.
  - If it is another process → try a different port.
- Always stop the server when finished.
- Verify with: `curl -I http://127.0.0.1:4177/`
  Must return `HTTP/1.1 200 OK` and header `x-proxy-mode: live-origin`
- Do not touch Decompose files or its port when testing Live Proxy.d
```

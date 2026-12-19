<!--
---
yaml_schema_version: "2.2"
document_version: "1.0"
document_last_updated_date: "2026-12-18"
document_last_updated_time: "19:12:00 CST"
document_monotonicity: "REQUIRED"
routing_clearance: "PUBLIC - STUDENT FACING"
canvas_target_slug: "/courses/{{CANVAS_COURSE_ID}}/pages/syllabus"
---

Template Note (Skinning & Instantiation Guide):
This file is the canonical dehydrated template for KDD Lab course syllabi
(`admin/syllabus/syllabus_template.md` in `course-architecture-base`).

1. Instantiation Target:
   - Copy to `admin/syllabus/01_course_syllabus.md` in the target course repo.
   - Mirror to `admin/syllabus/01_course_syllabus.html` and Canvas page
     `/courses/{{CANVAS_COURSE_ID}}/pages/syllabus` (edit Markdown first, then
     regenerate HTML so GitHub remains the SSOT).
   - Keep the matching row in `admin/syllabus/README.md` synchronized.

2. Placeholder & Optional-Block Conventions:
   - Replace every `{{UPPER_SNAKE_CASE}}` token with course-specific values.
   - Remove or adapt subsections tagged `[OPTIONAL: ...]` when not applicable
     (e.g., single-level courses without UG/Grad split, courses without a GTA,
     or courses without dual-track mandates / human-annotation attestations).
   - Reconcile dates, point totals, and official-channel notices against the
     official CourseDog / registrar syllabus before publishing.
   - Remove this Template Note (keeping only the YAML block inside the HTML
     comment) before mirroring to Canvas.

3. Generic Templatized Link Formats (Relative GFM):
   - Sibling syllabus documents (`admin/syllabus/`):
     `./02_course_schedule.md`, `./03_environment_runbook.md`,
     `./04_term_project_guidelines.md`, `./05_term_project_taxonomy.md`,
     `./06_term_project_sourcing_guide.md`, `./07_term_project_evaluation.md`,
     `./08_term_project_grading_rubric.md`
   - Course policies directory: `../policies/{{AI_POLICY_FILE}}`
   - Reading materials index: `../../reading_materials/README.md`
   - Assignments / proposal link: `../../assignments/{{SUBDIR}}/{{PROPOSAL_FILE}}`
   - Curriculum navigation indices:
     `../../phases/README.md`, `../../modules/README.md`, `../../lectures/README.md`
   - Set `{{COURSE_ICON}}` to match this course's icon in the Active Course
     Repositories bar below.
   - Keep links synced with `sync_architecture_template.yml` and ensure no links
     point outside approved public course repos, open-access readings, or live
     Canvas pages.
-->

<div align="center">
 <strong>🏫 Active Course Repositories:</strong> &nbsp;
 🏗️ <a href="https://github.com/kddresearch/course-architecture-base">Architecture Base</a> &nbsp;|&nbsp;
 🤖 CIS 530/730 &nbsp;|&nbsp;
 📊 <a href="https://github.com/kddresearch/cis531-731-2026_fall">CIS 531/731</a> &nbsp;|&nbsp;
 📈 CIS 732 &nbsp;|&nbsp;
 🎨 <a href="https://github.com/kddresearch/cis536-736-2026_fall">CIS 536/736</a> &nbsp;|&nbsp;
 👁️ CIS 798 X &nbsp;|&nbsp;
 🧠 CIS 830
</div>

<div align="center">
 <h1>{{COURSE_ICON}} {{COURSE_NUMBER_HEADER}} — {{COURSE_TITLE}}</h1>
 <p>
 <strong>Semester:</strong> {{SEMESTER}} | <strong>Institution:</strong> {{INSTITUTION}}<br>
 <strong>Document:</strong> <code>admin/syllabus/01_course_syllabus.md</code> | <strong>Canvas LMS:</strong> <a href="https://k-state.instructure.com/courses/{{CANVAS_COURSE_ID}}">Course Portal</a>
 </p>
</div>

<hr>

## 🔗 Quick Navigation

* 📦 **[Modules Overview](https://k-state.instructure.com/courses/{{CANVAS_COURSE_ID}}/pages/modules)** | 📚 **[Lectures & Readings](https://k-state.instructure.com/courses/{{CANVAS_COURSE_ID}}/pages/lectures)** | 📝 **[Assignments Index](https://k-state.instructure.com/courses/{{CANVAS_COURSE_ID}}/pages/assignments)** | 📖 **[Course References](https://k-state.instructure.com/courses/{{CANVAS_COURSE_ID}}/pages/course-references)**
* 📹 **[Microsoft Teams Channel]({{TEAMS_CHANNEL_URL}})** | 🐙 **[Course GitHub Repository](https://github.com/kddresearch/{{REPO_NAME}})** | 🌐 **[Instructor Site]({{INSTRUCTOR_SITE_URL}})**

---

## 📍 Course Logistics & Office Hours

| Logistics Field | Details |
| :--- | :--- |
| **📍 Classroom Venue** | {{CLASSROOM_LOCATION}} & {{MODALITY_AND_DISTANCE_SECTION}} |
| **⏰ Class Meeting Time** | {{MEETING_TIME}} {{MEETING_DAYS}} {{TIMEZONE_LABEL}} |
| **👨🏻‍🏫 Instructor** | **{{INSTRUCTOR_NAME}}** ([`{{INSTRUCTOR_EMAIL}}`](mailto:{{INSTRUCTOR_EMAIL}})) |
| **🏢 Instructor Office** | {{INSTRUCTOR_OFFICE_LOCATION}} |
| **📞 Instructor Phone** | [{{INSTRUCTOR_PHONE_DISPLAY}}](tel:{{INSTRUCTOR_PHONE_E164}}) |
| **🕒 Instructor Office Hours** | {{OFFICE_HOURS_MODALITY}}:<br>• **Scheduled:** {{OFFICE_HOURS_SCHEDULE}}<br>• **By Appointment:** [**{{BOOKING_LABEL_1}}**]({{BOOKING_URL_1}}) or [**{{BOOKING_LABEL_2}}**]({{BOOKING_URL_2}}) |
| **🧑🏽‍💻 Graduate Teaching Assistant** | **[OPTIONAL — remove row if none]** **{{GTA_NAME}}** ([`{{GTA_EMAIL}}`](mailto:{{GTA_EMAIL}}))<br>• *GTA Office Hours:* {{GTA_OFFICE_HOURS_LOCATION_AND_TIME}} |

---

## 📖 Course Overview & {{SEMESTER}} {{ARCHITECTURAL_PIVOT_TITLE}}

{{COURSE_OVERVIEW_PARAGRAPH}} Structured around {{PEDAGOGICAL_FRAMEWORK_OR_SPINE}}, the curriculum progresses from {{FOUNDATIONAL_TOPICS_AND_STACK}} to {{ADVANCED_TOPICS_AND_DEPLOYMENT}}.

### ⚠️ [OPTIONAL: {{SEMESTER}} {{TRACK_OR_TOPIC_MANDATE_TITLE}}]
{{MANDATE_RATIONALE_AND_PROHIBITED_LEGACY_TOPICS}} Every team commits at the proposal stage ([**{{PROPOSAL_ASSIGNMENT_ID}}**](../../assignments/{{PROPOSAL_SUBDIR}}/{{PROPOSAL_FILE}})) to one of the following approved tracks converging at {{CONVERGENCE_MODULE}}:

1. **{{TRACK_1_ICON}} Track 1 — {{TRACK_1_TITLE}}:** {{TRACK_1_SCOPE_AND_KEY_TECHNOLOGIES}}
2. **{{TRACK_2_ICON}} Track 2 — {{TRACK_2_TITLE}}:** {{TRACK_2_SCOPE_AND_KEY_TECHNOLOGIES}}

### Prerequisites
* **Programming & Computer Science:** {{CS_PREREQUISITE_DETAILS}} (**{{CS_PREREQ_COURSES}}** or equivalent).
* **Mathematics & Statistics:** {{MATH_STAT_PREREQUISITE_DETAILS}} (**{{MATH_STAT_PREREQ_COURSES}}** or equivalent).
* **System / Compute Requirements:** {{ENVIRONMENT_AND_CONTAINER_REQUIREMENTS}} **{{GPU_OR_HARDWARE_BASELINE_POLICY}}**

---

## 📚 Open-Access Textbooks & Reference Materials

This course adheres to a **{{TEXTBOOK_ACCESS_POLICY}}** (for example, 100% Open-Access / Free-to-Read Mandate—no paid textbooks or required personal API subscriptions). All required theoretical texts ("Why") and practical systems manuals ("How") are indexed in [**Course References**](../../reading_materials/README.md):

* **{{TEXT_CATEGORY_1_LABEL}}:** {{AUTHOR_1}} ({{YEAR_1}}). [*{{TITLE_1}}*]({{URL_1}}). {{PUBLISHER_OR_SOURCE_1}} ({{CHAPTERS_1}}).
* **{{TEXT_CATEGORY_2_LABEL}}:** {{AUTHOR_2}} ({{YEAR_2}}). [*{{TITLE_2}}*]({{URL_2}}). {{PUBLISHER_OR_SOURCE_2}} ({{CHAPTERS_2}}).
* **{{TEXT_CATEGORY_3_LABEL}}:**
  * {{AUTHOR_3A}}. [*{{TITLE_3A}}*]({{URL_3A}}).
  * {{AUTHOR_3B}} ({{YEAR_3B}}). [*{{TITLE_3B}}*]({{URL_3B}}).
* **{{TEXT_CATEGORY_4_LABEL}}:**
  * {{AUTHOR_4A}}. [*{{TITLE_4A}}*]({{URL_4A}}) ({{CHAPTERS_4A}}).
  * {{AUTHOR_4B}}. [*{{TITLE_4B}}*]({{URL_4B}}) ({{CHAPTERS_4B}}).

---

## 💯 Course Grading Breakdown (`{{UNDERGRAD_OR_LEVEL_A}}` vs. `{{GRAD_OR_LEVEL_B}}`)

{{ASSIGNMENT_NORMALIZATION_RULE}} Review the grading distribution and section-specific technical expectations corresponding to your enrollment (**{{UNDERGRAD_OR_LEVEL_A}}** vs. **{{GRAD_OR_LEVEL_B}}**; omit dual-level framing for single-level courses):

| Component | Weight (%) | Points ({{TOTAL_POINTS}}-pt Scale) | Drop / Milestone Rule |
| :--- | :---: | :---: | :--- |
| **Regular Assignments ({{REGULAR_TOTAL_COUNT}} Total: {{REGULAR_ASSIGNMENTS_LIST}})** | **{{REGULAR_WEIGHT}}%** | **{{REGULAR_POINTS}} pts** | **Highest {{REGULAR_COUNTED}} of {{REGULAR_TOTAL_COUNT}} count** (@ {{REGULAR_POINTS_EACH}} pts each); **lowest {{REGULAR_DROPPED}} score(s) dropped automatically.** |
| **Mandatory Term Project Milestones ({{MILESTONE_COUNT}} Total: {{MILESTONES_LIST}})** | **{{MILESTONE_WEIGHT}}%** | **{{MILESTONE_POINTS}} pts** | **{{MILESTONE_COUNT}} Mandatory Milestones** (@ {{MILESTONE_POINTS_EACH}} pts each); **cannot be dropped.** |
| **Term Project Execution, Codebase Verification (`{{VERIFY_CMD}}`), & Final Report / Presentation** | **{{PROJECT_WEIGHT}}%** | **{{PROJECT_POINTS}} pts** | Evaluated per [Term Project Evaluation Guide](./07_term_project_evaluation.md) and [Term Project Grading Rubric](./08_term_project_grading_rubric.md). |
| **Exams & Quizzes ({{EXAM_QUIZ_SUMMARY}})** | **{{EXAM_WEIGHT}}%** | **{{EXAM_POINTS}} pts** | {{EXAM_WINDOW_AND_DUE_DATE}}. |
| **Class Participation & Peer Review ({{PARTICIPATION_SUMMARY}})** | **{{PARTICIPATION_WEIGHT}}%** | **{{PARTICIPATION_POINTS}} pts** | {{PARTICIPATION_DETAILS}}. |
| **TOTAL** | **100%** | **{{TOTAL_POINTS}} pts** | Standard Letter Thresholds: **A** ($\ge {{A_THRESHOLD}}\%$), **B** ($\ge {{B_THRESHOLD}}\%$), **C** ($\ge {{C_THRESHOLD}}\%$), **D** ($\ge {{D_THRESHOLD}}\%$). |

### 🎓 [OPTIONAL: Section-Specific Differentiation (`{{UNDERGRAD_OR_LEVEL_A}}` vs. `{{GRAD_OR_LEVEL_B}}`)]
Undergraduate (**{{UNDERGRAD_OR_LEVEL_A}}**) and graduate (**{{GRAD_OR_LEVEL_B}}**) students share the core lecture sequence and baseline environment, and are differentiated across the following dimensions (evaluated manually or automatically):
1. **{{DIFF_DIM_1_TITLE}} ({{DIFF_DIM_1_ASSIGNMENTS}}):** `{{UNDERGRAD_OR_LEVEL_A}}` — {{DIFF_DIM_1_LEVEL_A}}; `{{GRAD_OR_LEVEL_B}}` — {{DIFF_DIM_1_LEVEL_B}}.
2. **{{DIFF_DIM_2_TITLE}} ({{DIFF_DIM_2_ASSIGNMENTS}}):** `{{UNDERGRAD_OR_LEVEL_A}}` — {{DIFF_DIM_2_LEVEL_A}}; `{{GRAD_OR_LEVEL_B}}` — {{DIFF_DIM_2_LEVEL_B}}.
3. **{{DIFF_DIM_3_TITLE}} ({{DIFF_DIM_3_ASSIGNMENTS}}):** `{{UNDERGRAD_OR_LEVEL_A}}` — {{DIFF_DIM_3_LEVEL_A}}; `{{GRAD_OR_LEVEL_B}}` — {{DIFF_DIM_3_LEVEL_B}}.
4. **{{DIFF_DIM_4_TITLE}} ({{DIFF_DIM_4_ASSIGNMENTS}}):** `{{UNDERGRAD_OR_LEVEL_A}}` — {{DIFF_DIM_4_LEVEL_A}}; `{{GRAD_OR_LEVEL_B}}` — {{DIFF_DIM_4_LEVEL_B}}.

---

## ⚠️ Late Work, Schedule Guarantees & {{RESOURCE_FALLBACK_POLICY_TITLE}}

* **Official Communication Channels:** Official deadlines, exam windows, and policy changes are issued **in writing** via {{OFFICIAL_CHANNELS_LIST}} (e.g., official CourseDog syllabus, Canvas Announcements/Assignments, and this course GitHub repository). Unrecorded or recorded verbal remarks do not override written syllabus or announcement dates.
* **Schedule Lead-Time & Gap Guarantees:** Every regular assignment is guaranteed at least a **{{MIN_LEAD_TIME_DAYS}}-calendar-day lead time** from release to due date and at least a **{{MIN_DUE_DATE_GAP_DAYS}}-calendar-day gap** between due dates (unless an explicit class-wide extension is announced in writing).
* **Late Work Policy:** Late submissions are **not accepted** (0 points) unless supported by a documented, approved {{ACCOMMODATION_OR_SUPPORT_OFFICE}} exception (e.g., Office of Student Support and Accountability [OSSA]). The automatic drop of the **lowest {{REGULAR_DROPPED}} of {{REGULAR_TOTAL_COUNT}} regular assignments** is intended to absorb routine personal or technical friction without ad-hoc extensions.
* **Mandatory Milestones Cannot Be Dropped:** {{MANDATORY_MILESTONE_IDS}} are excluded from the drop policy.
* **[OPTIONAL] Resource / API Quota Exhaustion & Local Fallback:** {{QUOTA_LIMIT_AND_FALLBACK_RULE}} Exhausting an external quota does not automatically grant a deadline extension; pipelines must fall back to {{LOCAL_FALLBACK_BASELINE}}.

---

## 🛡️ Academic Honesty & Generative AI Kit Policy

{{HONOR_SYSTEM_STATEMENT}} ([`k-state.edu/honor`](http://www.k-state.edu/honor) for Kansas State University offerings).

### 🤖 Course Generative AI Policy ([{{AI_POLICY_TITLE}}](../policies/{{AI_POLICY_FILE}}))
{{GENAI_USAGE_FRAMING}} Use of generative AI tools is subject to the following rules:
1. **Mandatory Verification Log ({{GENAI_LOG_WEIGHT}} of {{GENAI_LOG_SCOPE}}):** Every submission must include {{GENAI_LOG_FILENAME}} (exported interaction log) or an explicit written statement `"No GenAI Used"`.
2. **Prohibition on Unverified Boilerplate & Fabricated Citations:** Submitting hallucinated citations, fabricated experimental metrics, or unverified full-file overwrites violates academic integrity and fails verification.
3. **[OPTIONAL] Human Gold-Standard Attestation (`{{ATTESTATION_ASSIGNMENTS}}`):** {{HUMAN_ANNOTATION_AND_ATTESTATION_RULE}} (signed `{{ATTESTATION_FILENAME}}`).

<br>
<hr>
<p align="center">
 <i>Maintained by the <a href="https://github.com/kddresearch">Knowledge Discovery in Databases (KDD) Lab</a> at {{INSTITUTION}}.</i>
</p>

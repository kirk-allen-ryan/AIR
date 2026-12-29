🌟 AIR: Always Inspection Ready

Project Focus:

  Enterprise Asset Management (EAM), Clinical Compliance, and Operational Quality Assurance (QA/QI) Automation System.

Purpose:

  Developed as a comprehensive Claris/FileMaker application to operationalize and automate hospital operations, compliance, and quality control, applying EMR-level security and scheduling features to equipment, personnel, and documentation.

🎯 Key Design & Architectural Highlights

Role-Based Permissions & Security:

  Users are categorized by Specialty, which dictates granular, role-based permissions. User assignment to Departments is managed via unique Keys that define permission levels per assignment, ensuring strict data access control.

Flexible Resource Scheduling:

  Resources (e.g., instruments, equipment) are joined to multiple departments via a Link entity. This prevents scheduling conflicts and allows Tasks (like PMs or calibrations) to be scheduled independently by specialty without impacting other user groups.

Procedural Dependency Modeling:

  A central Procedure hub defines either required documentation or services (like a lab test). The join of Procedure to a Resource is defined as a Method, allowing tasks to be assigned to a specific Method. This structure enables method statuses to flow back to both resources and procedures, ensuring audit trails and compliance tracking.

Data Model Proof:

  The relational structure and data flows are documented in the **[AIR Gold Copy](https://kirk-allen-ryan.github.io/AIR/AIR.GC_ddr/AIR.GC_n.html)** included in this repository.

System Demo:

  See the multi-user scheduling, permission structure, and automated task assignments in action. Watch the Full System Demo Video on YouTube

  # AIR | Always Inspection Ready

**How do you find a record that doesn't exist?**

I could pull a binder off a laboratory shelf and show an inspector what we'd done. The harder question was the one I needed answered on an ordinary Tuesday morning. What should we have done by now, and who needs to know?

I built AIR in Claris FileMaker to let someone coming on shift follow a trail of lights from the department dashboard to the work that needed them.

![Method Manager for a manual Mono assay. Three scheduled tasks have red clocks. Review Proficiency Results also has a red review indicator.](assets/method-manager.png)

*This is the screen I wanted you to see. Ten tasks belong to this method. I've opened the three scheduled ones.*

Suppose you're the supervisor. The clock and the document at the top are both red. All three tasks are overdue. Only **Review Proficiency Results** also has a red light under the document with the checkmark. If you're here to catch up on reviews, you know which row to open.

**Project status — Independent prototype and engineering retrospective.** I built AIR on evenings and weekends while working in healthcare. It never went into institutional production. This walkthrough draws on several surviving development copies. No single copy I've recovered runs the whole workflow end to end.

[Follow a failed check](#what-turned-the-light-green) · [See a help request](#somebody-needs-help) · [Explore the design](#who-owns-the-work) · [Read the limitations](#where-the-build-stops)

## Why couldn't my analyzer have a medical record?

I'd sat through laboratory inspections in a crowded conference room full of people and binders. My dream was to hand the visiting team a stack of iPads, introduce them to colleagues who knew the department and let them follow the evidence wherever it led.

We already knew how to follow a patient's history. An analyzer had a history, too. Somebody maintained it, checked its performance, investigated problems and signed off on the work.

For a while I entertained the idea of making the equipment patients, putting maintenance procedures on the laboratory test menu and recording the work as results. Then I thought about all the other systems counting patients and dropping charges. I borrowed the parts of the medical record I liked and gave the equipment a system of its own.

## What turned the light green?

Years later, I opened an early demonstration build and deliberately failed a daily startup check. The analyzer was VISTA-1. The configured acceptance interval in this example was 20–50.

| Time | What I did | What AIR showed |
|---|---|---|
| 6:53 PM | Entered 1,000 | AIR flagged the result. The Chemistry dashboard showed an exception beside VISTA-1. |
| 6:55 PM | Wrote “I fixed the damn thing” in the exception journal | My comment acquired a timestamp. The exception stayed red. |
| 7:02 PM | Entered 40 | The repeat showed green. The original result stayed red. Both records still awaited review. |

I could tell AIR I'd fixed the problem. **To get a green result, I had to show it.**

The next person could open the journal from the failed observation, read the exchange, then close the window and see the repeat alongside it. The separate review light made it clear that a supervisor still had work to do.

## Somebody needs help

The fourth symbol on the task list is a question mark. That one was for the person doing the work.

A technologist could ask a question right on the task. AIR timestamped the request and lit a red question mark. The signal carried up through the method and resource to the department. A colleague with an eligible departmental assignment could follow it back down and reply.

| Waiting for an answer | Answered and still visible |
|---|---|
| ![External POS QC has a red help light beside a red review light. The method banner shows a red question mark.](assets/help-requested.png) | ![After a reply, the task and method help indicators turn blue. The review light stays red.](assets/help-answered.png) |

[See the help indicator at the resource level](assets/resource-help.png)

I left the blue light on deliberately. The person who asked the question might not be the only person who needed the answer. Somebody had to clear it.

I gave an unanswered question the same visibility as expired materials or overdue maintenance. If somebody cared enough to put a question on the record, the rest of us owed them an answer.

There's no “I” in “team,” but there are two in “deficiency.”

*Recovery note.* I reproduced the request, reply and color change. The script intended to transfer the exchange into historical records references a missing function in this copy. I couldn't verify that the conversation survives clearing the dialog.

## Who owns the work?

Take a freezer in Chemistry. Chemistry keeps an eye on the temperature. Biomedical Engineering has its own maintenance schedule. One freezer, two departments, two sets of obligations. A missed service visit belonged in the queue of the people responsible for it.

I kept two relationships separate throughout the design.

| Relationship | What it established |
|---|---|
| **Link** — Department × Resource | Which departments share an asset and maintain their own schedules and records for it |
| **Key** — Account × Department | What a particular person can perform and oversee while working in that department |

A **Method** paired a Resource with a Procedure. It gave me a place to define the tasks associated with doing that procedure on that resource. Each time someone performed a task, the resulting **Record** captured an occurrence. The task could come due again while yesterday's result was still waiting for review.

[Explore the entity relationship diagram (PDF)](AIR_GoldCopy_ERD.pdf)

### Keeping the pathologist out of the trash cans

A pathologist might have oversight of the entire laboratory. I didn't need to tell him the trash cans were full.

That's why the task editor has a **maximum** as well as a minimum on each permission range. Production and oversight each have their own bounds. I could keep a routine task out of someone's queue even when they held considerable authority. A person floating to another department could have a different Key there.

<details>
<summary><strong>Inside the task editor — External Positive QC</strong></summary>

![Task definition showing qualitative responses, a 30-day review interval, independent permission ranges and an alternative message.](assets/task-definition.png)

This control was performed as needed and had a 30-day review interval. Production levels 1–4 and oversight levels 1–2 were eligible. Frequency, review and authority were separate decisions.

The designer supplied two labels for a qualitative result. AIR interpreted one as *Acceptable* and the other as *Alternative*. Here, Positive was acceptable. The labels could be reversed for a negative control. The designer could also write the message associated with either outcome.

I temporarily hid a display mask to inspect this definition in a partially disconnected build. The screenshot documents the configuration available to the designer. I couldn't verify every downstream action.

</details>

### When one person's work counts for everybody

A **Profile** gathered tasks from different resources. I remember building two ways to use one. These are design examples from memory, beyond what I could replay in the surviving demos.

**Batch.** Brian makes the rounds and empties every trash can in the lab. As he records the work through his Profile, the original tasks are satisfied. Nobody needs to enter the work again at each resource.

**Assign.** Brian and Susan both need to acknowledge a memo. Susan's response can satisfy the shared task while Brian's personal obligation remains open.

That brings me back to the missing record. Assigning the Profile created an empty record against the recipient's Key. Now there was something to find, count and display **before anyone had done the work**.

## Building for the next person

I'd inherited clinical systems where figuring out what a variable meant could be the hardest part of the job. Sometimes the investigation began at a root prompt. With an audience.

I expected to forget my own reasoning eventually. I put a [numbered data dictionary](assets/glossary.png) inside AIR so it would travel with every copy. I even created field definitions whose only job was to divide the screen into readable sections.

<details>
<summary><strong>One example — how a 15-step script could reorder different lists</strong></summary>

Glossary entry 19 defines <code>D_NO</code> as the display number used for sorting and reordering. Entry 38 defines <code>ALRN</code> as the display number of the selected record in the master list.

The custom function <code>sf_ALRN</code> supplied a field name for a write.

```text
gltn & "::ALRN"
```

<code>gltn</code> wrapped FileMaker's <code>Get ( LayoutTableName )</code>. The current layout supplied the table occurrence. My naming convention supplied the field.

![FileMaker script DRY.002 Library_Reorder swapping display numbers, calling the sort script and restoring focus.](assets/reorder.png)

The same script could swap two display numbers, call a shared sort routine and keep the selection on the record being moved. Each participating layout had to supply the expected fields and named objects.

The price of that reuse became clear during this walkthrough. A missing custom function could break a script several steps away. The glossary helped me recover intent. It couldn't tell me everything a change would break.

</details>

Years later, I had to look up entry 38 to explain my own script. I'd finally met the guy I wrote it for.

## Where the build stops

The early laboratory demo preserved working pieces of scheduling, exception handling, journaling and batch review. Later copies took on multiple sites, configurable Specialties and more elaborate permissions. I disconnected parts of the operational workflow during that redesign. The architecture diagram and screenshots span different stages of development.

| What I recovered | What remains unresolved |
|---|---|
| A department definition retained its identity across revisions. Each activation recorded a versioned snapshot. | I couldn't establish that every dependent record remained consistent across revisions. |
| Editing a Specialty warned about affected Keys. Reactivation identified suspended or pre-active Keys. | The **Validate** button did nothing in the copy I tested. A revised permission level could change the meaning of an existing assignment. |
| The startup test exposed an exception on the Chemistry dashboard. | Its detail screen named a different department. I'd trace that discrepancy before trusting the routing. |
| The scheduler displayed a due time exactly 24 hours after a daily task. | A years-late test entry still showed a green timing indicator. I couldn't establish how that build evaluated lateness. |

Before extending AIR, I'd build a small synthetic lab and test those handoffs from end to end. I'd want to know exactly whose queue changes when a task is missed, a permission is revised or a help request is answered and cleared.

### The part I'd still like to build

I wanted to retire the annual competency packet. Give a technologist a new departmental Key and the methods they're authorized to perform should supply the checklist. A supervisor could observe a few activities during an ordinary shift, sign them off and let AIR schedule the next evaluation. Change the equipment or the assignment and the checklist should change with it. I never completed that lifecycle.

A different research team later gave me an opportunity to solve another piece of the problem. In my [research data capture prototype](https://github.com/kirk-allen-ryan/Recursive_Research_Data_Capture), one answer could open a whole package of follow-up questions. I'd bring that idea back to AIR. A supervisor could define the investigation a particular result calls for, right alongside the task that might trigger it.

I'd still judge it by what happens on an ordinary Tuesday. Can the person coming on shift find the work that needs them? Can the next person see what happened?

---

**Kirk Ryan, MT(ASCP)** · Part of [The Capable Lieutenant](https://github.com/kirk-allen-ryan), a professional memoir told through the people I worked with and the problems we tried to solve.


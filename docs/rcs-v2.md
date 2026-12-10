# RCS V2 readiness and backlog

**Status: concept only.** Functional code and Meridian approval are pending.

## Before approval · unpaid preparation

Implement a meaningful functional baseline for buoyancy, weather exposure and modular power systems: valid input can run through the core model, exercise a normal case and produce a repeatable, inspectable result. Check in source, a synthetic example, setup and run instructions, and tests for the core behavior. Verify the baseline from a clean checkout before seeking approval.

Obtain one Meridian approval for this project and repository before any RCS tasking. Review scope against the content restrictions and confirm you have the domain expertise required.

## Work after approval · 48 estimated active hours

Every task below extends the working baseline. Estimates are planning figures, never time records.

| Task | Estimate | Acceptance evidence |
| --- | ---: | --- |
| Disruption and recovery | 10 h | Reproduce this scenario: a severe crosswind forces emergency ballast transfer between connected platforms Compare baseline and improved handling using the same inputs. |
| Versioned persistence and recovery | 8 h | Add checkpoints and migration to the existing tool. Compare resumed runs with uninterrupted runs and verify behavior after interrupted writes. |
| Scenario comparison and inspection | 8 h | Compare two policies through the existing interface. Export inputs, versions, outcomes and metric deltas with traceable provenance. |
| Capacity and profiling | 8 h | Benchmark three fixture sizes, address a measured bottleneck and prove the change preserves outcomes and relevant ordering. |
| Regression and integration | 8 h | Demonstrate mass and lift accounting, structural constraints and control stability with reproducible evidence. Add automated end-to-end coverage and CI for normal, disrupted and boundary cases. |
| Operational usability and handoff | 6 h | Improve validation and error recovery in the existing workflow, run a clean-checkout rehearsal and document measured limits and verified commands. |

## Session workflow

Submit each eligible task in Labelbox and continue in the same workspace and agent conversation. Each task must last at least three hours. Track total time in Hubstaff and task time in Labelbox. Count generation time only while actively working and stop timing when simply waiting. Parallel sessions require different projects in separate workspaces. Confirm package-upload rules before relying on additional packages during a session.

Previously approved V1 projects may retain their repository and workspace. Tasks marked To Rework are ineligible and the evaluation project stays the same.

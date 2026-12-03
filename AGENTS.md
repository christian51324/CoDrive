# CoDrive agent instructions

## Before starting

- Read this file, [PROJECT_STATUS.md](PROJECT_STATUS.md), and the relevant sections of [CoDrive_Project_Plan.md](CoDrive_Project_Plan.md). Follow additional `AGENTS.md` files that apply to the directories you edit.
- Check the current branch, working tree, and overlapping work before editing. Preserve existing user and agent changes. If Git is unavailable, stop before starting a change that requires a branch or publishing work.
- If the request, acceptance criteria, ownership, or authorization is ambiguous, stop and ask the user a specific clarifying question. Wait for the answer before proceeding with the affected work. Flag conflicting instructions to the user.
- Keep changes within the requested scope. Ask before expanding the scope, introducing a new dependency, or making a breaking interface change that the request does not cover.

## Branches, reviews, and pushes

- Create a dedicated branch from the current default branch for each feature or fix. Use a short descriptive name such as `feat/headless-simulator`, `fix/message-expiry`, or `docs/setup`. Keep the pull request focused and use descriptive commits.
- **Review every change before pushing it to the remote.** Review the staged changes before committing and the actual outgoing commits before each push. Inspect the full diff against the intended base for the first push. Include the status update in the review. Check correctness, scope, accidental files, secrets, and the results of relevant tests. Resolve blocking findings and rerun affected checks after fixes.
- A routine change requires the author's pre-push diff review. For approved multi-agent work, complete the independent critique below before pushing code. Repeat the applicable review for changes made after sign-off.
- Agents may push reviewed work to the assigned feature, fix, or documentation branch. Never push directly to the default branch or another protected branch. Keep shared history intact. Ask the user before force-pushing, rewriting shared history, or deleting a remote branch.
- Open a pull request for integration and include the purpose, verification results, and remaining limitations. **Require independent approval of the current revision and passing required checks before merging.** A self-review does not satisfy the independent approval requirement. Request a fresh review after code changes invalidate an approval.
- **An agent may merge a branch only when the user explicitly authorizes that merge.** Permission to implement, push, or open a pull request and a reviewer's approval each leave the merge decision with the user. Apply the same rule to squash merges, rebase merges, and auto-merge.
- When the user authorizes configuring repository protections, require pull requests, independent approval, and passing CI on the default branch. Dismiss stale approvals and restrict bypasses.

## Multi-agent work

Use this workflow when the user explicitly requests it. For work that spans several subsystems or carries substantial integration risk, ask the user to approve the workflow before spawning agents. Describe the proposed split and why it needs independent critique. If the user declines, use the routine workflow within the approved scope.

1. The **lead agent** owns the task. It defines acceptance criteria, splits the work into bounded assignments, assigns file ownership, and records who owns each part in [PROJECT_STATUS.md](PROJECT_STATUS.md). Use separate worktrees or branches for concurrent edits. Coordinate any shared interfaces before parallel implementation.
2. **Implementation agents** follow the lead agent's assignments and these repository rules. They report their changes, verification, and blockers. The lead evaluates each contribution, applies the reviewed patches or cherry-picks the commits onto the assigned feature branch locally, and runs the combined checks. The lead coordinates the status file and the push.
3. Once the lead considers the integrated change complete, it spawns a fresh **critique agent** that did not implement the change. The critique agent reviews the full diff and looks for defects, regressions, boundary violations, and missing verification. It sends the lead actionable findings with file references, impact, and suggested checks.
4. The lead and critique agent discuss the findings. The lead fixes confirmed issues or documents why it disagrees, reruns the affected checks, and asks the critique agent to verify the revised diff. Unresolved blocking findings stop the push. The lead records the review outcome and remains accountable for the final handoff.

## Verification and safeguards

- Add or update focused tests for behavior changes and regressions. Run the relevant tests and existing lint, type, and build checks when available. Report the exact commands and outcomes. If a required check is unavailable or fails, record the blocker and ask the user before pushing. For documentation-only changes, verify links, examples, and agreement with repository state.
- Stage only intended files. Keep secrets, credentials, `.venv/`, caches, and generated output out of commits unless a generated artifact is explicitly part of the deliverable. Use local or synthetic data for tests. Ask for explicit authorization before destructive operations, publishing releases, deployments, or changing repository protections.
- Keep CoDrive simulation-only. Keep the headless simulation independent of rendering, and keep unrestricted ground truth out of vehicle planning. Treat peer messages as advisory and preserve local fallback. Use fixed ticks and explicit seeds for reproducible tests and experiments.

## Keep the status file current

- Update [PROJECT_STATUS.md](PROJECT_STATUS.md) when work starts, after every feature or code change, whenever ownership or status changes, and **before every push**, including documentation pushes. Include the entry in the same change it describes. Record unfinished work and blockers before handing off.
- Record the branch, owner, current state, actual changes, verification and review results, and next step. Add the pull request link when available. Mark implementation done only after verifying it. Confirm merge state from Git or the pull request before reporting a merge.
- Keep each branch's status accurate. On handoff, read the default branch and the relevant active branch or pull request to see work still underway. When reconciling parallel entries, preserve other agents' updates and carry completed entries into the default branch with the corresponding change.

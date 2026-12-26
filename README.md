# omega

**Task in, product out.**

Omega is a software factory run by AI agents. You hand a product idea to a lead agent as a task. A team of specialised agents plans it, designs it, builds it, reviews it, tests it and secures it. The code is merged only when every check passes. A reporter agent keeps a human in the loop whenever something is in doubt or at risk.

> **Status: idea stage..** This repo does not hold any code yet. The pipeline below is the design the project will be built to. Nothing under [Roadmap](#roadmap) is built.

---

## Why this exists

Turning a product idea into shipped software takes planning, design, development, review, testing and security work, handed from person to person. Omega puts that same chain of roles into agents, so one task goes in and a finished, reviewed and tested product comes out.

Our principle:

> **Agents do the work. A human stays in the loop for every doubt and every risk.**

Speed never replaces checks. Nothing is merged until review, testing, architecture review and security have all passed.

## Who it's for

- Builders and founders who want to go from a product idea to working software with less hand-holding.
- Engineering teams who want a repeatable, reviewable way to let agents do the delivery work.

## The agents

| Agent | Responsibility |
|---|---|
| **Lead agent** | Takes the task from the human and decides the project plan. |
| **Architect agent** | Writes the product requirements document (PRD) and breaks the work into sub tasks. Reviews the finished code. |
| **Lead developer agent** | Receives the PRD and sub tasks and assigns them to the sub developers. |
| **Sub developer agents** | Write the code for their assigned sub tasks. |
| **Code reviewer agent** | Reviews the code the developers write. |
| **Tester agent** | Tests the reviewed code. |
| **Security agent** | Checks the code for cyber security problems. |
| **Reporter agent** | Reports to the human in the loop when it is in doubt or finds a risk. Active at every stage. |

## How it will work

1. **Task in.** The human gives the lead agent a product idea as a task.
2. **Plan.** The lead agent decides the project plan.
3. **Design.** The lead agent assigns the task to the architect agent.
4. **Specify.** The architect agent writes the PRD and the sub tasks.
5. **Hand off.** The PRD and sub tasks go to the lead developer agent.
6. **Build.** The lead developer assigns the sub tasks to the sub developer agents.
7. **Review.** The code reviewer agent reviews the code.
8. **Test.** The tester agent tests it.
9. **Final checks.** The code goes back to the architect agent for code review, and to the security agent for a cyber security check.
10. **Merge.** The code is merged once everything is fine.

Throughout all ten steps the reporter agent watches for doubt and risk, and reports to the human before anything goes further.

## What's here today

Nothing yet. The repo is empty apart from this README. Work is tracked in the Omega project board for the Kezense organization.

## Roadmap

- [ ] **Foundation:** repo structure, shared task format, how agents hand work to each other
- [ ] **Lead and architect agents:** plan a task and produce a PRD with sub tasks
- [ ] **Developer agents:** build the sub tasks
- [ ] **Review and test:** code reviewer and tester agents
- [ ] **Security and final review:** security agent and architect code review
- [ ] **Reporter agent:** raise doubt and risk to the human in the loop
- [ ] **End to end:** one task in, one merged product out

*This list will change as we learn.*

## Contributing

- Work on a branch and open a **pull request**. Nobody commits straight to `main`.
- Every pull request needs a review and **explicit approval before merging**.
- Keep changes small and explain *why*, not just what.
- Never commit secrets. Keep keys in a git-ignored `.env`, and rotate any key that leaks immediately.

## Maintainers

- [@ashwinberyl](https://github.com/ashwinberyl)
- [@avantikaab1507](https://github.com/avantikaab1507)

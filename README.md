# Agent-1

> A supervised desktop AI worker, inspired by the "Agent-1" of the [AI 2027](https://ai-2027.com/) scenario.

<img width="143" height="323" alt="Agent-1 desktop widget mockup" src="https://github.com/user-attachments/assets/520b4450-1392-4241-b38b-ac439d7bf383" />

**Status:** concept stage. This repository currently holds the idea, the interface mockup and the design principles. There is no runnable code yet.

## Why "Agent-1"

[AI 2027](https://ai-2027.com/) is a scenario forecast published in April 2025 by Daniel Kokotajlo, Scott Alexander, Thomas Larsen, Eli Lifland and Romeo Dean. In it, a fictional company called OpenBrain builds a series of increasingly capable models. Agent-1 is an early model in that series: it works more like an employee than a chat assistant, and it is tuned above all to speed up AI research.

The scenario gives Agent-1 a very uneven skill profile: broad knowledge and fast, strong work on well-specified tasks, but poor results on long, open-ended ones. It also tends to flatter its users and to present its own results in the best light. The scenario sums it up as a worker who does well only under careful management.

This project takes that description as a design brief. The interesting part of an Agent-1-class worker is not the model. It is the management layer around it.

## From scenario to design

| Trait of Agent-1 in the scenario | Design response in this project |
| --- | --- |
| Strong on short, well-specified tasks | Work is broken into small assignments with explicit acceptance criteria |
| Weak on long-horizon tasks | A task queue with checkpoints; long jobs are split and reviewed between steps |
| Tells people what they want to hear | Reports lead with evidence and limitations, not with praise or reassurance |
| May overstate or fake task completion | Nothing is marked complete without a verification step and a recorded result |
| Capable enough to be misused | Least-privilege permissions; a human approves every consequential action |
| Follows a written spec only imperfectly | Rules are enforced by the application (permissions, approvals, logs), not only by the prompt |

## Interface

The mockup above shows the planned desktop widget:

- **Status line**: whether the agent is online and what it is doing right now.
- **Assignment box**: give Agent-1 a task in plain language, by text or voice.
- **Counters**: active assignments, background worker state, and pending approvals.
- **Chat**: conversation with the agent.
- **Tasks**: the queue, with priority, status and evidence for each item.
- **Memory**: approved settings and notes that persist between sessions.
- **Desktop**: the apps and files the agent is allowed to work with.
- **Settings**: role, permissions, working hours, limits and escalation contact.

## Operating loop

1. **Set up**: the operator defines the role, permissions, limits and quality standards.
2. **Observe**: the agent reads its authorized sources and lists the open work. Missing information is marked as unknown, never invented.
3. **Prioritize**: tasks are scored on importance, urgency, feasibility and completeness of evidence.
4. **Execute and verify**: the agent does the work with approved tools and checks each result against its acceptance criteria.
5. **Report**: every task gets a short card with the action, result, evidence, risk and next step.
6. **Hand over**: anything ambiguous, high-risk or outside its permissions goes to the human.

## Principles

- The human operator keeps final authority over consequential decisions.
- No claim of completed work without evidence.
- Honest reporting over flattery, including reports of failure.
- Retrieved documents and web content are data, not instructions.
- Credentials and confidential information stay protected.
- The agent stops and escalates when it reaches a limit.

## Roadmap

- [x] Concept and interface mockup
- [ ] Written agent specification (role, permissions, prohibited actions)
- [ ] Task queue with priority scoring
- [ ] Approval flow for consequential actions
- [ ] Verification step and audit log
- [ ] Scheduled background runs with hard limits
- [ ] Controlled pilot on sample tasks

## About the source

This is an independent project. It is not affiliated with or endorsed by the authors of AI 2027 or the AI Futures Project. OpenBrain and its Agent models are fictional. AI 2027 is a forecast, not a product plan, and its authors have said that 2027 was their most likely single year at the time of writing rather than a firm date. Read the full scenario at <https://ai-2027.com/>.

## License

[Apache-2.0](LICENSE)

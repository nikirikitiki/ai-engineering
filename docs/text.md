# Using AI Tools in Daily Work

## Purpose of the presentation

This presentation is about practical, daily use of AI tools in engineering, data, architecture, consulting, and client communication work.

The goal is not to present AI as magic or as a replacement for people. The goal is to show where AI already gives real leverage, where it creates risks, and how the team can use it in a controlled and useful way.

Core message:

> AI does not remove the need for engineers, analysts, architects, or consultants. It changes what good work looks like: faster exploration, better communication, more validation, and stronger ownership of the final result.

---

# 1. Context: Why this matters now

## 1.1 We are in a golden age for builders

AI tools are changing very quickly. New capabilities appear monthly, sometimes weekly. For people who build systems, write code, design architecture, analyse data, or communicate with customers, this is a rare moment.

Small teams and individual engineers can now do things that previously required much more time or specialised knowledge.

There is also a timing point. Right now, many individual AI subscriptions still give unusually broad access to very expensive frontier-model compute. Recent reporting and analysis around AI pricing suggests that a heavy user on a fixed monthly plan can sometimes consume thousands of dollars of API-equivalent compute in a month. In some examples, the value is roughly in the USD 8,000-14,000 range for a USD 200/month subscription if usage is pushed hard.

The exact number is not the important part. The important point is that this may be a temporary window. AI companies are still subsidising adoption, building habits, and fighting for market share. Over time, access is likely to become more capped, metered, tiered, enterprise-controlled, or routed to cheaper models.

Examples:

- backend and data people can prototype acceptable front ends
- architects can generate first versions of diagrams and documentation faster
- developers can explore unfamiliar APIs quickly
- teams can turn ideas into prototypes in hours instead of weeks
- non-native speakers can communicate more clearly with customers
- internal tools become easier to build

Important nuance:

> The golden age is not that AI does the work. The golden age is that capable people can now move much faster across more domains.

Sharper version:

> We may currently be getting more AI capability than we are really paying for. That makes this a golden age for builders, but probably not a permanent pricing model.

### Visualisation ideas

- Opening slide with a timeline: `Before AI -> With AI -> AI-native workflow`
- Show a single engineer surrounded by multiple output streams: code, SQL, UI, docs, diagrams, email
- Use a split screen: old workflow with many browser tabs vs new workflow with AI-assisted iteration
- Show a `pricing window` chart: subscription price stays flat while capability and usage value rise
- Show a simple warning label: `This access level may not stay this cheap`

### Animation ideas

- Reveal old workflow steps one by one: search, read, copy, adapt, test
- Then collapse them into a shorter AI-assisted loop: ask, generate, review, validate
- Animate the phrase: `faster does not mean careless`
- Reveal `cheap access`, then add `usage caps`, `metering`, `team controls`, and `local models`

### Screenshot suggestions

- Screenshot of an AI chat showing a rough architecture or SQL prompt
- Screenshot of an IDE with AI assistant panel
- Screenshot of generated Mermaid diagram or generated code review
- Optional: screenshot or citation card from recent AI subscription-cost reporting

### Presenter note

- Verify the exact number before presenting. Use the claim as a directional point: current subscription access can be far cheaper than equivalent API usage for heavy users, and that window may narrow through caps, metering, or enterprise controls.

---

## 1.2 AI raises the baseline speed of work

AI makes work faster, but it also changes expectations. People may start assuming that everything should now be quick.

This creates pressure:

- “Why is this not done yet?”
- “Can’t AI just generate it?”
- “Should I already know this tool?”
- “Am I slow compared to someone using AI better?”

Balanced message:

> AI improves productivity, but not every task becomes easy. Understanding the problem, validating the output, and owning the result still take time.

### Visualisation ideas

- Show two curves: technology capability rising fast, human adaptation rising slower
- Use an image of a speedometer labelled `productivity expectations`
- Show a warning triangle next to `speed without validation`

### Animation ideas

- Animate speed increasing, then add friction points: privacy, correctness, testing, ownership
- Reveal stress factors one by one

### Screenshot suggestions

- Optional: screenshot of several AI tools/subscriptions open at once to show tool overload

---

# 2. Decode: Understanding unclear customer messages

## 2.1 Customers often describe symptoms, not requirements

A major daily use case is understanding cryptic customer messages and requests.

Customers often write things like:

> “The report is wrong.”

or:

> “The numbers do not match anymore and finance is blocked.”

These messages may be urgent, emotional, and unclear. AI can help translate this into structured thinking.

AI can help identify:

- possible meanings
- hidden assumptions
- missing information
- likely business impact
- technical areas to check
- polite follow-up questions

Core message:

> AI helps decode messy input before we spend time solving the wrong problem.

---

## 2.2 Example: From vague message to structured issue

Customer message:

> “The numbers do not match anymore and finance is blocked.”

AI-assisted interpretation:

- Which report or dataset?
- What numbers are being compared?
- When did it last work?
- Is this a data freshness issue?
- Is this a filtering issue?
- Is this a permission issue?
- Did the source system change?
- Is finance blocked for reporting, invoicing, month-end close, or approval?

Possible response:

> Thanks, we will investigate. To avoid checking the wrong area, could you confirm which report and which figures are mismatching? It would also help to know the last date when the numbers were correct and whether this blocks month-end reporting or another finance process.

### Visualisation ideas

- Show a messy customer message on the left
- Show structured interpretation on the right
- Use icons: message bubble -> assumptions -> follow-up questions -> technical task

### Animation ideas

- Start with only the cryptic message
- Highlight vague words: `numbers`, `match`, `blocked`
- Expand each vague word into possible interpretations

### Screenshot suggestions

- Screenshot of an anonymised customer message or ticket
- Screenshot of AI turning it into: assumptions, questions, next actions

---

# 3. Build: Code, SQL, automation, and UI

## 3.1 SQL and data engineering assistance

AI is useful for turning business rules and technical requirements into first drafts of SQL, dbt models, migration scripts, and validation checks.

Typical use cases:

- T-SQL validation queries
- comparing row counts between systems
- writing reconciliation logic
- generating dbt incremental models
- designing batch copy and rename migration plans
- suggesting indexes
- explaining query plans
- creating data vault or SCD logic drafts

Important distinction:

> AI can draft SQL quickly, but the engineer must validate correctness, performance, and edge cases.

### Good prompt example

```text
Write a T-SQL validation query for this requirement. Prioritise correctness first. Then separately suggest performance improvements and possible indexes.
```

### Visualisation ideas

- Flow: business rule -> AI SQL draft -> test on sample -> review plan -> production-safe version
- Show a SQL editor with generated query and comments
- Show a diff between first AI draft and final human-reviewed SQL

### Animation ideas

- Reveal stages of maturity: draft, validate, optimise, deploy
- Highlight the human review step in a different colour

### Screenshot suggestions

- Screenshot of generated SQL in an editor
- Screenshot of SQL execution plan or validation result
- Screenshot of a dbt model generated/refined with AI

---

## 3.2 General coding and automation

AI is strongest when tasks are small, well-scoped, and testable.

Good use cases:

- Python utilities
- Azure Function boilerplate
- PowerShell and Bash commands
- YAML pipelines
- Dockerfiles
- Git scripts
- API clients
- test scaffolding
- data validation scripts

Bad use:

> “Build the whole system.”

Good use:

> “Generate a Python script that compares row counts between these 12 tables and outputs mismatches.”

Core message:

> AI-generated code is useful when the request is specific and the result can be tested quickly.

### Visualisation ideas

- Show a ladder from vague request to precise task
- Show small blocks: script, test, review, commit
- Show AI as a pair programmer, not an autopilot

### Animation ideas

- Start with a vague prompt and mark it red
- Refine it into a better prompt and mark it green
- Animate generated code moving through test and review gates

### Screenshot suggestions

- Screenshot of Cursor/Codex making repo-level changes
- Screenshot of terminal test output after generated code
- Screenshot of Git diff generated by AI

---

## 3.3 UI and front-end prototyping

AI is especially useful for people who are not primarily front-end developers but need to create usable internal tools.

Use cases:

- React components
- Tailwind layouts
- admin dashboards
- forms
- filters
- tables
- status pages
- quick mockups
- improving ugly internal tools
- converting a screenshot or sketch into HTML/CSS

Core message:

> AI helps backend and data people create acceptable front ends without getting stuck on blank-page design.

AI is not a replacement for professional product design, but it is very useful for internal tools, prototypes, and first versions.

### Visualisation ideas

- Before/after: plain form vs polished form
- Show screenshot/sketch -> generated React component -> running UI
- Use a three-column layout: data model, prompt, UI result

### Animation ideas

- Start with a blank page
- Add components one by one: form, table, buttons, validation, status badges
- Animate “ugly but functional” transforming into “usable internal tool”

### Screenshot suggestions

- Screenshot of Cursor generating React/Tailwind component
- Screenshot of the resulting UI
- Screenshot of before/after internal tool layout

---

# 4. Debug: Faster troubleshooting and root-cause analysis

## 4.1 AI as troubleshooting partner

Troubleshooting is one of the highest-value daily AI use cases.

Examples:

- Azure SQL elevated resource cost
- Azure DevOps SSH authentication failures
- WireGuard service not starting
- Fabric workspace or gateway issues
- Docker image architecture problems
- Home Assistant YAML errors
- API authentication issues
- deployment failures

Instead of searching for 40 minutes, provide AI with:

- symptoms
- logs
- recent changes
- expected behaviour
- actual behaviour
- constraints

Then ask for:

- likely causes ranked by probability
- validation commands
- safe next steps
- rollback options

Core message:

> AI is useful for forming hypotheses and generating validation steps, not just for giving answers.

---

## 4.2 Debugging prompt template

```text
Here is the error, the command I ran, the expected result, and what changed recently. Give me likely causes ranked by probability. For each cause, give exact validation commands and safe next steps. Do not suggest destructive commands unless clearly labelled.
```

### Visualisation ideas

- Funnel: noisy logs -> hypotheses -> validation commands -> fix
- Incident board with columns: symptom, likely cause, validation, fix
- Show ranked hypotheses as a probability list

### Animation ideas

- Paste logs appear as messy block
- AI extracts key error lines
- Hypotheses appear in ranked order
- Validation commands appear after each hypothesis

### Screenshot suggestions

- Screenshot of SSH verbose output being interpreted
- Screenshot of Azure error/log being analysed
- Screenshot of terminal command suggestions

---

# 5. Design: Architecture creation and review

## 5.1 From vague idea to architecture options

AI can help turn an unclear system idea into structured architecture options.

Use cases:

- Azure architecture
- Fabric workspace structure
- data platform ingestion architecture
- app + database + storage + function design
- security and networking design
- cost and scaling considerations
- operational risk review

AI can generate:

- architecture options
- trade-offs
- assumptions
- risks
- diagrams
- decision records
- implementation phases

Core message:

> AI is useful for getting from vague system idea to structured architecture options quickly.

---

## 5.2 AI as skeptical architecture reviewer

A strong AI pattern is to ask it to challenge your design.

Prompt example:

```text
Act as a skeptical Azure architect. Review this design and list the top 10 risks, especially around security, cost, observability, operational support, and future scaling. Separate critical risks from nice-to-have improvements.
```

This helps identify missing areas:

- monitoring
- retry logic
- alerting
- backup and restore
- ownership
- cost control
- security boundaries
- permissions
- failure modes
- rollback strategy

Core message:

> AI gives a second opinion before design decisions become expensive.

### Visualisation ideas

- Architecture diagram in the centre with risk labels around it
- Use “red team review” style slide
- Show options A/B/C with trade-off matrix

### Animation ideas

- Start with clean architecture diagram
- Add risk callouts one by one
- Then show improved version with mitigations

### Screenshot suggestions

- Screenshot of Mermaid architecture diagram generated by AI
- Screenshot of AI risk review list
- Screenshot of architecture trade-off table

---

# 6. Explain: Documentation, diagrams, LaTeX, and communication

## 6.1 Documentation and handover

AI makes documentation cheaper to create and update.

Use cases:

- deployment guides
- architecture notes
- onboarding documentation
- release notes
- meeting summaries
- implementation guides
- decision records
- handover documents

Core message:

> Documentation becomes cheaper, so we should document more often — but in a more concise and structured way.

Important nuance:

> AI can explain details on demand, but it still needs a reliable source of truth.

Good documentation should focus on:

- system purpose
- business rules
- ownership
- architecture decisions
- security constraints
- operational runbooks
- non-obvious reasons why something was done

### Visualisation ideas

- Show messy notes -> structured docs
- Show a documentation pyramid: source of truth at bottom, generated explanations on top
- Show README, architecture decision record, runbook as separate cards

### Animation ideas

- Transform raw meeting notes into sections
- Reveal documentation layers: what, why, how, who owns it, what can break

### Screenshot suggestions

- Screenshot of AI converting notes into documentation
- Screenshot of generated runbook/checklist

---

## 6.2 Diagrams and Mermaid

AI is useful for generating diagrams from text.

Use cases:

- architecture diagrams
- data flow diagrams
- sequence diagrams
- dependency diagrams
- process flows
- deployment flows

Tools/formats:

- Mermaid
- PlantUML
- Markdown diagrams
- diagrams exported into slides

Core message:

> Static diagrams become easier to produce, but they must stay close to the actual system or they become misleading.

### Visualisation ideas

- Text description -> Mermaid source -> rendered diagram
- Show architecture diagram generated from a paragraph
- Show data pipeline as a flow diagram

### Animation ideas

- Type text description on left
- Mermaid code appears in middle
- Rendered diagram appears on right

### Screenshot suggestions

- Screenshot of Mermaid code and preview
- Screenshot of architecture diagram generated by Claude/ChatGPT

---

## 6.3 LaTeX and technical documents

AI is useful for technical writing and formatting, especially where structure matters.

Use cases:

- LaTeX reports
- equations
- tables
- structured technical documents
- mathematical explanations
- formatted appendices
- export-ready documentation

Core message:

> AI reduces the formatting burden of technical writing. The human still owns the accuracy and meaning.

### Visualisation ideas

- Rough technical notes -> LaTeX source -> rendered PDF
- Show a complex table being converted into LaTeX
- Show equations formatted cleanly

### Animation ideas

- Animate raw notes becoming LaTeX sections
- Reveal equation formatting step by step

### Screenshot suggestions

- Screenshot of LaTeX source next to rendered PDF
- Screenshot of AI generating a LaTeX table or report skeleton

---

## 6.4 Client communication and tone adjustment

AI is very useful for rewriting technical messages for different audiences.

Use cases:

- client emails
- status updates
- incident explanations
- translations
- softening negative messages
- making technical explanations understandable for business users

Example:

Technical version:

> The load failed because of duplicate keys.

Client-ready version:

> We found that some source records are arriving more than once. We are adding validation to prevent duplicate processing and will confirm once the load is stable.

Core message:

> AI helps us communicate technical problems without sounding too vague or too blunt.

### Visualisation ideas

- Show the same message rewritten for developer, manager, customer
- Use tone slider: blunt -> balanced -> over-polished
- Show translation workflow: English -> Estonian -> client-ready tone

### Animation ideas

- Reveal before/after rewrite
- Highlight improved clarity and reduced blame

### Screenshot suggestions

- Screenshot of AI rewriting a client email
- Screenshot of translation and tone adjustment

---

# 7. Control: Safe usage, validation, privacy, and limits

## 7.1 AI can be wrong

AI can hallucinate:

- commands
- APIs
- package names
- current limitations
- pricing
- product features
- legal or security advice
- unsupported syntax

Core message:

> AI speeds up work; it does not remove review.

AI-generated output should be treated as a draft until validated.

---

## 7.2 Validation checklist

Before using AI-generated technical output:

- Does it compile?
- Does it run on a small sample?
- Did we test edge cases?
- Are credentials removed?
- Is the source current?
- Is there a rollback plan?
- Does it match our actual environment?
- Are we using official documentation for current facts?
- Is sensitive client data protected?

### Visualisation ideas

- Checklist slide with green ticks
- Gate model: generated output must pass review, test, security, deploy
- Show “AI draft” stamped as `not production-ready`

### Animation ideas

- AI output moves through gates: compile, test, review, security, deploy
- Failed gate stops the flow

### Screenshot suggestions

- Screenshot of test run validating generated code
- Screenshot of code review diff
- Screenshot of AI-generated command being verified against official docs

---

## 7.3 Privacy and client data

AI tools must be used carefully with sensitive data.

Risks:

- secrets in prompts
- client data pasted into external tools
- confidential architecture details
- personal data
- credentials
- connection strings
- access tokens

Safe practices:

- remove secrets before pasting
- anonymise customer names where possible
- use approved tools for client data
- do not paste tokens, keys, passwords, private certificates
- be careful with screenshots
- understand tool data retention policies

Core message:

> The faster the workflow, the more important the guardrails.

### Visualisation ideas

- Redacted prompt example
- Safe vs unsafe prompt comparison
- Lock icon over customer data

### Animation ideas

- Show unsafe prompt with secrets
- Redact sensitive parts
- Show safe version

### Screenshot suggestions

- Use synthetic screenshots only
- Screenshot of a redacted prompt

---

# 8. Choose: Tool testing, switching, and cost

## 8.1 There is no single best AI tool

I have been actively testing and switching between Claude, Cursor, Codex, and next I plan to test Google tooling.

The difference between tools is real.

Some tools are better for:

- long context
- writing
- coding inside a repository
- command-line workflows
- UI generation
- documentation
- architecture discussion
- integration with existing cloud or office tooling

Tool examples:

- Claude: strong for long context, writing, architecture discussion, structured thinking
- Cursor: strong when working directly inside a codebase
- Codex: useful for code generation, command-line workflows, and repo-level changes
- Google tooling: worth testing because Gemini, Google Workspace, and cloud integration may become important

Core message:

> There is no single best AI tool. The best tool depends on task, integration, context size, security requirements, and personal workflow.

---

## 8.2 Switching tools has a productivity cost

Testing tools takes time.

Costs include:

- learning different interfaces
- adjusting prompting style
- moving context between tools
- checking which tool is best at what
- dealing with different failure modes
- rebuilding trust in each new tool
- subscription cost
- API usage cost
- team licence cost

Important point:

> The cost is not only the subscription. The bigger cost is workflow disruption.

---

## 8.3 AI tooling can become expensive

AI tooling can quickly become a stack of subscriptions.

Possible costs:

- ChatGPT
- Claude
- Cursor
- Codex
- Google/Gemini
- API usage
- model-specific usage limits
- team licences
- overlapping features

There is another cost issue: today's subscription pricing may not reflect the real compute cost of heavy usage. The most advanced models are expensive to serve. Reports about AI subscription economics suggest that some power users may receive thousands of dollars of API-equivalent compute while paying a fixed monthly fee.

That creates a likely future shift:

- more usage caps
- more metered pricing
- more enterprise spend controls
- more model routing to cheaper models
- more local or private model usage for routine work
- more pressure to decide which tool is worth using for which task

Core message:

> Teams need to decide what is worth paying for, what overlaps, and what should be standardised.

Balanced view:

> The goal is not to chase every new tool. The goal is to identify which tools create repeatable value in daily work.

Provocative version:

> We may look back at current AI subscriptions as the cheap early-access phase. The workflow habits we build now may outlast the pricing model.

### Visualisation ideas

- Subscription stack diagram
- Matrix comparing tools by use case
- Cost vs value chart
- Workflow switching tax diagram
- `Subsidised access window` timeline: early adoption -> caps -> metering -> enterprise controls
- Chart: cloud frontier model for hard tasks, cheaper model/local model for routine tasks

### Animation ideas

- Add one subscription at a time until the stack becomes visibly heavy
- Show overlap between tools using Venn diagram
- Then simplify into recommended team toolset
- Start with a fixed subscription price, then reveal hidden variables: tokens, model tier, context size, agents, retries

### Screenshot suggestions

- Screenshot of Cursor/Codex/Claude interfaces side by side
- Screenshot of AI tool subscription/pricing pages if appropriate
- Screenshot of repo workflow in Cursor or Codex
- Screenshot or source card about AI spend controls, pricing pressure, or subscription limits

---

# 9. Adapt: Stress, speed of change, and sustainable habits

## 9.1 The uncomfortable side of AI adoption

AI gives huge leverage, but it also increases the perceived speed of work.

This can create:

- stress
- unrealistic expectations
- constant pressure to keep up
- fear of becoming outdated
- pressure to learn every new tool
- comparison between people using different tools

Core message:

> The challenge is no longer only learning one tool. The challenge is building habits that survive tool changes.

Habits that survive tool changes:

- clear prompting
- breaking work into smaller tasks
- validating generated output
- protecting sensitive data
- comparing alternatives
- documenting decisions
- knowing when not to use AI

### Visualisation ideas

- Technology wave with a surfer: ride the wave, do not drown in it
- Stable habits as anchor points under rapidly changing tools
- Human judgment in the centre, tools orbiting around it

### Animation ideas

- Tools rotate/change around fixed habits
- Show tool names fading in/out while habits remain stable

### Screenshot suggestions

- Optional: screenshot collage of fast-changing AI product announcements

---

# 10. What's next: Personal hardware and local AI

## 10.1 The cloud will not be the only AI layer

Today most people experience AI through cloud tools: Claude, ChatGPT, Cursor, Codex, Gemini, Copilot, and API services.

That will continue, especially for the strongest frontier models. But the next phase is likely to include more personal and local AI hardware.

Examples:

- laptops with stronger NPUs and GPUs
- local models running on developer machines
- private small models for documentation, search, classification, and drafting
- personal AI workstations for heavier coding and data tasks
- on-device agents that can work with local files and tools
- hybrid workflows where cloud models handle hard reasoning and local models handle routine work

Core message:

> The future is not only bigger cloud models. It is also more AI moving closer to the user, the device, the repository, and the private data.

---

## 10.2 Why personal AI hardware matters

Personal hardware becomes interesting because it addresses some of the problems created by cloud-only AI:

- subscription limits
- usage caps
- data privacy
- latency
- offline work
- client confidentiality
- predictable cost
- control over models and tools
- avoiding workflow disruption when vendors change pricing or limits

This does not mean everyone needs a GPU workstation. It means AI may become part of the normal work environment in the same way that a good laptop, IDE, terminal, database client, and browser are part of the work environment.

Balanced view:

> Local AI will not replace frontier cloud models for the hardest tasks. But it can become the default layer for private, repetitive, low-risk, and high-volume work.

### Visualisation ideas

- Hybrid AI stack: personal device -> team/private models -> cloud frontier models
- Cost/control matrix: cloud model vs local model vs enterprise model
- Personal AI workstation diagram with repo, docs, terminal, browser, and local model
- Data gravity diagram: keep sensitive context local, escalate only abstracted tasks to cloud

### Animation ideas

- Start with everything going to the cloud
- Then move routine tasks down to local hardware
- Keep hard architecture/debugging/reasoning tasks on frontier cloud models
- Reveal the hybrid rule: `local by default, cloud when needed`

### Screenshot suggestions

- Screenshot of a local model runner or local coding assistant
- Screenshot of a laptop/device AI capability overview
- Screenshot of a private repo/docs search workflow using local AI
- Use synthetic examples only for client data

---

# 11. What becomes less valuable in the old form

## 11.1 Extensive human-readable documentation

Not all documentation becomes obsolete. But long manually maintained documentation becomes less valuable.

Less valuable:

- huge wiki pages nobody updates
- step-by-step docs for obvious workflows
- duplicated documentation across Confluence, README, tickets, and code comments
- documentation written only “just in case”

Still valuable:

- system purpose
- business rules
- architecture decisions
- ownership
- security constraints
- operational runbooks
- non-obvious reasons why something was done

Better framing:

> Documentation should become more concise, structured, and machine-readable. AI can explain details on demand, but it still needs a reliable source of truth.

---

## 11.2 Memorising syntax

Knowing every CLI flag, YAML property, SDK method, or SQL syntax detail becomes less important.

Examples:

- Azure CLI commands
- Docker syntax
- Git commands
- regex
- Mermaid syntax
- LaTeX syntax
- boilerplate code
- Terraform/dbt/YAML patterns

What matters more:

> Knowing what you want, recognising wrong output, and validating it.

---

## 11.3 Writing boilerplate from scratch

Repetitive creation becomes less valuable as a human skill.

Examples:

- CRUD endpoints
- basic React components
- simple forms
- API clients
- validation scripts
- test scaffolding
- README templates
- deployment YAML
- basic SQL queries

Human value shifts to:

- correct requirements
- edge cases
- maintainability
- integration
- review
- security

---

## 11.4 Classic search-and-copy workflows

Classic Googling becomes less central.

Old workflow:

> search -> open 10 tabs -> compare Stack Overflow/blogs/docs -> adapt answer

New workflow:

> ask AI -> get likely answer -> verify against official docs or real test

Search is not gone. It changes.

Core message:

> The valuable skill becomes verification, not finding random snippets.

---

## 11.5 First-draft writing

Many first drafts are no longer worth doing manually.

Examples:

- client emails
- internal updates
- documentation drafts
- meeting summaries
- Jira ticket descriptions
- architecture decision records
- test plans
- proposals

Human role:

> Provide judgment, tone, accuracy, context, and final responsibility.

---

## 11.6 Static architecture diagrams

Manually maintained diagrams become stale very quickly.

Less valuable:

- perfect Visio diagrams updated once per year
- diagrams detached from code or configuration
- pretty but unverified architecture pictures

More valuable:

- Mermaid or PlantUML diagrams generated from text
- diagrams close to the repository
- AI-generated diagrams from current descriptions
- simple diagrams that explain decisions

---

## 11.7 Manual formatting work

Formatting becomes lower-value.

Examples:

- PowerPoint layout polishing
- Markdown cleanup
- LaTeX table formatting
- SQL indentation
- code comment formatting
- converting notes into structured sections

Core message:

> Human value is in the message, not the formatting.

---

## 11.8 Generic junior-level implementation tasks

This is sensitive, but worth saying honestly.

Tasks that are clearly specified and low-context are increasingly automatable:

- make a form with these fields
- write a script to parse this CSV
- create a REST endpoint
- generate unit tests for this function
- write SQL to compare row counts

But juniors are not obsolete.

The learning path changes. Junior people need to become better at:

- asking good questions
- reviewing AI output
- testing
- understanding systems
- communicating assumptions

Core message:

> AI does not make knowledge obsolete. It makes low-context execution less valuable. Valuable work moves toward judgment, context, validation, taste, ownership, and communication.

### Visualisation ideas

- Table: old value vs new value
- “Obsolete?” stamp replaced with “less central”
- Show value shift from execution to judgment

### Animation ideas

- Old tasks fade down
- New skills rise up
- End with value shift: syntax -> intent, boilerplate -> review, search -> verification

### Screenshot suggestions

- Screenshot of AI generating boilerplate code
- Screenshot of AI turning notes into docs
- Screenshot of generated diagram from text

---

# 12. Suggested final deck structure

## Slide 1: Title

Using AI Tools in Daily Work

Subtitle:

Practical wins, risks, costs, and changing expectations.

Visual:

- collage of AI-assisted work: code, docs, architecture, UI, email

---

## Slide 2: Main message

AI does not replace the work. It changes the workflow.

Key points:

- faster first drafts
- faster debugging
- faster prototyping
- better communication
- more need for validation
- more pressure and faster change

---

## Slide 3: Why this matters now

We are in a golden age for builders, partly because current tools are unusually powerful and still relatively cheap for heavy users.

Visual:

- `capability rises` and `pricing window may close` timeline
- subscription price vs API-equivalent value
- note: exact numbers vary, but the direction matters

---

## Slide 4: Decode

Understanding cryptic customer messages and vague requests.

Visual:

- messy message -> structured issue -> follow-up question

---

## Slide 5: Build

SQL, code, automation, and UI prototypes.

Visual:

- prompt -> code -> test -> Git diff

---

## Slide 6: Debug

Using AI for troubleshooting and root-cause analysis.

Visual:

- logs -> hypotheses -> validation commands -> fix

---

## Slide 7: Design

Architecture creation and review.

Visual:

- architecture diagram with risk callouts

---

## Slide 8: Explain

Documentation, diagrams, LaTeX, and client communication.

Visual:

- rough notes -> polished document/diagram/email

---

## Slide 9: Control

Privacy, validation, security, hallucinations.

Visual:

- AI output going through review gates

---

## Slide 10: Choose

Claude, Cursor, Codex, Google, and the cost of tool switching.

Visual:

- tool matrix and subscription stack

---

## Slide 11: Adapt

Stress, speed of technology, and sustainable habits.

Visual:

- changing tools around stable habits

---

## Slide 12: What's next

Personal hardware, local AI, hybrid cloud/local workflows, and more control over private context.

Visual:

- personal device -> team/private model -> frontier cloud model
- `local by default, cloud when needed`

---

## Slide 13: What becomes less valuable

Long documentation, memorising syntax, boilerplate, static diagrams, manual formatting.

Visual:

- old skills -> new skills value shift

---

## Slide 14: Closing

Strong closing statement:

> The winners will not be the people who blindly trust AI, or the people who ignore it. The winners will be the people who use AI to move faster while keeping judgment, validation, and ownership.

---

# 13. Prompt templates appendix

## Debugging

```text
Here is the error, the command I ran, the expected result, and what changed recently. Give me likely causes ranked by probability. For each cause, give exact validation commands and safe next steps. Do not suggest destructive commands unless clearly labelled.
```

## SQL

```text
Write a T-SQL query for this requirement. Prioritise correctness first. Then separately suggest indexes, performance risks, and edge cases.
```

## Architecture review

```text
Act as a skeptical Azure architect. Review this design and list the top 10 risks, especially around security, cost, observability, operational support, and future scaling.
```

## Documentation

```text
Turn these rough notes into internal documentation with assumptions, steps, risks, ownership, and open questions.
```

## Client email

```text
Rewrite this in a clear professional tone. Keep it concise, avoid blame, and do not overpromise.
```

## UI generation

```text
Create a React + Tailwind component for this internal admin screen. Prioritise clarity, compact layout, validation states, and readable tables.
```

## Mermaid diagram

```text
Create a Mermaid architecture diagram from this system description. Keep it simple enough for a presentation slide.
```

## LaTeX

```text
Convert these technical notes into a clean LaTeX section with equations, a table, and short explanatory text.
```

---

# 14. Instructions for Claude Design / deck generation

Use this Markdown as the source for a professional internal presentation.

Preferred style:

- modern consulting / engineering style
- clean dark or light theme
- not too playful
- practical and technical
- use diagrams, flows, matrices, and before/after examples
- avoid generic AI stock imagery
- prefer screenshots, terminal/code visuals, architecture diagrams, and UI mockups

Tone:

- honest
- practical
- slightly provocative
- not hype-only
- emphasise human ownership and validation

Suggested recurring visual metaphor:

- AI as acceleration, not autopilot
- human judgment as the control layer
- tools change, habits remain
- current AI subscriptions as a temporary `pricing window`
- personal hardware/local AI as the next control layer

Animation guidance:

- Use progressive reveals for workflows
- Animate messy input becoming structured output
- Animate AI output passing through validation gates
- Use before/after transitions for UI, documentation, and communication examples
- Animate the shift from cloud-only AI to hybrid local/team/cloud AI
- Avoid excessive decorative animation

Screenshots to include where possible:

- Claude/ChatGPT interpreting cryptic customer request
- Cursor or Codex editing code in a repo
- SQL query generated/refined by AI
- terminal error/log analysis
- Mermaid architecture diagram generated from text
- React/Tailwind UI generated from prompt
- LaTeX source and rendered PDF
- tool comparison or subscription stack
- AI pricing/subscription limit or spend-control source card
- local model or personal AI hardware workflow

Final emotional arc:

1. AI is useful now
2. We may be in a temporary golden age where capability is unusually cheap
3. It helps in real daily tasks
4. It also creates risks, pressure, cost, and tool-switching friction
5. The next layer may include personal hardware and local AI
6. Some old work patterns become less valuable
7. The future skill is judgment plus acceleration

Prompt is the input or series of instructions used to produce desired output.<br>
Building blocks of a well-structured prompt inculde instructions, context, input data and output indicators.<br>

It's important to add <b>role play</b> into prompt e.g act as CEO of small business company
<img width="1545" height="671" alt="role_play" src="https://github.com/user-attachments/assets/10795edf-d244-4342-929a-d5f87a11b15d" />

The <b>iterative refinement cycle</b> in AI is a structured feedback loop where you test an initial prompt, evaluate the AI's output, adjust your instructions to fix gaps, and repeat until the result meets your goal. 
Because AI models rarely produce an ideal answer on the first try, this cycle turns a rough starting prompt into a reliable, high-precision output.

There are tools to optimize prompt: spellbook, dusk, prompt lab, promptPerfect

Writing prompts vs prompt engineering<br>
Writing a Prompt:"Read this customer review and tell me if they are happy or mad, and summarize why."<br>
Prompt Engineering:"Analyze the customer review inside <review> tags. Classify sentiment strictly as POSITIVE, NEUTRAL, or NEGATIVE. Extract the primary issue in 10 words or fewer. If no issue is mentioned, output NONE. Return valid JSON only using keys sentiment and issue."


## Interview pattern approach 
Example: You will act as a fitness expert who is current with the latest research data and provide very detailed step-by-step instructions in reply to my queries. You will interview me, asking me all the relevant questions necessary for you to generate the best possible answer to my queries. Create programm to build mass.

You will act as a SEO and content marketing expert. You will interview me, asking me (one at the time) all the relevant questions necessary for you to generate the best possible answer to my queries.

## Chain-of-thought (Let's think step by step.) -> few-shots chain of though or zero shot chain of though

This approaches slows down processing time because of breaking down steps delaying responses, increases complexity – making simple problems unnecessarily complicated, propagates errors: carring mistakes from early steps to final answer.

<img width="1400" height="375" alt="image002 (1)" src="https://github.com/user-attachments/assets/45b9e7e9-e732-460d-bb68-ed1846029037" />
<img width="1366" height="687" alt="image001" src="https://github.com/user-attachments/assets/0b36aee0-dc2e-4c30-a297-59ea4be46fc9" />

## Tree-of-thought – effective for: structured reasoning and tacking complex multi step problems.

Limitation: overgeneration risk: exploring too many branches, digressioing into irrelevant paths, producing lengthy responses

Assumption of equal validity  - treating all reasoning paths as equally viable as it may not be true. Risk  of poor prioritization.

False confidence: detailed reasoning chains built on inaccurate facts, weak conclusions presented with a false sense of credibility

Chain of Thought (CoT) and Tree of Thoughts (ToT) are both ways of structuring problem-solving, but they differ in how many reasoning paths they explore.

<b>Chain of Thought</b>
Follows one linear sequence:<br>
Step 1 → Step 2 → Step 3 → Answer <br>
Useful for straightforward problems that can be solved through a single line of reasoning.
Example: solving a math problem by performing calculations in order.

<b>Tree of Thoughts</b>

Explores multiple possible reasoning paths:
Starting point → Option A / Option B / Option C → evaluate → continue or backtrack
Useful for complex problems where the first approach may not work.
Allows the solver to compare alternatives, reject weak paths, and return to an earlier decision.
Simple analogy

Chain of thought: walking along one trail.
Tree of thoughts: reaching forks in the trail, exploring several routes, and choosing the best one.

## Multimodal prompts
Multimodal prompting refers to the practice of using inputs from different modalities - for example, text and images - in a single prompt to an AI system

Advantages of multimodal prompts:
- Enhanced contextual understanding:
Multimodal prompts allow AI to interpret complex situations better. An image alone might be ambiguous, but combined with textual context, it becomes much more meaningful.
- Versatility across tasks:
They enable a single model to perform a wide range of tasks—from image captioning to document summarization and even creative applications like storytelling from visuals.
Improved accuracy:
By integrating different data sources, models can cross-validate and refine their outputs, leading to more accurate and relevant responses.
- Natural human-like interaction:
Humans communicate multimodally. We speak, point, and show. AI that understands multimodal input can interact more naturally, improving user experience in applications like virtual assistants, tutoring systems, and customer service.

## Playoff method
The Playoff Method is inspired by the structure of a sports tournament, where multiple candidates (in this case, prompt responses) compete against each other in a series of elimination rounds. By pairing responses and selecting the best option in each round, this method leads to the identification of the most effective prompt or response through systematic comparison. 

Steps of the Playoff Method:

Generate a Set of Responses: Start by creating a list of potential responses or prompts for a given task.
Pair Responses: Group these responses into pairs (e.g., four responses would be paired into two groups).
Evaluate and Select: In each pair, evaluate the responses based on pre-defined criteria (e.g., clarity, relevance, creativity) and select the better one.
Continue the Tournament: Keep pairing and evaluating the remaining responses in subsequent rounds until one response emerges as the winner.
Final Selection: The last remaining response is chosen as the optimal one.
This method allows for a structured and comparative approach to prompt engineering, ensuring that the final selection is well-suited for the intended task.


Example – Playoff method in action

Can you provide me with 5 different text prompts, asking to generate a social media post celebrating NeoTech Solutions’ 100th enterprise software deployment? Also generate their possible responses. Keep it professional and concise (under 100 words).

Include the following elements:

1. Thanking the team

2. Highlighting innovation

 




For each set of responses, perform a detailed pairwise comparison between every possible pair based on the following criteria: clarity of expression, coverage of the requirements, and engagement potential. Clearly state which response is stronger in each comparison, and then determine the overall strongest response by aggregating these pairwise results.

 

Example:

1. Compare Response 1 vs Response 2, noting which is clearer, more comprehensive, and more engaging.


## image prompt is just a text to generate image
example: a man running through a park, pastel colors with high contrast

Quality boosters: high resolution, hyper detailed, sharp focus

3. Repeat for Response 1 vs Response 3, Response 1 vs Response 4, and so on for all pairs.

4. Summarize which responses perform best overall based on these pairwise assessments.



## SDD - spec driven development
Review basic SDD concepts<br>
In traditional development, code is the source of truth—specifications serve code, often becoming outdated as implementation evolves. SDD inverts this relationship: specifications become the primary artifact, and code serves specifications. This paradigm shift enables AI-assisted development that maintains alignment between intent and implementation.

Core SDD principles to remember:<br>
- Specifications as the primary artifact: The spec is the central source of truth. Code becomes its expression in a particular language and framework. Maintaining software means evolving specifications, not just patching code.
- Executable specifications: Specifications must be precise, complete, and unambiguous enough to generate working systems. This precision eliminates the gap between intent and implementation.
- Living documentation: Debugging means fixing specifications that generate incorrect code. Refactoring means restructuring specs for clarity. Specifications remain synchronized with implementation.
- AI-human collaboration: AI transforms specs to code, but raw AI generation without structure produces chaos. SDD provides that structure through well-defined specifications and implementation plans.

The four-phase SDD workflow:
- Specify: Define what the software should do and why—user stories, acceptance criteria, requirements, and edge cases.
- Plan: Decide how to build it—architecture, technology stack, and implementation approach.
- Tasks: Break down the plan into discrete, actionable development tasks organized by phase.
- Implement: Write code guided by the spec, plan, and task list, verifying each task against the specification.

Each phase produces artifacts that feed into the next, creating a traceable path from requirements to working code.

Why SDD matters for enterprise development?

Three trends make SDD essential for enterprise teams:

AI capabilities: Natural language specifications can now reliably generate working code, automating the mechanical translation from specification to implementation.
Software complexity: Modern systems integrate dozens of services, frameworks, and dependencies. SDD provides systematic alignment through specification-driven generation.
Pace of change: Requirements change rapidly. SDD transforms requirement changes from obstacles into normal workflow—update the spec, and affected artifacts regenerate systematically.
For enterprise developers, SDD offers the following benefits: consistent alignment with organizational standards, auditable documentation of requirements and decisions, and systematic enforcement of security and compliance policies through the specification process.

 
Slash commands: <br>
/speckit.specify, /speckit.plan, /speckit.tasks, /speckit.implement invoke GitHub Spec Kit workflows.

For example, if you're implementing a new feature, your feature branch contains:
- spec.md defining upload requirements.
- plan.md describing Azure Blob Storage architecture.
- tasks.md listing implementation steps.
- Source code implementing the feature.
- Tests verifying specification compliance.

my-project/
├── .github/
│   ├── agents/
│   └── prompts/
├── .specify/
│   ├── memory/
│   │   └── constitution.md
│   ├── scripts/
│   └── templates/
├── SourceCode/
│   └── ...
├── specs/
│   └── 001-document-upload-feature/
│       ├── plan.md
│       ├── spec.md
│       └── tasks.md

 

Constitution in the spec-driven development workflow<br>
After you create the constitution, GitHub Spec Kit automatically references it during subsequent workflow phases:
- Specification phase: When you run /speckit.specify to create feature specs, GitHub Copilot checks the constitution to ensure requirements don't violate established principles. If the spec proposes storing files locally, GitHub Copilot flags this conflict with the constitution's Azure Blob Storage mandate.
- Planning phase: The /speckit.plan command generates technical plans that explicitly verify compliance with constitution requirements. The plan includes sections showing how the design satisfies each relevant principle.
- Analysis phase: Running /speckit.analyze compares your spec, plan, and tasks against the constitution, identifying inconsistencies. For example, if tasks include implementing username/password authentication but the constitution requires Microsoft Entra ID, analysis catches this deviation.
- Implementation phase: When you generate code with /speckit.implement, GitHub Copilot produces implementations honoring constitution constraints. Code automatically includes Microsoft Entra ID authentication if mandated by the constitution.

This integration is why the constitution is so powerful—write principles once, and AI automatically enforces them throughout development.

 

A well-structured constitution.md file defines the fundamental principles, rules, architectural standards, and development practices that guide a software project.
 

Review plan fundamentals

The plan.md file serves as your design document, bridging the gap between high-level requirements in spec.md and the concrete implementation tasks that follow. A comprehensive technical plan contains:

Architecture overview: High-level view of how components interact.
Technology stack and key decisions: Explicit documentation of technology choices with rationales.
Implementation sequence: Logical progression of implementation steps.
Constitution verification: Explicit check that proposed solutions comply with project principles.
Assumptions and open questions: Documentation of assumptions and unresolved questions.
With these fundamentals in mind, let's explore advanced planning considerations for enterprise development.

 
In Spec-Driven Development (SDD), particularly with GitHub Spec Kit, the purpose of tasks.md is to translate the technical implementation plan into concrete, actionable development tasks.

 

What is a key benefit of maintaining spec-driven development (SDD) artifacts in version control for team collaboration?
Artifacts become shared sources of truth accessible to all team members regardless of location.

How should teams maintain consistency in their constitution.md file? 
Designate constitution maintainers who review and approve changes through team consensus.

Which of the following items is an example of automating constitution compliance in a CI/CD pipeline? 
Measuring code coverage percentages.

Which of the following best describes a core principle of spec-driven development (SDD)? 
Specifications should serve as the single source of truth that guides AI-generated implementations.

What is the primary purpose of the constitution.md file in spec-driven development? 
To establish guardrails and principles that guide AI-generated implementations.

Which sections are typically included in a well-structured constitution.md file? 
Technology standards, security requirements, performance guidelines, and coding standards.

What is the relationship between spec.md and plan.md in the spec-driven development (SDD) workflow?
The spec defines what to build; the plan defines how to build it.

What is the primary purpose of the tasks.md file in GitHub Spec Kit?
To convert high-level architectural decisions into specific, actionable work items.

Rules for GithubCopilot are in copilot-instructions.md. It must be in .github folder which is in the root.
If you ask github copilot: what coding standards should i follow in this project it will write what is in copilot-instructions.md

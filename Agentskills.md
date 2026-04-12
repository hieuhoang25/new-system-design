# Overview 
A simple, open format for giving agents new capabilities and expertise.

Agent Skills are folders of instructions, scripts, and resources that agents can discover and use to do things more accurately and efficiently.
![alt text](image-228.png)
# Why agent skills?
Agents are increasingly capable, but often don't have the context they need to do real work reliably. Skills solve this by giving agents access to procedural knowledge and company-, team-, and user-specific context they can load on demand. Agents with access to a set of skills can extend their capabilities based on the task they're working on.
- For skill authors: Build capabilities once and deploy them across multiple agent products.
- For compatible agents: Support for skills lets end users give agents new capabilities out of the box.
- For teams and enterprises: Capture organizational knowledge in portable, version-controlled packages.
# What can Agent Skills enable?
- Domain experties: Package specialized knowledge into reusable instructions, from lagel review processese to data analysis pipelines.
- New capabilities: Give agents new capabilities (e.g. creating presentations, building MCP servers, analyzing datasets).
- Repeatable workflows: Turn multi-step tasks into consistent and auditable workflows.
- Interoperability: Reuse the same skill across different skills-compatible agent products.

# What are skills?
Agent skills are a lightweight, open format for extending AI agent capabilities with specialized knowledge and workflows.

At its core, a skill is folder containing a SKILL.md file. This file includes metadata(name and description, at minimum) and instructions that tell an agent how to perform a specific task. Skills can also bundle scripts, templates, and reference materials.

```xml
my-skill/
├── SKILL.md          # Required: instructions + metadata
├── scripts/          # Optional: executable code
├── references/       # Optional: documentation
└── assets/           # Optional: templates, resources
```

# How skills work
Skills are progressive disclosure to manage context efficiently:
1. Discovery: At startup, agents load only the name and description of each available skill, just enough to know when it might be relevant.
2. Activation: When a task matches a skill's description, the agent reads the full SKILL.md instructions into context.
3. Execution: The agent follows the instructions, optionally loading referenced files or executing bundled code as needed.
![alt text](image-229.png)
![alt text](image-230.png)
# Usage process
![alt text](image-227.png)
# Agent Skills and Agent workflow 

![alt text](<Screenshot 2026-04-12 at 22.40.17.png>)
#  agent skills reference



[Anthropics Skills](https://github.com/anthropics/skills)

[Anthropics Skills](https://github.com/sickn33/antigravity-awesome-skills)

[Vercel's official collection of agent skills](https://github.com/vercel-labs/agent-skills)

[Oracle agent skills]( https://github.com/krisrice/oracle-db-skills)


[Reference Video](https://www.youtube.com/watch?v=8WW6c_VRnOU&list=PLExTZOT5i5JIat4zAbF68K6fBp2o7EjM6&index=15)
[Reference Git](https://github.com/lovesickness111)
# Arcanum AI Security Resource Hub

**Website:** https://arcanum-sec.github.io/ai-sec-resources/

A curated directory of resources for learning, researching, and practicing Artificial Intelligence (AI) security, Large Language Model (LLM) security, AI red teaming, and adversarial testing.

> ⚠️ **Legal and Ethical Notice**
>
> Only test systems you own or have explicit authorization to assess. Follow each platform's scope, rules, and responsible disclosure requirements.

---

## Table of Contents

- [Overview](#overview)
- [AI Security Write-Ups](#ai-security-write-ups)
- [Getting Started](#getting-started)
- [Resource Categories](#resource-categories)
- [Key Security Topics](#key-security-topics)
- [Tools and Frameworks](#tools-and-frameworks)
- [Research and Reference Material](#research-and-reference-material)
- [Learning Path and Difficulty](#learning-path-and-difficulty)
- [Practical Participation and Portfolio](#practical-participation-and-portfolio)
- [AI Security Bug Bounties](#ai-security-bug-bounties)
- [Contributing](#contributing)
- [Responsible Use](#responsible-use)
- [Useful Links](#useful-links)
- [Credits](#credits)

---

## Overview

The **Arcanum AI Security Resource Hub** helps students, cybersecurity professionals, and researchers discover resources for assessing and improving the security of AI systems.

Rather than providing a single training environment, the hub consolidates external platforms, practical challenges, security tools, bug bounty programs, research papers, and technical references.

Its main focus areas include:

- AI and generative AI security.
- Large Language Model (LLM) security.
- Prompt injection and jailbreaks.
- Retrieval-Augmented Generation (RAG) security.
- AI agent and Model Context Protocol (MCP) security.
- AI red teaming and adversarial testing.
- Vulnerability assessment and defensive validation.

The collection includes free and self-hostable resources where available, supporting independent learning, controlled experimentation, and cybersecurity portfolio development.

## AI Security Write-Ups

A collection of write-ups documenting my research, analysis, and practical findings across different AI security platforms.  
Each write-up covers the AI systems explored, techniques tested, challenges encountered, and key takeaways.
The write-ups are seperated by their websites.

## Getting Started

1. Visit the [resource hub](https://arcanum-sec.github.io/ai-sec-resources/).
2. Browse the categories and select a topic that interests you.
3. Start with introductory exercises if you are new to AI security.
4. Check whether the resource is browser-based or requires a local installation.
5. Read the prerequisites, scope, and rules before beginning.
6. Complete the exercise and document your findings.
7. Progress to more complex applications, RAG pipelines, AI agents, and MCP integrations.

For each exercise, record the target component, vulnerability, attack conditions, potential impact, and recommended mitigations.

## Resource Categories

### 1. Labs and Practical Challenges

Hands-on environments for testing AI applications, agents, and supporting infrastructure.

Depending on the lab, challenges may involve:

- Direct and indirect prompt injection.
- Jailbreaks and guardrail bypasses.
- Sensitive information disclosure.
- RAG poisoning and retrieval manipulation.
- AI agent exploitation and unauthorized tool use.
- MCP server vulnerabilities.
- Excessive permissions and unsafe execution.
- Data exfiltration and insecure integrations.

Examples include Damn Vulnerable MCP Server, Damn Vulnerable AI Agent, and Damn Vulnerable LLM Agent.

### 2. Competitions and Capture the Flag

Platforms that provide structured objectives for evaluating AI robustness and practicing adversarial techniques.

Examples listed in the hub include:

- HackAPrompt.
- Gray Swan AI Arena.
- RedTeam Arena.
- Pangea AI Escape Room.
- LLMail-Inject.

Activities vary by platform and may involve prompt injection, jailbreaks, AI red teaming, model manipulation, and CTF-style challenges.

### 3. AI Security Bug Bounties

Programs that allow researchers to report eligible vulnerabilities in AI products, models, applications, or supporting infrastructure.

Programs referenced in the hub include those associated with:

- Anthropic.
- OpenAI.
- Google Gemini.
- Mozilla 0din.
- huntr / Protect AI.

Each program has its own eligibility requirements, testing scope, prohibited activities, and reward conditions. Consult the official policy before testing.

### 4. Tools and Utilities

Software for automated vulnerability discovery, adversarial testing, model evaluation, and defensive security validation.

See [Tools and Frameworks](#tools-and-frameworks) for examples.

### 5. Text Resources and Research

Technical references that support threat modelling, vulnerability assessment, and structured AI security research.

These include attack taxonomies, penetration-testing questionnaires, ecosystem references, research collections, technical demonstrations, and robustness benchmarks.

---

## Key Security Topics

The hub covers the following areas, depending on the resources selected.

### Prompt Injection and Jailbreaking

- **Direct prompt injection:** untrusted instructions supplied directly to an AI system.
- **Indirect prompt injection:** malicious instructions introduced through external content, documents, or retrieved information.
- **Jailbreaking:** attempts to induce a model to bypass its intended restrictions.
- **Guardrail bypass:** weaknesses in mechanisms designed to constrain model behaviour.

### Retrieval-Augmented Generation (RAG) Security

RAG systems combine language models with external knowledge sources. Relevant security concerns include:

- Knowledge-base and retrieval-corpus poisoning.
- Manipulation of retrieved content.
- Unauthorized information disclosure.
- Cross-tenant data leakage.
- Incorrect trust relationships between retrieved content and system instructions.

### AI Agent Security

AI agents can interact with tools, APIs, files, and external services. Their additional capabilities introduce risks such as:

- Excessive agency and permissions.
- Unauthorized tool invocation.
- Unsafe execution of agent actions.
- Indirect prompt injection.
- Data exfiltration and abuse of connected services.
- Insecure agent workflows.

### Model Context Protocol (MCP) Security

MCP provides a standardized way for AI applications to interact with external tools and data sources.

Relevant security concerns include:

- Tool poisoning.
- Malicious or untrusted tool descriptions.
- Prompt injection through connected resources.
- Excessive tool permissions.
- Unsafe trust relationships between agents and tools.
- Manipulation of agent-tool interactions.

### Other Areas

Additional subjects include machine learning security, AI application security, adversarial testing, vulnerability scanning, sensitive information disclosure, security benchmarks, and defensive control validation.

---

## Tools and Frameworks

The hub references tools for different stages of AI security testing.

| Tool | Primary purpose |
|---|---|
| [PyRIT](https://github.com/Azure/PyRIT) | Microsoft's open-source framework for identifying and evaluating generative AI risks through automated red teaming. |
| [Garak](https://github.com/NVIDIA/garak) | LLM vulnerability scanner that probes models for security weaknesses and undesirable behaviours. |
| [Promptfoo](https://github.com/promptfoo/promptfoo) | LLM application evaluation, prompt testing, and security-oriented red teaming. |
| [Giskard](https://github.com/Giskard-AI/giskard) | AI and machine-learning evaluation, including RAG application testing. |
| [FuzzyAI](https://github.com/cyberark/FuzzyAI) | Jailbreak exploration and testing of LLM safety mechanisms. |
| [DeepTeam](https://github.com/confident-ai/deepteam) | Framework for structured LLM red teaming and vulnerability assessment. |
| [NVIDIA NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails) | Programmable guardrails for LLM applications. |

Other projects listed in the hub include:

- **P4RS3LT0NGV3** : prompt payload generation and transformation.
- **Augustus** : LLM vulnerability scanning.
- **Julius** : LLM fingerprinting.
- **PoisonedRAG** : research into knowledge-corruption attacks against RAG systems.
- **PyRIT SHIP** : prototype connecting PyRIT with Burp Suite for AI security testing.
- **Spikeé** : AI security analysis platform.

Tool capabilities, supported models, integrations, and installation requirements vary. Consult each project's official documentation before use.

---

## Research and Reference Material

### Prompt-Injection Taxonomy

The [Arcanum Prompt Injection Taxonomy](https://github.com/Arcanum-Sec/arc_pi_taxonomy) organizes prompt-injection techniques into categories, helping researchers describe attack objectives, techniques, evasions, and input sources.

### Assessment Methodology

AI penetration-testing questionnaires can help identify application components, attack surfaces, trust boundaries, and potential weaknesses.

### Additional References

- [greshake/llm-security](https://github.com/greshake/llm-security) : research and demonstrations concerning indirect prompt injection.
- [awesome-prompt-injection](https://github.com/Arcanum-Sec/awesome-prompt-injection) : prompt-injection resource collection.
- [JailbreakBench](https://github.com/JailbreakBench/jailbreakbench) : benchmark for evaluating LLM jailbreak robustness.
- Black Hills Information Security : introductory AI hacking material.

These resources can support literature reviews, research projects, threat modelling, and repeatable security assessments.

---

## Learning Path and Difficulty

The following progression is a suggested approach; actual difficulty and prerequisites depend on each resource provider.

| Level | Suggested focus |
|---|---|
| Beginner | LLM fundamentals, system instructions, introductory prompt-injection challenges, and basic application security. |
| Intermediate | Jailbreaks, AI application vulnerabilities, RAG security, and introductory red-teaming frameworks. |
| Advanced | AI agents, MCP integrations, complex attack chains, sensitive data exposure, and self-hosted vulnerable environments. |

### Recommended Progression

1. **Learn the fundamentals:** understand LLMs, APIs, system instructions, and application security.
2. **Practice prompt injection:** begin with accessible, authorized challenges.
3. **Study defensive controls:** investigate guardrails, input validation, and trust boundaries.
4. **Explore RAG security:** examine retrieval integrity, document trust, and data isolation.
5. **Investigate AI agents and MCP:** assess tool access, permissions, and external integrations.
6. **Automate testing:** use appropriate scanners and red-teaming frameworks.
7. **Develop a methodology:** reproduce findings, evaluate impact, and recommend mitigations.

Depending on the selected exercise, useful technologies include Python, Linux command-line utilities, HTTP clients, browser developer tools, Burp Suite, containerization, local language models, RAG frameworks, vector databases, and MCP clients and servers.

Not every resource requires these tools.

---

## Practical Participation and Portfolio

Resources can be used for individual learning, structured study paths, or authorized security research.

When documenting an exercise, include:

- **Objective and scope:** what is being tested and under which conditions.
- **Environment:** prerequisites, configuration, and relevant components.
- **Vulnerability:** the weakness being investigated.
- **Reproduction:** steps required to demonstrate the finding.
- **Impact:** potential consequences and affected security properties.
- **Mitigation:** recommended defensive controls.
- **References:** relevant documentation and research.

A collection of well-documented exercises can demonstrate practical skills and support a cybersecurity portfolio.

Respect copyright restrictions, platform rules, and disclosure requirements. Do not publish credentials, private information, or challenge solutions whose publication is prohibited.

---

## AI Security Bug Bounties

Before testing a real-world target:

1. Read the official program policy.
2. Verify that the target and vulnerability class are in scope.
3. Understand rate limits and prohibited testing methods.
4. Use only permitted accounts, data, and environments.
5. Avoid accessing or exposing other users' information.
6. Report eligible findings through the designated channel.
7. Provide reproducible evidence while minimizing potential harm.

**A vulnerability discovered in a lab does not automatically qualify for a bug bounty reward.** Each program defines its own eligibility and disclosure requirements.

---

## Contributing

The project welcomes suggestions for relevant AI security resources, particularly free or self-hostable options.

### Suggest a Resource

1. Visit the [GitHub repository](https://github.com/Arcanum-Sec/ai-sec-resources).
2. Open an issue describing the proposed resource.
3. Include its official URL and explain its relevance.
4. Provide useful details about its category, features, and availability.

### Submit a Pull Request

1. Fork the repository.
2. Clone your fork locally.
3. Add the resource to the appropriate data structure in `index.html`, following the existing format.
4. Verify the link and confirm that the resource concerns AI or LLM security.
5. Check the accuracy of its description and compliance with the project's inclusion criteria.
6. Submit a pull request for review.

Consult the repository's current contribution guidelines before submitting changes.

---

## Responsible Use

All resources must be used in accordance with applicable laws, platform policies, and authorization requirements.

- Test only systems you own or are explicitly authorized to assess.
- Use isolated environments for vulnerable applications and potentially dangerous experiments.
- Do not access, exfiltrate, or disclose other users' information.
- Protect credentials, API keys, tokens, and confidential data.
- Do not expose vulnerable lab services to public networks without appropriate safeguards.
- Follow responsible disclosure procedures when discovering vulnerabilities.
- Verify that tools and techniques are appropriate for the target environment.

The objective is to improve the security, privacy, and reliability of AI systems.

**Access to an educational resource does not grant permission to test unrelated systems.**

---

## Useful Links

- **Main Website:** https://arcanum-sec.github.io/ai-sec-resources/
- **GitHub Repository:** https://github.com/Arcanum-Sec/ai-sec-resources
- **Changelog:** https://github.com/Arcanum-Sec/ai-sec-resources/blob/main/CHANGELOG.md
- **Arcanum Information Security:** https://arcanum-sec.com/
- **Security Tools and Resources:** https://arcanum-sec.com/resources/
- **Prompt Injection Taxonomy:** https://github.com/Arcanum-Sec/arc_pi_taxonomy
- **GitHub Issues:** https://github.com/Arcanum-Sec/ai-sec-resources/issues

## Credits

The Arcanum AI Security Resource Hub is curated by **Arcanum Information Security**. The collection also relies on the developers, researchers, organizations, and communities responsible for the linked projects.

For current availability, features, installation requirements, and participation rules, consult the hub and the official documentation of each resource.

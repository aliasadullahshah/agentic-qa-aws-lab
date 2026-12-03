# The Test is Green, But the DB is Empty: Testing AI Agents on AWS

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aliasadullahshah/agentic-qa-aws-lab/blob/main/fintechbulletins_agent_qa_lab.ipynb)

Companion hands-on lab for the AWS Builder Center article:  
**[The Test is Green, But the DB is Empty: Testing AI Agents on AWS](https://builder.aws.com/content/3Mz3QX49XATkTwVneOstrSC3z00/the-test-is-green-but-the-db-is-empty-testing-ai-agents-on-aws)**

## What's Inside the Lab

Traditional pass/fail scripts break when software starts reasoning and invoking tools autonomously. This notebook demonstrates a practical **4-layer QA blueprint** tested live against [fintechbulletins.com](https://fintechbulletins.com/):

| Layer | Focus | Tools Used | API Keys Needed? |
| :--- | :--- | :--- | :--- |
| **Layer 1** | Contract-first tool schemas & direct database state checks (catching silent failures) | Pydantic, SQLite, Strands `@tool` | **No** (Demo Mode built in) |
| **Layer 2A** | Fast, zero-token deterministic UI & SECP compliance checks | Async Playwright (Chromium) | **No** |
| **Layer 2B** | Agent reasoning & tool-call trajectory evaluation | AWS Strands Agents & Strands Evals (Amazon Bedrock) | Optional (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`) |
| **Layer 2C** | Selector-free exploratory UI verification | Amazon Nova Act | Optional (`NOVA_ACT_API_KEY`) |
| **Layer 3** | Infrastructure-level default-deny sandboxing | Strands Box (`policy.dw`) | **No** |
| **Layer 4** | Continuous QA via production tracing | OpenTelemetry (`StrandsTelemetry`) + Bedrock AgentCore | Optional |

## Quick Start

1. Click the **Open in Colab** badge at the top of this page.
2. Run **Step 0** to install dependencies.
3. Run **Layers 1, 2A, and 3** right away with zero API keys required.
4. *(Optional)* Add `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_DEFAULT_REGION`, or `NOVA_ACT_API_KEY` in Google Colab's **Secrets** sidebar to run live Bedrock and Nova Act cells.

## Author

**Ali Asadullah Shah** — Senior SQA Analyst | Visiting Lecturer at FAST-NUCES | ISTQB® CTFL  
[LinkedIn](https://www.linkedin.com/in/aliasadullahshah/) · [FinTech Bulletins](https://fintechbulletins.com/)

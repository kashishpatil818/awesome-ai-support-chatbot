![AI support field guide banner](assets/banner.svg)

# Awesome AI support chatbots

A field guide to tools and research for building useful, accountable AI support. Use it to assemble a shortlist, then test against your own tickets.

![111 resources](https://img.shields.io/badge/resources-111-087f73) ![Field guide](https://img.shields.io/badge/chat%20%2F%20voice%20%2F%20RAG-field%20guide-183c46) ![Links checked 28 Dec 2026](https://img.shields.io/badge/links_checked-28_Dec_2026-087f73)

[Compare platforms](#featured-platforms) · [Directory](#directory) · [Support](#support-and-commerce) · [Voice](#voice-and-real-time-agents) · [Messaging](#whatsapp-and-messaging) · [RAG](#retrieval-and-rag) · [Open projects](#open-projects-and-deployment) · [Evaluation](#evaluation-observability-and-safety) · [Pilot](#run-a-pilot) · [Reading](#reading) · [Website](https://kashishpatil818.github.io/awesome-ai-support-chatbot/)

> **Scope:** Commercial and open projects belong here. The featured order is editorial, not a benchmark or a claim of superiority. Pricing and integrations change; confirm them with the provider.
>
Link reachability was checked on 28 December 2026 with an automated scan and manual rechecks of flagged resource URLs. That is not a product audit; destinations and features can change.

## Featured platforms

| # | Platform | Where it can fit | Strength | Limitation or pilot check |
|---|---|---|---|---|
| 1 | [Intercom Fin](https://www.intercom.com/pricing) | Support teams automating common inquiries | Offered with Intercom's helpdesk and for selected other helpdesks | Check outcome charges and seats separately; test handoff and knowledge coverage. |
| 2 | [Zendesk AI Agents](https://www.zendesk.com/in/service/ai/ai-agents/) | Teams using a connected service stack | Uses business context and can act across connected systems | Verify supported integrations and plan access; restrict and audit actions. |
| 3 | [YourGPT](https://yourgpt.ai/) | Website questions and escalation | Combines a widget, AI Studio and human handoff | Test grounding on your content and handoff behavior; check channel availability by plan. |
| 4 | [Freshdesk](https://www.freshworks.com/freshdesk/) | Teams bringing AI into service workflows | Brings AI, people and workflows together | Confirm AI capabilities, channels and limits in the selected plan; test escalations. |
| 5 | [Tidio Lyro](https://www.tidio.com/pricing/) | Small teams piloting website support | Answers common questions and can hand off to a team | AI and human conversations share plan limits; model volume before buying. |
| 6 | [Gorgias AI Agent](https://www.gorgias.com/ai-agent) | Ecommerce product and post-purchase questions | Built around store data and the customer journey | Check store integration, permissions and order-action accuracy against your policies. |
| 7 | [Ada](https://www.ada.cx/) | Enterprise customer communications | AI agents across customer service channels | Check channel coverage, integration effort and escalation on your own cases. |
| 8 | [Botpress](https://botpress.com/) | Teams building support-agent workflows | Supports routine ticket automation and human escalation | Test knowledge grounding and handoff; confirm deployment and usage terms. |
| 9 | [Voiceflow](https://www.voiceflow.com/) | Teams designing chat and voice agents | Suite to build, test and ship agents, with app and API access | Assess build effort, integrations and runtime costs; test conversational paths. |

## Reading

[Tidio alternatives and competitors](https://yourgpt.ai/blog/growth/tidio-alternatives) — a YourGPT-authored vendor comparison. Use as a starting point and verify each claim independently.

[Awesome Live Chat](https://github.com/Replyze/awesome-live-chat) — Replyze's directory of live chat and helpdesk resources; inspiration for this separate, original guide.

## Run a pilot

| Step | What to measure |
|---|---|
| Build a test set | Use anonymized, held-out tickets across simple, ambiguous and high-risk requests, including stale articles and cases requiring a person. |
| Score outcomes | Measure correctness, evidence support, safe refusal and handoff quality separately; define the denominator for resolution and deflection. |
| Bound actions | Test order, refund and account actions in non-production. Use scoped permissions, audit logs and human review for exceptions. |
| Model total cost | Include seats, AI usage or outcomes, telephony, channel fees, integration work and ongoing review. Repeat tests after material knowledge or model changes. |

## Contribute

Suggest an official URL, a specific use case and a meaningful trade-off. Disclose vendor affiliation; avoid affiliate tracking, rankings without a reproducible method and unsupported performance claims. Check the destination before submitting.


## Directory

A working map, grouped by job. A tool's inclusion is not an endorsement; evaluate data handling, license and support on your own deployment. These entries are starting points, not independent performance tests.

### Support and commerce

| Resource | Practical use and trade-off |
|---|---|
| [Help Scout](https://www.helpscout.com/) | Shared inbox and knowledge base for smaller support teams; assess AI limits and workflow fit. |
| [HubSpot Service Hub](https://www.hubspot.com/products/service) | Support operations alongside a CRM; verify service features and AI access by tier. |
| [Salesforce Service Cloud](https://www.salesforce.com/service/) | Service workflows in the Salesforce ecosystem; implementation and administration can be substantial. |
| [Kustomer](https://www.kustomer.com/) | Customer context and support workflows in one workspace; validate integrations and commercial terms. |
| [Gladly](https://www.gladly.com/) | Customer-centered service for conversation histories; assess channel and commerce fit. |
| [Zoho Desk](https://www.zoho.com/desk/) | Ticketing in the Zoho suite; compare automation and AI capabilities on the required plan. |
| [LivePerson](https://www.liveperson.com/) | Conversational customer engagement; pilot orchestration and human escalation for your channels. |
| [Front](https://front.com/) | Collaborative inbox for customer operations; audit routing and integrations before introducing automation. |
| [Forethought](https://forethought.ai/) | Support AI for triage and resolution; test against held-out tickets and current knowledge. |
| [Hiver](https://hiverhq.com/) | Shared inbox workflows around email; verify current AI features and limitations for your plan. |
| [Richpanel](https://www.richpanel.com/) | Ecommerce helpdesk and self-service; check store integration and action permissions. |
| [Re:amaze](https://www.reamaze.com/) | Ecommerce customer messaging and helpdesk; confirm supported channels and automation needs. |
| [Dixa](https://www.dixa.com/) | Omnichannel customer service workspace; evaluate routing and integration work for your stack. |
| [Crisp](https://crisp.chat/) | Website chat and shared inbox; check bot capabilities and volume limits before deployment. |
| [Klaviyo](https://www.klaviyo.com/) | Commerce customer communications platform; keep marketing and support consent separate. |
| [Seb AI](https://sebaioffical.lovable.app) | Free AI chat with no sign-up needed (free S1 Mini/S1/S1 Pro/S2/Coder/S3 models, premium S4/S4.1, Studio at /webstudio, API with tools and reasoning); test grounding and handoff before using it for support. |

### Voice and real-time agents

| Resource | Practical use and trade-off |
|---|---|
| [LiveKit Agents](https://github.com/livekit/agents) | Framework for real-time voice agents; benchmark latency and interruption behavior with your telephony path. |
| [LiveKit](https://livekit.io/) | Real-time media infrastructure for audio and video; hosting and network operations remain your responsibility. |
| [Pipecat](https://github.com/pipecat-ai/pipecat) | Framework for conversational audio pipelines; model, speech and transport choices need separate evaluation. |
| [Pipecat documentation](https://docs.pipecat.ai/) | Implementation guides for pipeline components; pin versions because APIs evolve. |
| [Vapi](https://vapi.ai/) | Voice agent platform for phone workflows; test transfers, call costs and consent in target regions. |
| [Retell AI](https://www.retellai.com/) | Voice agents for inbound and outbound calls; assess handoff and call failure handling. |
| [ElevenLabs](https://elevenlabs.io/) | Speech generation and conversational audio tools; evaluate voice quality, rights and disclosure. |
| [Deepgram](https://deepgram.com/) | Speech recognition and voice agent APIs; measure accuracy on actual accents and noisy calls. |
| [Twilio Voice](https://www.twilio.com/docs/voice) | Programmable calling documentation; account for telephony charges and regional compliance. |
| [Twilio ConversationRelay](https://www.twilio.com/docs/voice/twiml/connect/conversationrelay) | Connect a voice application to conversational logic; test latency, interruption and recovery. |
| [OpenAI Realtime guide](https://platform.openai.com/docs/guides/realtime) | Build low-latency audio interactions; review model, data and usage constraints. |
| [Amazon Connect](https://aws.amazon.com/connect/) | Cloud contact center with AWS integration; plan configuration, telephony and usage costs. |
| [Google Cloud Contact Center AI](https://cloud.google.com/contact-center/ccai) | Contact-center AI services on Google Cloud; verify integration and regional availability. |
| [Telnyx Voice API](https://telnyx.com/products/voice-api) | Programmable calling and call control; validate coverage and emergency-call requirements. |
| [Daily](https://www.daily.co/) | Real-time audio and video infrastructure; application-level agent logic must be built separately. |

### WhatsApp and messaging

| Resource | Practical use and trade-off |
|---|---|
| [WhatsApp Business Platform](https://developers.facebook.com/docs/whatsapp/) | Meta's platform documentation; understand account setup, policies and message categories first. |
| [Cloud API](https://developers.facebook.com/docs/whatsapp/cloud-api/) | Build directly against Meta's hosted WhatsApp API; your team owns integration and operations. |
| [WhatsApp Business](https://www.whatsapp.com/business/) | Entry point for business messaging products; distinguish the app from the API platform. |
| [Twilio WhatsApp docs](https://www.twilio.com/docs/whatsapp) | Integrate WhatsApp through Twilio; compare provider and Meta fees and policy requirements. |
| [360dialog](https://360dialog.com/) | WhatsApp Business Platform access and tooling; verify partner terms and technical support. |
| [Wati](https://www.wati.io/) | WhatsApp-focused customer messaging; check automation, handoff and plan limits. |
| [respond.io](https://respond.io/) | Messaging inbox and workflow platform; check channel integrations and data residency. |
| [Infobip](https://www.infobip.com/) | Communications APIs and messaging tools; validate regional coverage and pricing. |
| [Gupshup](https://www.gupshup.io/) | Conversational messaging infrastructure; review channel support and delivery reporting. |
| [Vonage Messages API](https://www.vonage.com/communications-apis/messages/) | Integrate multiple messaging channels; confirm specific WhatsApp features and fees. |
| [Sinch](https://sinch.com/) | Communications APIs for messaging and voice; compare geographical coverage and channel terms. |
| [Bird](https://bird.com/) | Customer communications platform; verify supported channels and integration requirements. |
| [Telegram Bot API](https://core.telegram.org/bots/api) | Build bot experiences on Telegram; privacy and identity assumptions differ from a support portal. |
| [Slack platform](https://api.slack.com/) | Build internal support assistants for Slack; scope bot permissions and workspace access. |
| [Microsoft Teams developer docs](https://learn.microsoft.com/en-us/microsoftteams/platform/) | Integrate an assistant into Teams; plan tenant permissions and deployment. |

### Retrieval and RAG

Retrieval can ground answers in current support material, but source permissions, chunking, freshness and citation checks matter as much as model choice.

| Resource | Practical use and trade-off |
|---|---|
| [LangChain](https://github.com/langchain-ai/langchain) | Components for language-model applications; pin dependencies and test upgrade behavior. |
| [LlamaIndex](https://github.com/run-llama/llama_index) | Data ingestion and retrieval tools for LLM applications; evaluate source connectors and access control. |
| [Haystack](https://github.com/deepset-ai/haystack) | Composable search and RAG pipelines; benchmark retrievers on your own corpus. |
| [Semantic Kernel](https://github.com/microsoft/semantic-kernel) | SDK for connecting models to application functions; constrain and audit function calls. |
| [DSPy](https://github.com/stanfordnlp/dspy) | Program and optimize LM pipelines; optimization quality depends on representative examples and metrics. |
| [pgvector](https://github.com/pgvector/pgvector) | Vector similarity search in Postgres; benchmark indexing and recall at your scale. |
| [FAISS](https://github.com/facebookresearch/faiss) | Similarity search library for dense vectors; build persistence and serving around it as needed. |
| [Chroma](https://github.com/chroma-core/chroma) | Embedding database for retrieval applications; evaluate operations, filtering and deployment fit. |
| [Qdrant](https://github.com/qdrant/qdrant) | Vector search engine with filtering; test recall, operations and access boundaries. |
| [Weaviate](https://github.com/weaviate/weaviate) | Vector database for semantic retrieval; assess resource costs and schema design. |
| [Milvus](https://github.com/milvus-io/milvus) | Vector database for similarity search; size and operate it for the intended workload. |
| [Vespa](https://github.com/vespa-engine/vespa) | Search and ranking engine; powerful retrieval configuration comes with operational complexity. |
| [Elasticsearch](https://www.elastic.co/elasticsearch) | Text and vector retrieval in a search stack; review licensing and deployment options. |
| [Sentence Transformers](https://github.com/UKPLab/sentence-transformers) | Embedding and reranking models; validate language and domain performance before use. |
| [RAG paper](https://arxiv.org/abs/2005.11401) | Foundational retrieval-augmented generation research; not a production recipe for access-controlled support. |
| [Dense Passage Retrieval](https://arxiv.org/abs/2004.04906) | Research on dense retrieval; compare against lexical and hybrid baselines on support queries. |
| [RAG survey](https://arxiv.org/abs/2312.10997) | Overview of RAG methods; use as a map rather than evidence that a technique fits your corpus. |
| [BEIR](https://arxiv.org/abs/2104.08663) | Heterogeneous retrieval benchmark; complement public scores with domain-specific queries. |
| [ColBERT](https://arxiv.org/abs/2004.12832) | Late-interaction retrieval research; consider index size and latency alongside relevance. |
| [Lost in the Middle](https://arxiv.org/abs/2307.03172) | Study of long-context position sensitivity; test ordering and context length for your model. |

### Open projects and deployment

Check the current license and hosted-service restrictions for each project; public source does not automatically mean an OSI-approved license. Self-hosting adds upkeep, security and on-call work.

| Resource | Practical use and trade-off |
|---|---|
| [Chatwoot](https://github.com/chatwoot/chatwoot) | Customer messaging and shared inbox; plan hosting, updates and channel integrations. |
| [Rasa](https://github.com/RasaHQ/rasa) | Conversational AI framework; dialogue design and training require specialist work. |
| [Dify](https://github.com/langgenius/dify) | Visual LLM application platform; review license, model providers and deployment configuration. |
| [Flowise](https://github.com/FlowiseAI/Flowise) | Visual builder for LLM workflows; secure credentials and validate flows before production. |
| [Langflow](https://github.com/langflow-ai/langflow) | Visual workflow builder; version and test flows like application code. |
| [n8n](https://github.com/n8n-io/n8n) | Workflow automation and integrations; check fair-code license terms and protect execution credentials. |
| [Typebot](https://github.com/baptisteArno/typebot.io) | Conversational form builder; test accessibility and handoff for complex support cases. |
| [Open WebUI](https://github.com/open-webui/open-webui) | Interface for model-backed chat; review authentication, data retention and license. |
| [LibreChat](https://github.com/danny-avila/LibreChat) | Multi-provider chat interface; configure access, model endpoints and logging deliberately. |
| [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) | Workspace-oriented document chat; evaluate document permissions and retrieval quality. |
| [Ollama](https://github.com/ollama/ollama) | Run supported models locally; hardware capacity and model licenses still matter. |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) | Local inference in C/C++; model selection and performance tuning are separate tasks. |
| [vLLM](https://github.com/vllm-project/vllm) | High-throughput model serving; requires suitable infrastructure and capacity planning. |
| [Transformers](https://github.com/huggingface/transformers) | Model library for inference and training; check individual model cards and licenses. |
| [LiteLLM](https://github.com/BerriAI/litellm) | Common interface and proxy for model providers; secure keys, routing and spend limits. |
| [OpenAI Python SDK](https://github.com/openai/openai-python) | Integrate OpenAI APIs into Python applications; usage and data terms are separate from SDK license. |
| [MCP servers](https://github.com/modelcontextprotocol/servers) | Reference servers for connecting tools and data; review each server's privileges before use. |
| [Bot Framework SDK](https://github.com/microsoft/botbuilder-dotnet) | SDK for building conversational applications; check project lifecycle and supported channels. |
| [Botkit](https://github.com/howdyai/botkit) | Toolkit for messaging bots; check maintenance and compatibility before selecting it. |
| [Rocket.Chat](https://github.com/RocketChat/Rocket.Chat) | Self-managed team and customer messaging; plan infrastructure and edition-specific features. |

### Evaluation, observability and safety

Automated scores are signals, not guarantees. Pair them with human review, access control tests and regression sets that reflect real customer requests.

| Resource | Practical use and trade-off |
|---|---|
| [Ragas](https://github.com/explodinggradients/ragas) | Metrics and tooling for RAG evaluation; validate automatic judgments against human labels. |
| [DeepEval](https://github.com/confident-ai/deepeval) | LLM testing framework; metrics and judge models need calibration to your task. |
| [TruLens](https://github.com/truera/trulens) | Tracing and feedback for AI applications; review what data is stored in traces. |
| [Phoenix](https://github.com/Arize-ai/phoenix) | AI observability and evaluation; redact sensitive customer content in telemetry. |
| [Langfuse](https://github.com/langfuse/langfuse) | Traces, prompts and evaluation for LLM applications; configure retention and access. |
| [promptfoo](https://github.com/promptfoo/promptfoo) | Run prompt and model evaluations; representative tests and thresholds remain your responsibility. |
| [Guardrails AI](https://github.com/guardrails-ai/guardrails) | Validation for model outputs; validators cannot replace authorization or business logic. |
| [NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails) | Programmable rails for conversational systems; evaluate false positives and bypasses. |
| [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) | Threat categories for design reviews; use with concrete controls and testing. |
| [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) | Organize AI risk management; adapt the framework to your context and obligations. |
| [OpenTelemetry](https://opentelemetry.io/docs/) | Instrument distributed systems; design privacy-safe spans and retention policies. |
| [OpenAI Evals](https://github.com/openai/evals) | Framework and examples for model evaluation; public examples are not a substitute for a private support set. |
| [HELM](https://github.com/stanford-crfm/helm) | Holistic model evaluation research; benchmark scope may not match your deployment. |
| [MLflow](https://github.com/mlflow/mlflow) | Track experiments and models; govern access to artifacts and customer-derived data. |
| [Argilla](https://github.com/argilla-io/argilla) | Human feedback and data annotation; define labeling instructions and measure agreement. |

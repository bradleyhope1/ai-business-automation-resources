# Key Files Reference Guide

Quick reference to the most important files in each repository for business automation.

---

## Claude Cookbooks

### Essential Notebooks for Business Automation:

**Agent SDK (claude_agent_sdk/):**
- `00_The_one_liner_research_agent.ipynb` - Simple research automation
- `01_The_chief_of_staff_agent.ipynb` - Strategic business assistant
- `02_The_observability_agent.ipynb` - Monitoring and debugging

**Core Capabilities (capabilities/):**
- `classification/guide.ipynb` - Categorizing content (emails, tickets, documents)
- `retrieval_augmented_generation/guide.ipynb` - Knowledge base integration
- `summarization/guide.ipynb` - Document and meeting summarization
- `text_to_sql/guide.ipynb` - Natural language database queries

**Tool Use (tool_use/):**
- Examples of connecting Claude to external systems
- Function calling patterns
- API integration examples

**Patterns (patterns/):**
- Reusable design patterns for common tasks
- Best practices for structuring prompts
- Error handling and retry logic

---

## OpenAI Cookbook

### Essential Examples for Business Automation:

**Customer Service:**
- `examples/Using_tool_required_for_customer_service.ipynb`
- `examples/How_to_build_a_tool-using_agent_with_Langchain.ipynb`

**Function Calling & Tool Integration:**
- `examples/How_to_call_functions_with_chat_models.ipynb`
- `examples/Function_calling_with_an_OpenAPI_spec.ipynb`
- `examples/Function_calling_finding_nearby_places.ipynb`

**Assistants API:**
- `examples/Assistants_API_overview_python.ipynb`
- `examples/File_Search_Responses.ipynb`

**Data Processing:**
- `examples/Data_extraction_transformation.ipynb`
- `examples/Entity_extraction_for_long_documents.ipynb`
- `examples/Parse_PDF_docs_for_RAG.ipynb`

**RAG & Knowledge Bases:**
- `examples/Question_answering_using_embeddings.ipynb`
- `examples/How_to_combine_GPT4o_with_RAG_Outfit_Assistant.ipynb`
- `examples/RAG_with_graph_db.ipynb`

**Embeddings & Search:**
- `examples/Semantic_text_search_using_embeddings.ipynb`
- `examples/Get_embeddings_from_dataset.ipynb`
- `examples/Embedding_long_inputs.ipynb`

**Structured Outputs:**
- `examples/Structured_Outputs_Intro.ipynb`
- `examples/Structured_outputs_multi_agent.ipynb`

**Batch Processing:**
- `examples/batch_processing.ipynb`
- `examples/api_request_parallel_processor.py`

**Agents:**
- `examples/Orchestrating_agents.ipynb`
- `examples/agents_sdk/` - Full agent framework examples

**Evaluation & Quality:**
- `examples/evaluation/` - Testing AI systems
- `examples/Custom-LLM-as-a-Judge.ipynb`
- `examples/How_to_use_guardrails.ipynb`

---

## OpenAI Customer Service Agents Demo

**Location:** `openai-cs-agents-demo/`

**Key Files:**
- README.md - Setup and overview
- Main implementation files showing complete customer service system
- Integration examples with business systems

**Use This For:**
- Building customer service chatbots
- Handling multi-turn conversations
- Integrating with ticketing systems
- Escalation logic

---

## OpenAI Realtime Agents

**Location:** `openai-realtime-agents/`

**Key Files:**
- Examples of voice-based interactions
- Real-time conversation handling
- WebRTC integration

**Use This For:**
- Phone automation
- Voice assistants
- Real-time customer interactions
- Low-latency applications

---

## Prompt Engineering Resources

### Interactive Tutorial (prompt-eng-interactive-tutorial/)
- Step-by-step lessons
- Interactive exercises
- Best practices for Claude

### Principles Guide (claude_prompt_engineering_principles/)
- Quick reference for core principles
- Distilled best practices
- Code-free explanations

### Comprehensive Guide (Prompt-Engineering-Guide/)
- Extensive documentation
- Research papers
- Multi-model techniques
- Advanced strategies

---

## Enterprise Evaluation Framework

**Location:** `claude-enterprise-evaluation-framework/`

**Key Files:**
- `README.md` - Comprehensive evaluation criteria
- `chapters/README.md` - Detailed assessment frameworks

**Use This For:**
- Building business cases for AI adoption
- Security and compliance assessment
- ROI calculation
- Implementation planning

---

## Quick Access Commands

### View Claude Agent Examples:
```bash
cd /home/ubuntu/ai-business-automation/claude-cookbooks/claude_agent_sdk
ls -la
```

### View OpenAI Customer Service Example:
```bash
cd /home/ubuntu/ai-business-automation/openai-cs-agents-demo
cat README.md
```

### Browse All OpenAI Examples:
```bash
cd /home/ubuntu/ai-business-automation/openai-cookbook/examples
ls -la
```

### Access Prompt Engineering Tutorial:
```bash
cd /home/ubuntu/ai-business-automation/prompt-eng-interactive-tutorial
ls -la
```

---

## Recommended Reading Order

### Week 1: Foundations
1. `claude_prompt_engineering_principles/` - Quick principles overview
2. `prompt-eng-interactive-tutorial/` - Interactive learning
3. `claude-cookbooks/README.md` - Overview of Claude capabilities
4. `openai-cookbook/README.md` - Overview of OpenAI capabilities

### Week 2: First Implementation
5. `claude-cookbooks/capabilities/classification/guide.ipynb` - Simple use case
6. `openai-cookbook/examples/Assistants_API_overview_python.ipynb` - Assistants basics
7. `openai-cs-agents-demo/` - Complete customer service example

### Week 3: Advanced Patterns
8. `claude-cookbooks/claude_agent_sdk/01_The_chief_of_staff_agent.ipynb` - Agent patterns
9. `openai-cookbook/examples/How_to_call_functions_with_chat_models.ipynb` - Tool integration
10. `openai-cookbook/examples/Orchestrating_agents.ipynb` - Multi-agent systems

### Week 4: Production & Optimization
11. `claude-cookbooks/observability/` - Monitoring
12. `openai-cookbook/examples/batch_processing.ipynb` - Cost optimization
13. `openai-cookbook/examples/evaluation/` - Quality assurance

---

## Finding Specific Solutions

### "I need to..."

**...automate email responses:**
- `claude-cookbooks/claude_agent_sdk/01_The_chief_of_staff_agent.ipynb`
- Use Claude for nuanced, context-aware responses

**...build a customer service chatbot:**
- `openai-cs-agents-demo/`
- `openai-cookbook/examples/Assistants_API_overview_python.ipynb`

**...extract data from documents:**
- `claude-cookbooks/multimodal/`
- `openai-cookbook/examples/Parse_PDF_docs_for_RAG.ipynb`
- `openai-cookbook/examples/Entity_extraction_for_long_documents.ipynb`

**...search company knowledge base:**
- `claude-cookbooks/capabilities/retrieval_augmented_generation/guide.ipynb`
- `openai-cookbook/examples/Question_answering_using_embeddings.ipynb`

**...categorize content automatically:**
- `claude-cookbooks/capabilities/classification/guide.ipynb`
- `openai-cookbook/examples/Classification_using_embeddings.ipynb`

**...generate reports or summaries:**
- `claude-cookbooks/capabilities/summarization/guide.ipynb`
- `openai-cookbook/examples/Summarizing_long_documents.ipynb`

**...query databases in natural language:**
- `claude-cookbooks/capabilities/text_to_sql/guide.ipynb`

**...integrate with business tools:**
- `openai-cookbook/examples/How_to_call_functions_with_chat_models.ipynb`
- `openai-cookbook/examples/Function_calling_with_an_OpenAPI_spec.ipynb`

**...process large volumes of data:**
- `openai-cookbook/examples/batch_processing.ipynb`
- `openai-cookbook/examples/api_request_parallel_processor.py`

**...ensure quality and safety:**
- `openai-cookbook/examples/How_to_use_guardrails.ipynb`
- `openai-cookbook/examples/evaluation/`

---

## Notes

- All paths are relative to `/home/ubuntu/ai-business-automation/`
- Most notebooks (.ipynb files) can be viewed and run in Jupyter
- README files provide context and setup instructions
- Start with examples closest to your use case and adapt


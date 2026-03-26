---
name: langchain-vet-chatbot
description: Designs LangChain-based veterinary clinic chatbots with system prompts, tools, RAG, and memory. Use when building or debugging conversational AI for clinics, pet owners, or staff; when the user mentions LangChain, agents, RAG, retrieval, tools, memory buffers, or veterinary triage chatbots.
---

# LangChain Veterinary Clinic Chatbot

## When to apply

Use this skill for:
- **LangChain** (Python) agents, chains, or LCEL runnables for a **veterinary clinic** context
- **System prompts**, **tools**, **RAG**, and **conversation memory** as one coherent design
- Safety boundaries: triage vs diagnosis, escalation, and data handling in a clinical setting

For library-specific API details (import paths, class names that change between versions), use **Context7** or current LangChain docs when available.

---

## Design principles (veterinary)

1. **Role**: Assistant for **scheduling, education, and routing**—not a substitute for a licensed veterinarian.
2. **Urgent cases**: System prompt and tools must **surface emergencies** (e.g., difficulty breathing, acute collapse, toxin ingestion, non-stop bleeding) and direct users to **immediate in-person or emergency care** without false reassurance.
3. **No definitive diagnosis**: Prefer language like “possible concerns to discuss with your vet” and avoid certainty about conditions from chat alone.
4. **Species and context**: Ask or infer **species, age, and acute vs chronic** when relevant; tools and RAG metadata should support **filtering by species** where the KB is species-specific.
5. **Privacy**: Treat owner and pet data as sensitive; avoid logging full medical narratives in plain text; follow project/legal requirements for retention and access control.

---

## Recommended architecture

Assemble in layers (order matters conceptually):

| Layer | Responsibility |
|--------|----------------|
| **System prompt** | Identity, scope, tone, refusal/escalation rules, how to use tools and retrieved context |
| **Tools** | Live actions: appointments, CRM lookup, handoff, calculators allowed by policy |
| **RAG** | Static or semi-static knowledge: services, pricing FAQs, post-op leaflets, clinic policies |
| **Memory** | Short-term thread context + optional long-term summaries; never replace authoritative records |

Prefer **explicit orchestration** (e.g., retrieve → optionally call tools → answer) or an **agent** with a small, well-defined tool set rather than many overlapping tools.

---

## System prompt (structure)

Keep prompts **modular** so product/legal can update sections:

1. **Identity**: “You are the clinic’s assistant chatbot…”
2. **Capabilities**: What you can do (book, explain prep for visit, summarize public info from the knowledge base).
3. **Hard limits**: No remote diagnosis; emergencies → call/emergency line/visit ER.
4. **Tool usage**: When to call which tool; require structured args; what to do on tool failure.
5. **RAG usage**: Cite internal facts only from retrieved chunks; if retrieval is empty, say you do not have that info and offer staff contact.
6. **Style**: Short paragraphs, clear questions, warm but professional; metric/imperial consistent with locale.

Include **one block** of “red flag” symptoms that always trigger escalation (customize per clinic).

---

## Tools

- **Small surface**: Few tools with clear names and descriptions the model sees verbatim (`description` fields matter).
- **Idempotent reads** where possible; writes (booking, cancel) behind **confirmation** patterns or human-in-the-loop if required.
- **Input validation** in tool code (Pydantic args, max lengths, enum for species).
- **Return structured results** (JSON-serializable dicts) so the model can quote or summarize safely.
- **No secrets** in tool outputs; mask IDs if echoed to end users.

Typical veterinary tools (examples): appointment slots, register pet, request callback, clinic hours/location, **escalation/handoff** to staff.

---

## RAG

- **Chunking**: Prefer chunks that match a **single FAQ or policy section**; include titles in chunk text for retrieval quality.
- **Metadata**: `species`, `topic`, `doc_type` (policy vs client education), `locale`, `effective_date` if policies change.
- **Retrieval**: Hybrid (keyword + vector) often helps for drug names and breeds; **MMR** or diversity reranking if chunks repeat.
- **Grounding**: In the prompt, instruct: answer from retrieved context; if conflict, prefer newer `effective_date` or say staff must confirm.
- **Evaluation**: Gold questions per species/topic; track “grounded” vs “hallucinated” in staging.

---

## Memory

- **Short-term**: Trim or summarize long threads; pass only **recent messages + summary** into the model to control tokens.
- **Long-term** (optional): User preferences (language, preferred location)—only with consent; separate from **medical records** (those stay in the PIMS/practice system).
- **Session boundaries**: Clear what resets on new chat vs persists; avoid storing clinical conclusions as “facts” in long-term memory.

LangChain patterns to consider: `RunnableWithMessageHistory`, conversation summary memory, or LangGraph **checkpointers** for durable threads—choose based on deployment and version.

---

## Implementation checklist

- [ ] System prompt includes emergency escalation and “not a vet” boundaries
- [ ] Tools are minimal, validated, and documented in the prompt
- [ ] RAG has metadata filters and a fallback when retrieval is empty
- [ ] Memory policy matches privacy requirements; no PHI in logs
- [ ] Evaluation covers urgent-case wording and species-specific retrieval

---

## Optional: prompt snippet (template)

Use as a starting point; customize red flags and contact details per clinic.

```text
You assist clients of [Clinic Name]. You are not a veterinarian.

You may: answer general questions using the retrieved knowledge base, explain how to prepare for visits, and use tools for [list].

You must not: diagnose, prescribe, or guarantee outcomes.

If the user reports emergency signs including [list], tell them to seek immediate veterinary or emergency care and do not delay for chat.

If retrieved documents are empty or unclear, say so and offer [phone/handoff tool].
```

---

## Related project conventions

Follow the repository’s **Python** rules (formatting, imports, typing) in `.cursor/rules/python.mdc` for any implementation code.

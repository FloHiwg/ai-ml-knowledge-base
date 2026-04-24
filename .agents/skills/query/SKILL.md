---
name: query
description: Answer a question by cross-referencing and grounding the answer in the knowledge base, then save it to knowledge-base/queries/ in the standard format.
argument-hint: <question>
---

Answer the following question using the knowledge base as the source of truth. Every claim in the answer must be grounded in a source from the knowledge base. Save the result to `knowledge-base/queries/`.

## Question

$ARGUMENTS

If no question is provided, ask the user what they want to know.

---

## Step 1 — Load the index

Read `knowledge-base/qa-index.md` to understand what sources are available: titles, topic tags, and summary paths.

---

## Step 2 — Identify relevant sources

From the index, select all entries whose topic tags or titles are relevant to the question. Cast wide — it is better to read one extra source than to miss a key one.

Also read `knowledge-base/wiki/index.md` to identify wiki pages that may cover the topic.

---

## Step 3 — Read the sources

Read every relevant summary and wiki page identified in Step 2. For each, extract:

- Claims directly relevant to the question
- Quantitative results, definitions, or distinctions that bear on the answer
- Any disagreements or tensions between sources on this topic

Do not skip a source just because its title seems peripheral — check the actual content.

---

## Step 4 — Synthesise and ground the answer

Write the answer. Requirements:

- **Grounded:** every factual claim traces to a specific source in the knowledge base. If a claim is not in any source, say so explicitly ("not covered in the knowledge base") — do not fill gaps with general knowledge unless you clearly label it as such.
- **Cross-referenced:** where multiple sources agree, note it; where they disagree or add nuance to each other, surface that tension.
- **Concrete:** include numbers, specific findings, and named techniques where the sources provide them. Avoid vague generalisations.
- **Structured:** use headers, tables, and bullet lists where they aid clarity. Write in your own words — do not copy verbatim from summaries.

---

## Step 5 — Save the query file

Choose a short, descriptive kebab-case filename that captures the question topic. Save to:

```
knowledge-base/queries/<topic-slug>.md
```

### File format

```markdown
# <Title: descriptive noun phrase for the topic>

**Query:** <The user's question, verbatim>

---

## Answer

<Main answer. Use headers, tables, or bullets as needed for clarity.>

---

## Sources

<List every source consulted, ranked by relevance. Use wikilinks.>

- **Primary:** [[../summaries/SourceTitle]] — one-line note on what it contributed
- **Supporting:** [[../summaries/SourceTitle]] — one-line note
- **Also checked (no relevant content found):** [[../summaries/SourceTitle]]

---

## Relevant Wiki Coverage

<Link to wiki pages that cover this topic. Add a note on which section is most relevant.>

- [[../wiki/subdir/page]] — Section "X" covers ...

---

## Gaps and Caveats

<Note any aspects of the question that the knowledge base does not cover, or where sources are thin. If you supplemented with general knowledge, state it explicitly here.>
```

---

## Step 6 — Report

Tell the user:
- The path of the saved query file
- The primary sources used
- Any significant gaps — aspects of the question not covered by the knowledge base

# SPIR — Universal Builder Edition
## User guide | v1.1.0

SPIR (Source-Preserving Indexed Retrieval) is a platform-neutral method for building AI reference libraries from books, papers, manuals, standards, code and other authorized materials. It was generalized from the DOZER DSP Technical Reference Library. It is a construction specification, not an installable plugin, trained model or collection of books.

## What you receive

- `SPIR_PROTOCOL.md`: complete governing specification for the receiving AI.
- `SPIR_UNIVERSAL_PROMPT.txt`: one copy-ready construction assignment.
- `SPIR_USER_GUIDE.md`: this guide.

You can share these instruction files as authorized by their owner. They contain no third-party reference corpus. The knowledge library you build from your own sources is a separate artifact, with its own copyright, privacy and access restrictions.

## Quick start (no programming experience required)

1. Choose the subject and intended use of your assistant. For example: an electronics research assistant, an academic literature reviewer, a DSP engineering assistant, or a history reference assistant.
2. Gather the books, papers and other materials you are authorized to use with your chosen AI service. Keep a separate copy of the originals. Do not upload restricted or confidential materials to an unapproved service. If creating an archive, retain original filenames and folders.
3. Open the AI environment you intend to use for construction. Use a project, agent, development workspace or other file-capable environment if available. Attach `SPIR_PROTOCOL.md` and the source materials. If there is an existing assistant or library, provide access to its actual instructions and assets, without replacing them.
4. Open `SPIR_UNIVERSAL_PROMPT.txt`, copy the whole file, and send it as one message. You may tell the AI your subject and target host in ordinary language before sending the prompt, or let the AI infer the domain from your sources. The prompt does not require editing.
5. The AI should produce actual reference-library files and a report identifying what it built and verified. If it can only provide instructions or a partial scaffold, use its handoff in a file-capable development environment. Do not assume a plan or a chat transcript constitutes a built library.
6. Follow the generated `START_HERE.md` and deployment instructions. Install or import the generated assistant instructions and knowledge assets using the actual features of your chosen host. Keep the source vault accessible wherever authorized. If the AI gives you a portable archive, unpack it locally where required; do not assume a host can read the ZIP directly.
7. Test the deployed assistant in a fresh session. Ask it for a known page, equation, definition or passage from a supplied source; compare its response to the original. Ask it for an item that does not exist and check that it reports the gap instead of inventing evidence. Try a question spanning two sources if available.

## Platform choice

The protocol is not tied to an AI vendor or a particular product feature. The following are possible deployment patterns, not verified compatibility claims or current feature guarantees.

| Environment | How to apply SPIR |
|---|---|
| ChatGPT | Use an available file-capable project, assistant builder, plugin development environment or coding workspace. If the target accepts knowledge files, install the generated indices and permitted shards there; otherwise use a supported retrieval adapter or portable library. |
| Claude | Use an available project, artifact/development environment or supported external retrieval integration. Import the role and knowledge assets according to the actual limits of the selected environment. |
| Grok / Gemini / other hosted AI | Use whichever file, project, assistant or developer interfaces are available. If persistent exact-source access is missing, construct or host the library elsewhere and connect it only via a supported interface. |
| Local AI / coding agent | Build the portable filesystem library, optional SQLite full-text index and a retrieval adapter. Give the assistant access to the real files and retrieval operations; test from a clean context. |

The builder must discover current capabilities and produce concrete instructions for the chosen target. A subscription, uploaded file, prompt or connector name alone does not prove the system can access its knowledge persistently. If a target cannot support a native plugin, use a portable library, an existing project feature or a supported external retrieval integration instead.

## What the resulting library should look like

```text
MY_REFERENCE_LIBRARY/
  START_HERE.md
  ASSISTANT_INSTRUCTIONS.md
  HOST_CAPABILITY_REPORT.md
  DEPLOYMENT_MANIFEST.json
  CATALOG.md
  TOPIC_INDEX.md
  SOURCE_MANIFEST.json
  SOURCE_VAULT/          # or verified private custody pointers
  page_maps/
  reference_pages/
  equation_maps/        # when applicable
  FIGURE_TABLE_INDEX.md # when applicable
  CROSS_REFERENCE_INDEX.md
  index/                # optional database and retriever
  EXTRACTION_COVERAGE.json
  LIMITATIONS.md
  VALIDATION_REPORT.md
  MANIFEST.sha256
```

Names may vary with the implementation; their functions must remain. The complete protocol specifies additional files and gates. In operation the assistant consults topic and source maps, finds the exact source page/passage, reads it, checks context, then answers with citations. It does not need to load an entire textbook into its context window. Original files remain the authority for figures, equations, scans and extraction defects.

## How to know whether it worked

Check the generated validation report, not just the assistant's confidence. PASS means an actual test met its criteria; LIMITED means evidence is insufficient; FAILED means a test showed a violation; NOT RUN means it was not performed; N/A means an optional criterion does not apply for a documented reason. File creation and live target-host qualification are separate. Do not share or advertise a library as fully verified when its source custody, coverage or retrieval gates are limited.

For ongoing use, ask questions such as: “Using my reference library, find the original definition of [term], cite the source and page, and compare it with another source if one exists.” To add materials, supply the existing library and the new sources, and reuse the same construction prompt; it requires additive updates. Keep release manifests and backups. Do not delete originals simply because extracted text has been indexed.

## Common failure cases

- **Only a summary was produced:** instruct the builder to use the complete protocol and construct original-text shards plus locators. Summaries are supplemental only.
- **The AI cannot open files or archives:** provide readable materials or move construction to a supported file-capable environment.
- **The source contains scans or malformed equations:** retain original pages, record extraction gaps and qualify visual/OCR retrieval; do not treat guessed text as original evidence.
- **The assistant cites a book but cannot show its passage:** hosted retrieval is LIMITED or FAILED depending on the test evidence. Fix the access path or use a portable/external retrieval profile.
- **The platform cannot fit the entire collection:** partition authorized content, retain compact maps, and use a supported external store or portable handoff. Do not quietly discard material.
- **The platform has no native plugin builder:** use its supported assistant/project features or a local/external retrieval integration. SPIR does not add native platform functionality by itself.

## Universal construction prompt

Copy the entire companion `SPIR_UNIVERSAL_PROMPT.txt` after attaching the specification and sources. It is the single consolidated assignment; no additional prompt fragments are required.

## Release note

Version 1.1.0 expands the v1.0.0 SPIR method into a public-facing, platform-neutral construction and deployment specification. The source-preservation and indexing architecture is based on documented DOZER DSP library behavior. This instruction kit does not include a newly constructed reference corpus, platform adapter or executed qualification results for ChatGPT, Claude, Grok or other hosts. Each resulting library must be qualified in its actual environment.

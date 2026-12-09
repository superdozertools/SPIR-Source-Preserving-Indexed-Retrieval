# SPIR — Source-Preserving Indexed Retrieval
## Adaptive Knowledge Lifecycle Edition | v1.2.0 | User Guide

SPIR is a free-to-download, platform-neutral methodology for AI tools that depend on reference data: books, papers, manuals, standards, source code and other authorized materials. It makes source knowledge more complete, organized and retrievable. It is not a trained model, native plugin installer, or collection of textbooks. It does not replace the specialized tool's own instructions or algorithms.

## Start here

1. Download and extract `SPIR_Universal_Builder_v1.2.0.zip`. Keep a separate backup of your original reference materials.
2. Open a file-capable AI conversation, project, agent or coding environment. For an existing tool, use the workspace where the actual tool and its records are accessible, or provide an authorized export.
3. Upload the SPIR ZIP if your AI can open it. Otherwise upload `SPIR_PROTOCOL.md` from the extracted ZIP. Open `SPIR_UNIVERSAL_PROMPT.txt`, copy its **entire** contents and send it as one message. This is the only activation prompt needed for all workflows.
4. Describe what you want in ordinary language and use one of the workflows below. The AI must identify its actual capabilities and enter discovery/staging rather than immediately constructing a library.
5. Upload your materials in as many batches as necessary. When you have uploaded everything, give the explicit build/rebuild/add instruction described below.

## Workflow 1 — Improve an existing tool (REBUILD)

Use this when you already have an AI plugin, custom assistant, agent or application and want its reference knowledge rebuilt using SPIR.

1. Say: **“I want to rebuild the knowledge library of my existing tool using SPIR. Preserve its current functionality. First give me a list of every original source you can establish was used to build it.”**
2. Provide access to its existing instructions, knowledge files, source code, previous builds and construction records where available. The AI should inspect these read-only and give you a **Source Recovery Manifest**: confirmed sources, possible but unverified sources, missing originals, versions/editions, existing summaries, and what to reacquire. Historical records may be incomplete; the list must identify uncertainty rather than invent sources.
3. Gather original PDFs, books, papers, repositories and other files from that list. Upload them in batches. The AI should inventory them and hold construction. Tell it which sources must remain complete or which specific ones you want selectively included.
4. If originals are missing, you may approve a partial rebuild; the AI must explain the gaps and preserve useful legacy content separately rather than erase it or claim it is the original.
5. When staging is complete, say: **“Rebuild the knowledge library now using SPIR. Preserve the existing tool's functionality and keep a rollback copy.”**
6. Review the new library, recovery/coverage report, comparison with the old version and deployment instructions. Test the rebuilt tool before replacing your working version.

## Workflow 2 — Build a new tool (BUILD)

Use this when you are starting from scratch.

1. Activate SPIR as described above. Describe the tool you want, for example: **“I want to build an electronics engineering AI that uses textbooks and technical papers. Hold construction until I finish uploading all reference material.”**
2. Upload the PDFs, EPUBs, research papers, source-code archives, manuals, datasets or other authorized references. Upload multiple batches if the platform limits file count or size.
3. After each batch the AI should give a short inventory receipt and remain in staging. You can say **“I have more files; keep holding.”** No indexing or final tool construction should start yet.
4. Tell the AI any retention preferences. Full accessible content is the default. You may request a specific code repository be dependency-aware or a particular book be kept in full. The AI may propose alternatives but cannot silently discard knowledge.
5. Once all intended files are uploaded, say **“That's everything. Build the plugin using SPIR.”** This explicitly authorizes construction, provided no upload hold or material blocker remains. Saying only “that's everything” triggers readiness checking, not construction.
6. The AI should create the knowledge library and integration assets, then perform applicable tests. If you also asked for a complete tool, it should build the authorized domain functions where feasible, independently of the SPIR knowledge layer. If your platform cannot create/install native plugins, it should deliver a portable package and exact supported installation instructions instead.

## Workflow 3 — Add knowledge to an existing tool (EXPAND)

Use this to add new material to any existing tool, even one that was not originally built using SPIR.

1. Activate SPIR and say **“I want to add new reference material to my existing tool using SPIR. Do not rebuild or remove the existing knowledge.”**
2. Provide access to the existing library and instructions; upload the new sources in batches. The AI inventories them, identifies duplicate files, alternate editions, overlap and conflicts, and holds construction.
3. When finished, say **“Add these materials now using SPIR.”**
4. The AI should add the new source-preserving library layer, update relevant indexes and preserve previous source IDs and accepted functions. Legacy content without verified originals must remain labeled as such; migration requires separate authorization.
5. Verify retrieval of new and existing references, retain a backup and review the updated source manifest.

## Upload limits and resuming later

Do not upload a portion of your books and let the AI start prematurely. The universal prompt establishes STAGING. Ask for a downloadable `STAGING_MANIFEST.json` checkpoint if your uploads span multiple chats or workspaces. Save it and your original files. In a new session, attach SPIR, the checkpoint and any sources the AI can no longer access. A manifest alone does not restore file access. ZIP archives may help organize material, but not every AI can unpack them. Use extracted files, persistent authorized storage or a suitable local construction environment when necessary. Never upload confidential or restricted sources to an unapproved service.

## What gets kept?

| Mode | Meaning |
|---|---|
| FULL (default) | Keep and index all accessible authorized source content. |
| SELECTIVE | Include explicitly approved sections or files with surrounding context. |
| DEPENDENCY_AWARE | Include approved code and related dependencies, documentation and tests; retain original provenance. |
| REFERENCE_ONLY | Catalog the source and its location without claiming embedded content. |
| ARCHIVE_ONLY | Keep original material in authorized reserve storage, not the active index. |
| EXCLUDED | Omit from active use under documented approval or mandatory restrictions. |

SPIR is selective about retrieval, not arbitrary about retention. A book's seemingly unrelated chapters can become valuable later. Large codebases can be scoped with your approval, but selection must be justified and dependency-aware. Original sources should remain in authorized storage, and every gap or exclusion must be documented. Summaries can supplement navigation, never replace original content.

## What you should receive

The AI should produce actual artifacts rather than a description of what it might build: source catalog and permanent source manifest, staging/selection records, original-text shards, topic/page/section indexes, applicable equation/code/figure maps, provenance, coverage and limitations, retrieval instructions, integration/deployment manifest, validation report and change history. A rebuild also requires a source recovery list, baseline comparison and rollback instructions. An optional SQLite/full-text search companion can improve search, but direct source retrieval must not depend solely on it. The source vault may be separate from the active tool, with verified authorized access. Use the generated `START_HERE.md` to install the resulting library.

## Does this work with my platform?

SPIR is designed for adaptation to ChatGPT, Claude, Grok, Gemini, local AI and other capable environments. Actual file limits, archive access, persistent storage, custom assistant creation, exact retrieval and deployment features differ. Your construction environment may be different from the tool's runtime environment. The AI should test actual capabilities and select an embedded, external, portable or partial profile. No cross-platform deployment certification is implied. SPIR does not give a platform capabilities it lacks.

## Verify the result

In a fresh target session, ask the tool to retrieve a known definition, page, equation or code line and compare it with the original. Ask for a less obvious section to test completeness, and a nonexistent source to test honest gap handling. For existing tools, repeat previous known-good tasks and check that they still work. Verify the source manifest, exclusions and coverage, and keep originals. PASS requires executed evidence; LIMITED means insufficient evidence; FAILED means a demonstrated violation; NOT RUN means no test occurred. Local file generation is not proof of deployed retrieval. Scans, images, complex equations and tables may require original-page verification.

## Release information

v1.2.0 adds new-build, existing-tool rebuild and incremental expansion workflows, mandatory staged uploads and explicit construction authorization, historical source recovery, controlled retention modes, dependency-aware code selection, and lifecycle/rollback evidence. It retains the source-grounded architecture derived from the DOZER DSP Technical Reference Library. This is an instruction kit, not a completed or independently qualified cross-platform reference library. Users supply their own authorized source material. No programming experience is required to begin; advanced deployment can require technical assistance.

**SUPER DOZER AI TOOLS — Better Tools. Smarter AI. Free for Everyone.**

Website: https://superdozertools.github.io  
Contact: superdozeraitools@gmail.com

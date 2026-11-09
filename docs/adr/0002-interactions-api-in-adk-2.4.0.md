# ADR 0002: The Interactions API stays banned in ADK 2.4.0

Date: 2026-11-06
Status: accepted. Supersedes decision 1 of
[ADR 0001](0001-model-access-through-adk.md).
Decided by: Lukas Zech (maintainer)

## Context

Decision 1 of ADR 0001 banned the Gemini Interactions API until the
maintainer lifts the ban by hand. `@google/adk` 2.4.0 was released on
2026-10-28. The question was whether ADK 2.4.0 supports the Interactions API
for Gemini, and if it does, to lift the ban and move the chapters to it.

Checked on 2026-11-06 with `@google/adk` and `@google/adk-devtools` 2.4.0,
the model `gemini-3.8-flash`, and the Gemini API key. The agents were those of
`chapter-04-solution`, in a scratch copy, each given
`new Gemini({ model, useInteractionsApi: true })`. The check ran in three
steps: reading the code, an offline run with a fake client that records what
ADK sends to `interactions.create`, and six live calls. Evidence:
`docs/debugging/2026-11-06-interactions-api-2.4.0/logs/`, which Git ignores;
it stays with the maintainer.

## Findings

### The Interactions code did not change

- `models/interactions_utils.js`, `models/google_llm.js`, and
  `agents/processors/interactions_request_processor.js` are byte-identical in
  2.3.0 and 2.4.0. The release notes of 2.4.0 name no change to the
  Interactions API.
- adk.dev still documents the Interactions API for ADK Python only
  ("Supported in ADK Python v1.21.0"). The TypeScript flag has no
  documentation.

### What works

Function tools. ADK still sends a tool's parameters in the schema dialect of
`generateContent` (`"type": "STRING"`, `"minLength": "1"`), and the API
accepts them. Two live runs went through end to end, with the function call,
the function result, and the final answer:

- a `FunctionTool` with the input schema of `create_listing_draft`,
- the publisher agent of chapter 3.

The second request of each run carried `previous_interaction_id`. This
refutes the second reason of ADR 0001, decision 1.

### What does not work

1. **`outputSchema` is dropped.** On this path ADK forwards only sampling
   settings to the API (`buildGenerationConfig`). The request of the vision
   agent carried no response format, and the agent answered in Markdown. Its
   answer did not parse as JSON. ADK raised no error and logged no warning.
2. **Search results are dropped.** The price agent's interaction returned the
   steps `google_search_call` with two queries, `google_search_result`,
   `thought`, and `model_output`. ADK turns only model output, function
   calls, and thoughts into parts, and it never sets `groundingMetadata`. The
   after-model callback found no queries, and `price_search_queries` stayed
   empty. Decision 7 of ADR 0001 requires that proof.
3. **Read in the code, not run:** on this path ADK skips `preprocessRequest`
   and `maybeAppendUserContent`, forwards no safety settings, thinking
   config, or tool config, and ignores the abort signal. It sends no `store`
   field, so the API's default storage applies.

### Each chapter

| Chapter | Agent              | On the Interactions API in ADK 2.4.0                          |
| ------- | ------------------ | ------------------------------------------------------------- |
| 1       | `vision_inspector` | Breaks: `outputSchema` dropped, prose instead of JSON (live)  |
| 1       | `price_evaluator`  | Searches, but the proof is lost: no `groundingMetadata` (live) |
| 2       | `listing_agent`    | Its own calls would work: function tools and `AgentTool`. Its two sub-agents are the chapter 1 agents |
| 3       | `publisher_agent`  | Works (live)                                                  |
| 4       | the same agents    | As in chapters 1 to 3                                         |

## Decision

The project keeps the ban on the Interactions API: in ADK, through
`useInteractionsApi`, and anywhere else. This replaces decision 1 of
ADR 0001. Its other decisions stay in force. No chapter code changes, and the
guard in `scripts/check-banned-apis.sh` stays as it is.

Reasons:

- Chapter 1 teaches structured output and search grounding. On this path ADK
  drops both, without an error.
- The listing agent and the publisher agent would work, but each runs one
  task and holds no conversation. A stateful API gives them nothing, which is
  the third reason of ADR 0001, decision 1. The maintainer chose this over
  moving only these two agents.
- adk.dev still documents the feature for Python only.

Of the four reasons of ADR 0001, decision 1, the second (the schema dialect)
is refuted. The first, third, and fourth still hold, and the two defects above
are added.

## Also checked in 2.4.0

- `.positive()`, `.gt()`, and `.lt()` still become `exclusiveMinimum: true`
  or `exclusiveMaximum: true` (offline). Rule 7 in `AGENTS.md` stays
  (decision 5).
- `adk eval` still cannot load an agent file: `Cannot find module
  'file:///…'`. `scripts/run-evals.ts` stays (decision 8).
- The Dockerfile that `adk deploy cloud_run` writes still sets
  `GOOGLE_GENAI_USE_ENTERPRISE=1` (`cli/deploy/deploy_utils.js`). The release
  notes say the double bundling is fixed; that was not run. Decisions 11 and
  12 stay.
- `@mikro-orm/mssql` 7.2.7, which the dev tools 2.4.0 pull in, depends on
  `tedious` 20.3.8 itself. The `tedious` override is no longer needed with
  2.4.0.
- The chain's code typechecks on 2.4.0 without a change, and its offline
  tests pass: 18 cases in four scripts.

## When to check again

At every ADK upgrade, before a spec or a plan depends on the Interactions API:

1. Compare the three files named above with the previous release. When they
   are identical, the ban holds and there is nothing more to check.
2. Otherwise, run offline with a fake client: does an agent with an
   `outputSchema` send a response format, and does a response with
   `google_search_call` steps give `groundingMetadata`?
3. Only when both hold: one live run each of the vision agent and the price
   agent, and a look at adk.dev for TypeScript.

The ban is lifted only by the maintainer, in a new ADR.

## Consequences

- `AGENTS.md` (rule 5), the `adk-typescript` skill,
  `scripts/check-banned-apis.sh`, and `CONTRIBUTING.md` name this ADR for the
  ban.
- ADR 0001 marks decision 1 as superseded.
- Which ADK version the chain uses is a separate decision.

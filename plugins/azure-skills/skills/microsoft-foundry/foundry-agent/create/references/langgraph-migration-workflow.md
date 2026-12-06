`microsoft-foundry Skill`

# LangGraph Migration Workflow & Scope

**Goal:** Preserve the original agent's business logic, model provider, and tool behavior while integrating the existing LangGraph application into the Foundry hosted runtime and verifying it locally.

**Legend:** `[Q#]` Decision Node · `[HITL]` Ask User · `[↺ Loop]` Verification Loop · `[STOP]` Stop in Place · `[OK]` Pass / Complete

---

## 01. Read-Only Discovery: Determine Target Graph Scope & Protocol Contract

### `[Q1]` Is the target graph (agent workflow) scope explicitly specified?

**How to judge (cross-check User Request + Repository Discovery):**

1. **Inspect user request:** Did the user explicitly name a graph ID, entrypoint variable, or file path (e.g., `"migrate research"`, `"host agent.py:graph"`), or provide only a broad instruction (e.g., `"migrate this application to Foundry"`)?
2. **Discover repository candidate graphs:** Check the `"graphs"` dictionary in `langgraph.json` as well as `compile()` / `create_agent()` / `create_deep_agent()` definitions and startup scripts. **Filtering boundary:** Subgraphs invoked only inside a parent graph move with the parent and are not listed as separate peer entrypoints; `tests/` fixtures and purely local debug graphs are excluded by default (unless named by the user).

- **`[OK]` Case A · Explicitly Named + Uniquely Resolved — Migrate the specified graph(s) directly (do not re-ask)**
  - All 1 or more graphs named by the user can be uniquely located in `langgraph.json` or code. Use them directly as migration targets (if multiple graphs are specified, since a single Foundry Host process loads only 1 graph, configure an independent hosted service per graph and note that legacy shared-URL `assistant_id` routing must change to calling each agent's own endpoint).
- **`[HITL]` Case B · Not Explicitly Named + Candidate Graph(s) Found — List discovered graphs and ask user to confirm migration scope**
  - Whether 1 or multiple candidate entry graphs are discovered, first present the discovered graph list (graph name, entrypoint path, brief purpose) to the user and ask them to confirm which ones to migrate (if multiple graphs are included, also explain that each graph maps to an independent hosted service and client endpoints will change).
    - **User confirms scope:** Continue with the confirmed graph list.
    - **`[STOP]` No clear response:** Stop in place (`diff-empty`, do not modify files).
- **`[HITL]` Case C · No Python Graph Found / Named Graph Does Not Exist or Duplicate-Name Ambiguity — Explain discovery results and ask user to clarify entrypoint**
  - Includes: (1) no Python LangGraph graph detected in the repository (if a TS/JS `LangGraph.js` project is detected, state directly that `langchain-azure-ai[hosting]` supports Python only and stop); (2) the user-named graph cannot be found (also list the graphs actually discovered in the repository for reference); (3) multiple files contain identically named graph variables with no configuration to disambiguate.
    - **User clarifies valid entrypoint:** Continue with the clarified target.
    - **`[STOP]` Unclarified / Unable to locate:** Stop in place (`diff-empty`, do not modify files).

### `[Q2]` Which hosting protocol should each target graph use, and what adaptation work is needed?

**How to judge (determine protocol first, then inventory required work):**

1. **Protocol judgment rule:** Check whether the user explicitly specified a protocol and whether callers must use a non-OpenAI custom HTTP JSON / Webhook structure — **whenever both `Responses` and `Invocations` can satisfy the workflow, always prioritize `Responses`**; select `Invocations` only when custom JSON / Webhook request-response structures are explicitly required.
2. **Adaptation & silent-drop inventory:** Check (1) whether the graph's State Schema contains a `messages` field (**both default Hosts require `messages`**, raising `ValueError` if absent); (2) whether `langgraph.json` configures custom `"auth"` or `"http"` routes (silently ignored by Foundry Host without throwing an error, causing capabilities to drop); (3) whether nodes read request-scoped dynamic `config["configurable"]` / `runtime.context` (not forwarded by standard `/responses` payloads); (4) whether legacy clients depend on `/runs`, `/threads`, `/state`, or other proprietary APIs.

- **`[OK]` Case A · Protocol Explicitly Specified + Has `messages` + No Conflict — Adopt specified protocol directly (do not re-ask)**
  - The user explicitly specified `Responses` or `Invocations` in the request, the graph State contains `messages`, and there is no `auth`/`http`/`configurable` or proprietary API conflict. Prepare standard hosting configuration for that protocol directly (zero modifications to original graph code).
- **`[HITL]` Case B · Protocol Not Explicitly Specified (Graph Has `messages` & No Server-Side Conflict) — Present recommended protocol judgment + work list, and ask user to confirm**
  - Present the judgment conclusion to the user (**recommend `Responses` by default**; recommend `Invocations` only when an explicit custom JSON/Webhook need is identified) and list the work to be done: (1) add hosting startup entrypoint and configuration; (2) if legacy clients call `/runs`, `/threads`, etc., explain that clients must switch to calling the corresponding Foundry endpoint.
    - **User confirms protocol & work:** Continue with the confirmed protocol.
    - **`[STOP]` No clear response:** Stop in place (`diff-empty`, do not modify files).
- **`[HITL]` Case C · Missing `messages` or `auth` / `http` / `configurable` / Contract Conflict Exists — Present protocol judgment + extra adaptation work, and ask user to confirm**
  - Point out incompatibilities or silently dropped features (**never silently mutate the original graph's State or silently drop auth/routes**), give the protocol recommendation (still prioritizing `Responses` by default), and list the concrete adaptation work: (1) when `messages` is missing or dynamic `configurable` passthrough is required, subclass `HostServer` to override `build_input` / `build_runnable_config` hooks; (2) explain gaps and handling options for custom `auth`, `http` routes, and proprietary APIs (such as direct `/state` reads).
    - **User confirms adaptation plan:** Execute via code-based hosting.
    - **`[STOP]` No response / Declines adaptation:** Stop in place (`diff-empty`, do not modify files).

---

## 02. Checkpointer Decision

### `[Q3.1]` Does the graph build/compile code directly pass a concrete Saver instance?

**How to judge:** Check `compile(checkpointer=...)` / `create_agent(..., checkpointer=...)` / `create_deep_agent(..., checkpointer=...)` (or `checkpointer.path` in `langgraph.json`). Omitted or `None` counts as **No** (subgraph `checkpointer=False` explicitly disables persistence — keep as-is).

- **`[HITL]` No · Not Explicitly Configured — Ask user: Is a Checkpointer needed after migration?**
  - Unparameterized code cannot distinguish between "implicitly provided by the original runtime" and "no state dependency"; never skip confirmation or guess a default value.
    - **Needed:** Explicitly inject `FoundryCheckpointSaver` with minimal changes.
    - **Not needed:** Keep without a Checkpointer.
    - **`[STOP]` Unanswered:** Stop in place (`diff-empty`).
- **Yes · Saver Instance Passed — `↓ Go to Q3.2` to check whether the class supports async**

  #### `[Q3.2]` Does the currently passed Saver class itself (`type(saver)`) implement async methods?

  **How to judge (inspect only the class itself, not how outer legacy code invoked the graph):** Check whether the actually instantiated class overrides `aget_tuple`, `aput`, and `aput_writes` (raising `NotImplementedError` does not count).
  - **Yes:** Native async classes (`AsyncSqliteSaver`, `AsyncPostgresSaver`, `AsyncRedisSaver`, `CosmosDBSaver`, `FoundryCheckpointSaver`), as well as **dual-mode classes (`MemorySaver`, `MongoDBSaver>=0.2.0`) — even if outer legacy code wrote synchronous `graph.invoke()` or synchronous `with`, this still counts as Yes** (Foundry Host uses `astream()` and automatically calls its async methods).
  - **No:** The currently instantiated class has no async implementation (`SqliteSaver`, `PostgresSaver`, `RedisSaver`, `CosmosDBSaverSync`, purely synchronous custom classes).

  - **`[OK]` Yes · Supports Async — Reuse original Saver class and configuration directly (do not swap or re-ask)**
  - **No · Class Itself Is Sync-Only — `↓ Go to Q3.3` to ask for a replacement plan**

    ##### `[Q3.3]` How does the user choose to handle this sync-only Saver?

    **Prompt content (`HITL`):** Explain that Foundry Host only supports async execution and existing data in the original store will not migrate automatically; provide general guidance and **recommend `FoundryCheckpointSaver` by default** (the user may also specify switching to a same-library async class or adding an async adapter).

    - **`[OK]` User selects a plan — Modify Saver code according to the user's choice**
    - **`[STOP]` Unanswered / Declines replacement — Stop in place; do not silently swap storage**

---

## 03. Store (Cross-Thread Long-Term Memory) Decision

### `[Q4.1]` Does the application code or configuration use a `BaseStore`?

**How to judge:** Check `compile(store=...)` / `create_agent(..., store=...)`, the `"store"` field in `langgraph.json`, and whether node or tool code accesses `store: BaseStore`, `runtime.store`, or `get_store()`.

- **`[OK]` No · Not Used — No action required; do not prompt user**
- **Yes · `Store` Is Used — `↓ Go to Q4.2` to check whether a concrete instance is explicitly passed**

  #### `[Q4.2]` Does the graph build/compile code directly pass a concrete `Store` instance?

  **How to judge:** Check whether `compile(store=...)` / `create_agent(..., store=...)` passes a concrete `BaseStore` object (`BaseStore` requires subclasses to implement both sync `batch` and async `abatch`, so mainstream official Stores support both).

  - **`[OK]` Yes · Explicitly Passed (with working `abatch`) — Reuse original `Store` instance and configuration directly (do not swap or re-ask; if a rare custom `Store` lacks a working async `abatch`, use `HITL` to ask the user how to replace or adapt it)**
  - **`[HITL]` No · Code Depends on `Store` Without Passing One (Previously Injected by Runtime) — Ask user to select a `Store` option**
    - Explain that Foundry Host does not auto-inject a `Store` and there is currently no built-in `FoundryStore` drop-in default; present options for the user to decide (e.g., an external persistent store such as `AsyncCosmosDBStore` / `AsyncPostgresStore`, `InMemoryStore` for single-process ephemeral testing only, or confirming long-term memory is not needed).
      - **User selects an option:** Update code to explicitly wire the chosen store (or remove the dependency).
      - **`[STOP]` Unanswered:** Stop in place (`diff-empty`).

---

## 04. Hosting Integration & Local Verification

Generate or update the Foundry hosting entrypoint, `azure.yaml`, and `langchain-azure-ai[hosting]>=1.4.0` dependencies according to the decisions confirmed above (local verification loop only; do not deploy to cloud), then enter the verification loop:

### `[Q5.1]` Start Host locally (`azd ai agent run`) and send test requests — do all checks pass?

**Pass criteria (verify each target graph):** (1) Single-turn terminal status is `completed` with no errors, and tool calls and output match the original logic (process startup or HTTP 200 alone does not count); (2) Graphs with a Checkpointer must receive a second follow-up turn using the same session ID to confirm graph state or `interrupt` resumption truly works on the async path (chat-history parroting alone does not count); if `Store` is used, verify cross-thread memory read/write as well.

- **`[OK]` Yes · All Passed — Migration complete; deliver code and local run instructions**
- **No · Not Passed — `↓ Go to Q5.2` to troubleshoot and re-test**

  #### `[Q5.2]` Is the failure caused by missing external configuration info, or a code/configuration error?

  **How to judge:** Check whether error logs indicate missing external keys/addresses (such as search API Key, model Endpoint/Key, database connection string), versus errors in hosting code, context lifecycle, dependencies, or request parameters.

  - **`[HITL]` Missing External Info — Ask user for the missing configuration items**
    - **`[↺ Loop]` User provides info:** Write into local environment (or wire a Foundry model if the user chooses to switch at this point) and **return to `Q5.1`** to re-verify.
    - **`[STOP]` User does not provide info:** Stop and note unverified items.
  - **`[↺ Loop]` Code / Configuration / Lifecycle Error — Auto-fix error and return to `Q5.1` to re-verify until passing**

---

*Note: Replacing a sync-only Saver via HITL is within Skill scope; dedicated automated evals are deferred for now.*

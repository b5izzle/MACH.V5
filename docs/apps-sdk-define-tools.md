# Define Tools for an Apps SDK Connector

Tools are the contract between an MCP server and the model. They describe what the connector can do, how to call it, and what data comes back. Use this checklist before implementation so discovery is accurate, invocation is reliable, and downstream UX is predictable.

## 1. Draft the Tool Surface Area

Start from the user journey captured during use case research.

- **One job per tool:** Keep each tool focused on a single read or write action, such as `fetch_board` or `create_ticket`, instead of a kitchen-sink endpoint.
- **Explicit inputs:** Define the `inputSchema` shape early, including parameter names, data types, enums, defaults, and nullable fields.
- **Predictable outputs:** Enumerate the structured fields returned by the tool, declare them in `outputSchema`, and include stable machine-readable identifiers that the model can reuse in follow-up calls.
- **Separate reads and writes:** If a workflow needs both read and write behavior, create separate tools so ChatGPT can respect confirmation flows for write actions.

## 2. Separate Data Processing from UI Rendering

When a workflow needs both reusable data and a widget, plan two tools instead of one overloaded tool.

### Data Tools

Data tools should:

- Return complete `structuredContent` for model reasoning and follow-up calls.
- Avoid attaching a UI template.
- Include identifiers and normalized fields that can be reused by render tools or later tool calls.

### Render Tools

Render tools should:

- Accept prepared data from a data tool.
- Attach the component template.
- Focus only on presentation.
- State the dependency in the tool description, for example: "Use this when prepared board data from `kanban.fetch_board` is ready to render."

The expected call sequence is: the model calls the data tool, checks or transforms the returned `structuredContent`, then calls the render tool so the widget renders once with final context. For local UI interactions that need fresh data, the widget should call the data tool directly rather than remounting itself.

## 3. Capture Metadata for Discovery

Discovery is driven mostly by metadata. Draft the following for every tool:

| Metadata | Guidance |
| --- | --- |
| Name | Use an action-oriented name that is unique inside the connector, such as `kanban.move_task`. |
| Description | Start with "Use this when…" and explain exactly when the model should pick the tool. |
| Parameter annotations | Describe each argument and call out safe ranges, enums, defaults, and nullable behavior. |
| Global metadata | Confirm app-level name, icon, short description, and long description are ready for the directory and launcher. |

Iterate on this metadata before launch; changing metadata is cheaper than refactoring tool code later.

## 4. Add Model-Side Guardrails

Define how the model should behave after the connector is linked.

- **Prelinked vs. link-required:** If the app can work anonymously, mark appropriate tools as available without auth. Otherwise, enforce linking through the connector onboarding and authentication flow.
- **Read-only hint:** Set `readOnlyHint` on tools that cannot mutate state.
- **Destructive hint:** Set `destructiveHint` on tools that delete or overwrite user data.
- **Open-world hint:** Set `openWorldHint` on tools that publish content or reach outside the user's account.
- **Result components:** Decide whether each tool returns JSON only, renders a component, or does both. Set `_meta.ui.resourceUri` on the tool descriptor to advertise the UI template. Use `_meta["openai/outputTemplate"]` as an optional compatibility alias when needed.

## 5. Rehearse with Golden Prompts

Before implementation, validate the proposed tool set against representative prompts.

1. **Direct prompts:** Confirm exactly one tool clearly addresses each direct user request.
2. **Indirect prompts:** Confirm tool descriptions provide enough context for the model to select the connector instead of a built-in alternative.
3. **Negative prompts:** Confirm metadata keeps the tool hidden unless the user explicitly opts in, such as by naming the product.

Capture gaps and ambiguities immediately, then revise names, descriptions, schemas, or tool boundaries.

## 6. Implementation Handoff Template

Use the following template for each tool before moving into SDK implementation.

```markdown
## Tool: <namespace.action_name>

### Description
Use this when <specific user intent and selection criteria>.

### Input Schema
- `<field_name>` (`<type>`, required|optional, nullable?): <description, defaults, enums, limits>

### Output Schema
- `<field_name>` (`<type>`): <description>
- `<id_field>` (`string`): Stable identifier for follow-up calls.

### Component Behavior
- Returns component: yes|no
- Component resource URI: `<ui resource URI or N/A>`
- Rendering dependency: `<data tool dependency or N/A>`

### Auth and Safety
- Auth required: yes|no
- Rate limits: `<expected limit or policy>`
- `readOnlyHint`: true|false
- `destructiveHint`: true|false
- `openWorldHint`: true|false

### Error Handling
- `<error_code>`: <when it happens and how the model should recover>

### Test Prompts
Should succeed:
- "<prompt>"

Should fail or avoid tool use:
- "<prompt>"
```

## 7. Example Tool Split

```markdown
## Tool: kanban.fetch_board

### Description
Use this when the user wants to inspect a kanban board, list tasks, or prepare board data for rendering.

### Input Schema
- `board_id` (`string`, required): Stable board identifier.
- `include_archived` (`boolean`, optional): Defaults to `false`.

### Output Schema
- `board_id` (`string`): Stable board identifier.
- `columns` (`array`): Ordered columns with column IDs, names, and task IDs.
- `tasks` (`array`): Task records with IDs, titles, status, assignee, and timestamps.

### Component Behavior
- Returns component: no
- Component resource URI: N/A
- Rendering dependency: N/A

### Auth and Safety
- Auth required: yes
- Rate limits: Standard read quota
- `readOnlyHint`: true
- `destructiveHint`: false
- `openWorldHint`: false
```

```markdown
## Tool: kanban.render_board

### Description
Use this when prepared board data from `kanban.fetch_board` is ready to display as an interactive board widget.

### Input Schema
- `board_id` (`string`, required): Stable board identifier.
- `columns` (`array`, required): Ordered columns from `kanban.fetch_board`.
- `tasks` (`array`, required): Task records from `kanban.fetch_board`.

### Output Schema
- `rendered_board_id` (`string`): Identifier for the rendered board instance.

### Component Behavior
- Returns component: yes
- Component resource URI: `ui://kanban/board.html`
- Rendering dependency: Requires prepared data from `kanban.fetch_board`.

### Auth and Safety
- Auth required: yes
- Rate limits: Standard render quota
- `readOnlyHint`: true
- `destructiveHint`: false
- `openWorldHint`: false
```

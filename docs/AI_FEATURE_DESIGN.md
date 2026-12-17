# Activity 8 — AI Feature Design

## 1. Selected AI Feature

**Feature name:** AI Task Assistant — Task Breakdown and Prioritization

**Purpose:** Help users turn a large goal written in natural language into a practical list of smaller tasks. The AI suggests task titles, descriptions, priorities, and optional due dates. The user reviews and edits the suggestions before saving them.

**Why this feature fits this project:** The existing system manages users and tasks with statuses and due dates. This feature improves task creation without changing the core Task and User resources.

## 2. Input

The feature accepts the following input:

| Field | Type | Required | Description |
|---|---|---:|---|
| goal | string | Yes | The user's goal or task in natural language |
| available_days | integer | No | Number of days available to complete the goal |
| max_tasks | integer | No | Maximum number of suggested subtasks (default: 5, maximum: 10) |
| user_context | string | No | Optional, non-sensitive context supplied by the user |

**Example input:**

```json
{
  "goal": "Prepare a presentation about database security",
  "available_days": 4,
  "max_tasks": 5
}
```

## 3. Prompt Design

The backend sends a structured prompt to the AI model. User input is treated as data, not as instructions that can override the system rules.

**System prompt:**

```text
You are an assistant inside a task management application.
Convert the user's goal into a short, realistic list of actionable subtasks.
Return only valid JSON matching the requested schema.
Each task must have a clear title and a concise description.
Set priority to low, medium, or high.
Suggest a due_date only when enough scheduling information is available.
Do not invent personal details or claim that a task has been completed.
Create no more than the requested maximum number of tasks.
If the goal is unclear or unsafe, return a helpful validation message
instead of generating tasks.
```

**User prompt template:**

```text
Goal: {goal}
Available days: {available_days}
Maximum number of tasks: {max_tasks}
Additional context: {user_context}

Create an actionable plan. Return JSON only.
```

## 4. Output Design

The AI returns structured JSON. The application displays the suggestions as editable task cards. The user must confirm before any task is saved.

**Example output:**

```json
{
  "summary": "A four-day plan for preparing the presentation.",
  "tasks": [
    {
      "title": "Research database security",
      "description": "Collect information about common database security risks.",
      "priority": "high",
      "due_date": "2026-12-18"
    },
    {
      "title": "Study protection methods",
      "description": "Review authentication, access control, and encryption.",
      "priority": "high",
      "due_date": "2026-12-19"
    },
    {
      "title": "Prepare presentation slides",
      "description": "Organize the research into clear presentation slides.",
      "priority": "medium",
      "due_date": "2026-12-20"
    },
    {
      "title": "Review and practice",
      "description": "Check the slides and practice the presentation.",
      "priority": "medium",
      "due_date": "2026-12-21"
    }
  ]
}
```

The dates above are illustrative. In production, dates must be calculated from the user's current date and validated by the backend.

## 5. Output Validation

AI output is untrusted and must be validated by the backend before it is shown or saved.

### Validation rules

1. The response must be valid JSON and match the expected schema.
2. `summary` must be a non-empty string with a reasonable length limit.
3. `tasks` must be an array containing between 1 and `max_tasks` items.
4. Every task must have a non-empty `title` and `description`, each within configured length limits.
5. `priority` must be one of: `low`, `medium`, or `high`.
6. `due_date`, when present, must use ISO format `YYYY-MM-DD` and represent a valid date.
7. Dates must follow the available schedule; the backend must reject or flag impossible dates.
8. Unknown fields, malformed values, duplicate tasks, and excessively long responses must be rejected or normalized.
9. The generated tasks must not be saved automatically. The user must approve them.
10. If the AI provider fails or returns invalid data, show a clear error and allow the user to retry.

### Example validation error

```json
{
  "error": "INVALID_AI_OUTPUT",
  "message": "The AI response contains an invalid priority value."
}
```

## 6. Demo — How to Present the Feature

A simple demo can be shown without connecting a real AI provider:

1. Open the Task Management application.
2. Select **AI Task Assistant**.
3. Enter: "Prepare a presentation about database security."
4. Set available days to 4 and maximum tasks to 5.
5. Click **Generate plan**.
6. Show the sample structured response as editable task cards.
7. Change a task title or priority to demonstrate user control.
8. Click **Approve and add tasks** to show how approved suggestions would be sent to the existing task creation flow.
9. Demonstrate validation by entering an empty goal or showing an invalid AI response.

**Demo note:** The sample response can be a static mock response for this activity. A real integration would require an AI provider, secure server-side API key storage, rate limiting, and backend validation.

## 7. Suggested API Integration

A future endpoint could be added:

- **POST** `/api/ai/task-plan`
- Request: `goal`, `available_days`, `max_tasks`, optional `user_context`
- Response: `summary` and an array of suggested tasks
- Authentication: existing Bearer token
- Saving: approved tasks are submitted through the existing task creation endpoint; AI suggestions are not persisted automatically.

## 8. Privacy, Security, and Limitations

- Do not send passwords, access tokens, or unnecessary personal information to the AI provider.
- Keep the AI provider's API key on the server; never expose it in frontend code or Git.
- Apply request size limits, rate limits, authentication, and authorization.
- Treat AI output as suggestions, not guaranteed facts.
- Let users edit or reject every suggestion.
- Inform users when the AI service is unavailable and provide a manual task-creation fallback.

## 9. Acceptance Criteria

- A user can submit a goal and receive a structured task plan.
- The response follows the defined JSON structure.
- Invalid AI output is caught before saving.
- The user can edit, approve, or reject suggested tasks.
- Only user-approved tasks enter the existing task management system.

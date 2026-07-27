# 15-minute weekly review

1. Filter the tracker to rows with `next_action_at` due or overdue.
2. Remove rows with an explicit opt-out or a closed outcome.
3. For each remaining row, answer: what did the customer ask for, what is the smallest useful next step, and is the next action still appropriate?
4. Send only replies tied to an existing inquiry or requested quote.
5. After each reply, record `last_contact_at`, increment `attempts`, and set a new `next_action_at`.
6. Stop after two unanswered follow-ups unless the customer asks for more contact.
7. Count: active inquiries, due actions completed, replies received, quotes accepted, and hours spent.
8. Keep revenue and direct costs separate; only observed cash received minus attributable costs is profit evidence.

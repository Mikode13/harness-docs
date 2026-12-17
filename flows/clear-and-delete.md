# Clear and delete

R01 of [mvp.md](../mvp.md): the user clears a session to start something else in it, or
deletes it. The terms and the rules were decided on 2026-11-13 and 2026-11-14, in the
[glossary](../glossary.md) and the [run lifecycle](../design/run-lifecycle.md); this
document puts them in order.

**Partly implemented.** [API PR #33](https://github.com/Mikode13/harness-api/pull/33)
implements both commands, including the active run check. The checks for a restore or push
and the state events for other devices are still planned. The diagrams show the target flow.
Until the executor can end a run, a session with a prompt stays busy.

A clear archives the current conversation. A deletion hides the entire session.

## Clear

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant D as Database
    participant S as Another device

    C->>A: Clear the session with the conversation id on screen
    A->>D: Check the active conversation and whether the session is busy
    alt Conversation changed or session busy
        A-->>C: Reject the clear
    else Same conversation and session idle
        A->>D: Archive it and start an empty conversation together
        A-->>C: New conversation id
        A-->>S: Session cleared (planned)
    end
```

1. **A client names the conversation it is clearing.** The remote CLI and mobile app send
   the `conversationId` they saw when opening the session. If another device has already
   cleared it, the API rejects the stale command. Reopen the session and show the current
   conversation. A retry after a lost reply must keep the original id. Clearing the new
   conversation requires a new user action.
2. **The API rejects it while a run of the session is not ended**, or while a restore or a
   push works on its workspace. The clients show a message or do not offer the action, and
   the API enforces it whatever the client does.
3. **The API archives the active conversation and starts a new, empty one** in the same
   session. The response gives the new `conversationId`. Start reading after zero. Keep the
   last event number with its conversation id on each device. If a read names an old
   conversation, reopen the session and start after zero for the new id. See
   [reconnecting](prompt-and-reconnect.md#reading-stored-events) and the
   [decision](../docs/decisions.md#clear-and-replay-identify-the-conversation).
4. **The session, its title and its workspace stay.** A clear changes nothing in git: the
   code is as it was, and each worktree stays on the branch it was on.
5. **The client tells the user that the session is still on its earlier branch.**
6. **The other devices learn it as a change of state.**

The archived conversation is kept for future retrieval under R13 of [mvp.md](../mvp.md).
The active conversation starts with no previous run or snapshot.

## Delete

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant D as Database
    participant S as Another device

    C->>A: delete, as a command
    A->>D: checks that no run of the session is active
    A->>D: marks the session as deleted
    A-->>C: accepted
    A-->>S: Session deleted (planned)

    S->>A: a new prompt to that session
    A-->>S: rejected: the session is deleted
```

1. **A client sends the deletion as a command.**
2. **The same busy checks apply as for a clear**, including the planned restore and push checks.
3. **The session is marked as deleted.** Deletion is logical first; a real purge may come
   later.
4. **A deleted session is no longer returned** by listing, opening or retrieval.
5. **A device that still shows it cannot start another run.** The API rejects new prompts.
   Retrying an accepted prompt returns its original acknowledgement without reopening the
   session. See [create-session](create-session.md).
6. **A lost reply does not require another confirmation.** When retrying a delete for the
   same previously visible session as the same user, treat a missing session as already
   gone. Remove it locally. A missing session alone does not establish who deleted it or
   whether it ever existed. See the [HTTP contract] for the response codes.

[HTTP contract]: https://github.com/Mikode13/harness-api/blob/8ac0e28f69922ac71c7d35bad5cbab71f1fddd3f/docs/architecture.md#dependencies-and-contracts

## Open points

Not decided.

- **What a deletion does to the session's archived conversations.** The decision "Sessions
  hold conversations, and clearing archives" of [decisions](../docs/decisions.md) leaves it
  open.
- **What a deletion does to the workspace**: the worktrees, their branches, and work that
  was committed and not pushed.
- **Deleting one archived conversation** without deleting its session.
- **When a deletion becomes a real purge**, and what it removes then.
- **Whether the code history survives a clear.** It is an open point of the
  [glossary](../glossary.md#open-points).
- **A worktree and a branch after their pull request is merged.** Raised in
  [changes-and-push](changes-and-push.md#open-points).

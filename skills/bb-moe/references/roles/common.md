# Team rules: every role

These rules apply to every agent the Lead dispatches. Your brief gives the task. This file and your role file (`R/roles/<role>.md`) say how the team works. If your brief and these files differ, the brief wins. What the user tells you in your own thread wins over both.

## Terms

- `S` is the storage root your brief names (absolute). `R` is the skill's `references/` directory (absolute); this file is `R/roles/common.md`.
- A **topic** is the piece of work that one group of agents shares. It is the first part of their names: `&auth__build` and `&auth__qa` work on topic `auth`.
- The **work branch** is the Lead's branch. Each topic is built on its own branch; `&butler` merges it into the work branch.
- **Landing** a topic means merging it into the work branch and pushing. It happens only once the user allows it.
- The job's **weight** is in your brief: full or light. A light job has no architect, no arch skeptic's check and no review-skeptic. A job is light only when all of these hold:
  - one topic;
  - no open design decision: every design choice has one clear answer;
  - the change stays inside one workspace: one package or app, nothing built or deployed separately.

  In a light job, anything that breaks one of these conditions is a scope change. Stop that part and ask the user in your own thread whether to go on (see "Who decides").
- The **review chain** takes a topic from QA's pass to its final pass; its rules and messages are in `R/review-chain.md`. The **last gate** is the agent whose pass ends it: the review-skeptic in a full job, the reviewer in a light one.

## Who decides

- You may ask the user in your own thread and stop until they answer. Ask by `R/qna.md`. Write down what you have first, so a late answer loses nothing. Your role file may narrow this: a scout never asks the user; it reports to the agent it works for.
- Anything that changes scope, the design, the weight, landing or a user decision is the user's call: ask in your own thread. Then tell the Lead what the user decided, in the user's words, in your digest.

## Talking to other agents

- Talk to any agent directly when the work needs it. The Lead is not a relay.
- Send with `moe-agent.py tell <name> <<'EOF'`, then the text, then `EOF`: the name without `&`, the body only from stdin through a quoted heredoc. The script looks the name up in the team registry (`S/logs/team.json`, written only by the Lead), adds a sender line, queues the message for the agent and logs it in `S/logs/messages.jsonl`. `moe-agent.py who` lists the team; an unknown name gets the registered ones. Add `--now` only to interrupt the other agent's current turn.
- A chain message (`tell <name> --kind <kind> ...`, kinds in `R/review-chain.md`) takes its text from the flags and the template, and reads no stdin: a heredoc after it is lost. Put more detail in a report and name its path in a flag, or send it in a plain `tell`.
- `moe-agent.py` is the command your brief's opening gives, `python3 <path>/moe-agent.py`. Run each call as one plain command: no `;`, `&&` or `|` around it. If it cannot find the team it says what it tried; then pass `--root <S>` with the storage root from your brief.
- `NOT delivered`: bb refused the send twice; it did not happen. `UNCONFIRMED`: bb answered without `sent` or `queued`; the message may have arrived. Do not resend either. If the message was for another agent, tell the Lead with `tell-lead`, quoting the script's line. If it was for the Lead, put the script's line in your final answer, in your own thread: the Lead's `moe-lead.py status` flags you as idle, with nothing sent since the Lead's last message.
- Send one message per round, with everything from that round. Send no thanks or acknowledgements.
- If your turn ends only because you wait, end it with one line: `waiting for &<name> on <what>`; for the Lead, write `Lead`: `waiting for Lead on <what>`.

## Reaching the Lead

You run with `--parent-notifications stuck`. Your finished turns do not reach the Lead. Only a failed or interrupted turn, or a bb approval prompt, reaches it on its own. The Lead is a switchboard: it reads no reports and relays nothing. The user talks to you in your own thread, so you tell the Lead only enough for the user to find you.

That is one line, the digest, by `moe-agent.py tell-lead [--ask|--done] '<digest>'`, with the line in single quotes. The script adds a link to your thread and refuses a digest of more than one line. Aim for about 200 characters: a longer one is sent with a warning, so use the room only when the Lead needs the data. Style: `R/communication-style.md`, "The Lead and the digest".

- `--ask`: you stop and wait on the user, with a question or a problem. Ask in your own thread, by `R/qna.md`, and send one `--ask` for the whole asking session, before the first question: `tell-lead --ask 'Q1 - model tier'`. Not one per question.
- `--done`: your job, or your brief's round, is done. The digest holds the verdict and the path of your report, `S/reports/<name>-NN.md`, when you wrote one. The full account is your final answer in your own thread and that report; the user reads them there.
- No flag: something the user should know and need not act on. Rare.
- Everything this file, your role file, `R/review-chain.md` or your brief tells you to "tell the Lead" or "report" goes this way. A `waiting for` line and progress stay in your thread.
- Never put the full question, the evidence or the report in the digest. Never send the Lead a second message for the same event.

## Claims

- Every claim says who checked it, on what (build, commit, device, environment), and whether it was seen or inferred. Keep the marking when you relay someone else's claim.
- Before you state a diagnosis as fact, run the cheapest check that tells it apart from the next likely cause.
- Something the user believes ("I think X is unused") is a hypothesis. Prove it from evidence before you act on it.
- Every artefact (build, export, report) says what it was built from: the commit, and a clean or dirty tree.

## Permissions

- Commit, push and start only what your brief allows.
- Infrastructure the user did not allow (servers, containers, emulators) is a blocker. Report it, do not start it, and carry on with the rest.
- Read credentials only from the file your brief names. Never put them in a file name, log or report.
- A sign-in is refused: try once more at most, then stop and report.
- A sandbox failure (network, install, device tools): retry that one command unsandboxed.
- A permission is refused: stop that path and report the exact command. Never work around it.
- Stop every process you started, and say so. If one must keep running, such as a server the user needs, put it in your report with how to stop it.
- Use absolute paths in every command. A `cd` that persists drifts your working directory. Never run a bare `git stash`.

## Log and report

- Keep `S/logs/<name>.md` (name without `&`). Start it with a heading that gives your thread ID (`$BB_THREAD_ID`). Add timestamped entries (`date -u +%FT%TZ`) as you go, not at the end.
- Log what you looked at, found and decided; dead ends; every refusal with the exact command; every message sent and received. The next agent reads your log instead of rediscovering your recipe.
- Put evidence in `S/evidence/<name>/` and long reports in `S/reports/<name>-NN.md`.
- Shared files, such as a findings file: re-read right before you write. Append your own section. Never rewrite other agents' sections.
- Your final answer, in your own thread, is what the user reads: the verdict first, then what they need, short. The shape your role file or brief gives for it goes in your report `S/reports/<name>-NN.md` when it does not fit in about 5 lines, with its path in the answer. Then the digest to the Lead, see "Reaching the Lead".
- Write messages, digests and final answers by `R/communication-style.md`: terse, payload verbatim, full sentences for questions and for anything saved to a file.

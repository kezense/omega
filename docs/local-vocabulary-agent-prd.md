# Product Requirements Document: Daily Vocabulary Agent

**Status:** Draft for review  
**Owner:** Omega  
**Last updated:** 2026-12-30

## 1. Summary

Build a small Python agent that runs locally once each morning. Using LangGraph and the Gemini API, it generates five distinct English vocabulary words, gives each word a meaning and an example sentence, checks them against a local JSON history, and emails the daily set as HTML through Gmail SMTP. Windows Task Scheduler starts the agent at 10:00 AM local time.

The first release is a single-user, single-machine utility. It should be dependable and transparent: failures must be visible, credentials must remain local, and words must not be recorded as sent unless the email send succeeds.

## 2. Context and problem

The user wants a daily, low-effort way to learn new English vocabulary. A useful email should be concise, readable, and provide enough context to understand how each word is used. Repeated words undermine the learning experience, so the agent needs a persistent local history rather than relying on the model to remember past output.

This is a focused example product for Omega's vision of turning a task into reviewed, tested software. The project should retain Omega's principle: agents do the work, while a human stays in the loop for doubt and risk. This PRD describes the product, not the Omega agent pipeline itself.

## 3. Goals

- Send one email per scheduled daily run containing exactly five vocabulary entries.
- Make all five words distinct from one another and from words in the local sent-history file.
- Include a correct, concise meaning and a natural example sentence for every word.
- Run locally at 10:00 AM using Windows Task Scheduler.
- Send the email through Gmail SMTP without transmitting the vocabulary history or credentials to an unrelated service.
- Report operational failures clearly and preserve enough state to avoid silent loss or accidental repeats.

## 4. Non-goals

- A hosted service, web application, mobile application, or multi-user product.
- A user account system, remote database, cloud synchronization, or analytics.
- Automated language-level personalization, spaced-repetition quizzes, or progress tracking.
- Guaranteed exactly-once email delivery. SMTP acceptance and local file persistence cannot be made atomic together.
- Supporting multiple mail providers in the first release.

## 5. Users and primary use case

**Primary user:** An individual English learner using Windows, with Python installed and access to a Gmail account and Gemini API.

**Use case:** The user configures the recipient list, Gmail credentials, and Gemini API key once, installs the scheduled task, and receives a daily email at 10:00 AM local machine time with five new words. The user can also run the agent manually to verify configuration or send a day's vocabulary.

## 6. User experience and workflow

### Initial setup

1. The user installs the application and its Python dependencies.
2. The user supplies the Gmail sending account, Gmail app password, recipient list, and Gemini API key through local environment files.
3. The user runs a setup check that validates configuration and SMTP connectivity without generating or sending a vocabulary email.
4. The user installs the Windows scheduled task for 10:00 AM local time and receives clear confirmation of the command, schedule, and sleep/wake behavior.

### Daily run

1. The scheduled task starts the Python application.
2. The agent reads and validates the JSON history.
3. A LangGraph workflow requests candidate words, meanings, and example sentences.
4. The workflow validates the response shape, word count, within-batch uniqueness, and uniqueness against history. It retries generation when output is invalid or contains duplicates, up to a bounded limit.
5. Once five valid entries exist, the agent renders a readable HTML email and sends it through Gmail SMTP.
6. After SMTP reports successful submission, the agent appends those words and run metadata to the local JSON history.
7. The process exits successfully. If any step fails, it exits unsuccessfully and reports the failing stage without marking unsent words as sent.

### Manual run

The user can invoke the same workflow manually. A manual run follows the same deduplication and send-history rules as a scheduled run; it does not bypass duplicate checks.

## 7. Functional requirements

### FR-1: Daily vocabulary generation

- Generate exactly five entries per successful run.
- Each entry contains:
  - A single English vocabulary word or lexical headword.
  - A concise definition suitable for a general adult learner.
  - One grammatical, natural-sounding example sentence that demonstrates the word's meaning.
- Do not include the same word twice in a batch. Compare normalized forms case-insensitively; trim surrounding whitespace and ignore differences in capitalization. Do not apply stemming or treat different inflections as identical unless product behavior is later agreed.
- Do not claim source verification or dictionary citations unless a separately approved source is integrated.

### FR-2: LangGraph workflow

- Implement the agent orchestration with LangGraph.
- Keep generation, validation/deduplication, email delivery, and history persistence as explicit workflow steps with clear failure outcomes.
- Bound generation retries so malformed or repetitive model output cannot create an infinite run.
- Preserve actionable error information for each failed stage.
- Use the Gemini API for vocabulary generation. Keep the Gemini model identifier configurable and obtain the API key from a local environment file; never hard-code secrets.

### FR-3: Local duplicate history

- Store successfully emailed words in a local JSON file.
- Consult history before finalizing a batch, comparing normalized words case-insensitively.
- Record enough metadata to understand each send, at minimum the word and send date/time. Do not store Gmail credentials or unnecessary message contents in the history.
- Create the history file on first successful use. If the existing file is malformed, unreadable, or structurally invalid, fail visibly and preserve the original file; do not silently treat it as empty.
- Write updates safely so an interrupted write does not knowingly replace a valid history with a partial file.
- Record words only after SMTP reports successful submission. If delivery succeeds but history persistence fails, report that the email may have been delivered and that history is out of sync; do not report an unqualified success.

### FR-4: HTML email and Gmail SMTP

- Send one email per successful run through Gmail SMTP over TLS to every address in the configured recipient list.
- The message contains all five words, each with its definition and example sentence.
- Use semantic, readable HTML with a plain-text alternative, clear headings, and a layout that remains usable on common email clients and narrow screens.
- Escape generated text before placing it in HTML; generated content must be treated as untrusted text, not markup.
- Do not log the Gmail password, full authentication exchange, or other secrets.
- A successful SMTP submission means the SMTP server accepted the message; it does not guarantee inbox delivery.

### FR-5: Scheduling and operation

- Provide an installation path for Windows Task Scheduler that starts the agent every day at 10:00 AM local machine time.
- Provide a user option to wake the computer at the scheduled time and run the task. When wake-to-run is disabled, offer an option to run a missed task as soon as the computer is next available; otherwise, skip missed runs.
- Keep scheduling separate from the core workflow so the user can run the agent manually and test it without waiting for the scheduled time.
- Document how to install, inspect, disable, and remove the scheduled task.
- Configure the task to use the intended Python interpreter and working directory explicitly.
- Make logs or console output available locally with a timestamp, run outcome, and actionable error details. Do not expose secrets in logs.
- The task should run under the user's account and use the user's local configuration and history.

### FR-6: Configuration and setup checks

- Read and validate the recipient list from local environment file(s); send each daily email to all configured recipients. Make the sender account, credential source, Gemini model settings, and history/log locations configurable.
- Keep local environment files out of source control and document how to configure them securely.
- Keep credentials out of source control and ordinary logs. Prefer environment variables or a local secrets mechanism; document secure setup and rotation.
- Provide a setup check for required configuration, file access, and SMTP authentication/connectivity.
- Fail with a clear message when required settings are missing or invalid.

## 8. Quality attributes and constraints

- **Local-first:** History and routine logs remain on the user's machine. Network access is limited to the Gemini API and Gmail SMTP.
- **Privacy:** Do not send the history file to the model or email provider. Send only the input necessary to generate the current batch to the configured model.
- **Reliability:** Invalid output, history corruption, SMTP errors, and configuration errors must not be mistaken for a successful run.
- **Security:** Never commit credentials. Restrict access to local configuration/history where the operating system supports file permissions. Escape model-generated content in HTML.
- **Maintainability:** Keep the workflow simple and testable; isolate external model, filesystem, scheduler, and SMTP interactions sufficiently to test failure cases without sending real email.
- **Compatibility:** The initial supported operating system is Windows. Scheduler setup instructions must identify the supported Windows versions and explain any required permissions.

## 9. Acceptance criteria

The first release is acceptable when:

1. A successful run produces and emails exactly five entries, each with a word, meaning, and example sentence.
2. A batch containing duplicates is rejected and regenerated; a word already in valid history is not emailed again.
3. A successful SMTP submission is followed by persisted history containing all five words; failed generation or sending does not add unsent words to history.
4. Malformed history, invalid model output, exhausted retries, missing configuration, SMTP rejection, and history-write failure each produce an observable non-success outcome with useful diagnostic information.
5. The HTML email renders generated content as text rather than executable markup and includes a plain-text alternative.
6. The scheduled task is configured for 10:00 AM local time and can be installed, inspected, disabled, and removed using documented instructions; its sleep/wake behavior is clear to the user.
7. Automated tests cover generation validation/deduplication, history read/write and failure behavior, email rendering/escaping, and SMTP success/failure using test doubles rather than real credentials or delivery.
8. Setup and operation documentation explains prerequisites, configuration, credential handling, manual execution, scheduling, logs, and recovery from common failures.

## 10. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Model output is malformed, repetitive, or not appropriate for learners | Validate every field and uniqueness constraint; use bounded retries; fail clearly if five valid entries cannot be produced. |
| Gemini API availability, quotas, or cost changes | Keep the Gemini model configurable and document required service access, quotas, and expected costs before implementation. |
| Gmail rejects authentication or throttles sends | Use documented Gmail SMTP settings and app-password setup; make failures visible and avoid recording unsent words. |
| SMTP accepts the message but the local history write fails | Report possible delivery and out-of-sync history explicitly; document recovery rather than claiming exactly-once behavior. |
| Credentials leak through source control, logs, or task arguments | Keep secrets out of source and logs; prefer environment/local secret configuration and document secure setup. |
| Task Scheduler uses a different interpreter, directory, or environment from manual runs | Configure the interpreter and working directory explicitly and provide an installation/setup check. |
| History grows and makes generation prompts too large | Do not send full history to the model; perform deduplication locally and send only current-run candidates for validation as needed. |

## 11. Confirmed decisions and remaining questions

### Confirmed

- **Supported operating system:** Windows.
- **Vocabulary generation provider:** Gemini API.
- **Recipients:** Read the recipient list from local environment file(s).
- **History retention:** Keep sent-word history indefinitely.
- **Failure reporting:** Record failures in local logs for now; do not add another notification channel.
- **Schedule:** Run daily at 10:00 AM local time.

### Remaining implementation choices

- Select the Gemini model identifier and the exact environment variable names and recipient-list format.
- Define the exact JSON history schema, dependency versions, and packaging approach during implementation.

## 12. Out of scope for this PRD

This document specifies the product only. It does not prescribe repository module layout, exact JSON schema, a specific Gemini model identifier, dependency versions, a particular Task Scheduler command, or deployment packaging. Those choices belong in the implementation plan.

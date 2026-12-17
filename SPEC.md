# Ticket Effort Scorer: Specification

Status: approved. This document is a high-level specification. It says what the system does, not how the code does it.

## 1. Purpose

Support teams collect Customer Effort Score (CES) with surveys. Survey results arrive after the ticket is closed, which is too late to help the customer.

This project estimates customer effort while the ticket is still open. An LLM scorer reads a ticket and its history. It gives the ticket an effort score and a short reason.

The main deliverable is the evaluation, not the scorer alone. The project shows how to measure whether the scores agree with human judgment, before anybody trusts them on live tickets.

## 2. Phases

| Phase | Goal | Status |
|---|---|---|
| Core | A scorer and an evaluation that give correct, repeatable results | This document, sections 3 to 9 |
| Later | Connections to live helpdesks and to a team's real chat tools. Evaluation on a team's real tickets (section 7.3) | Not in this project |

## 3. Scope

### In scope

- A ticket format that is not tied to one helpdesk.
- A synthetic dataset of tickets with human-style labels.
- A scorer that uses counted facts from the ticket history, such as repeat contacts and reassignments, together with an LLM reading of the ticket text.
- An evaluation with metrics, a baseline and a report.
- A configuration that adapts the scorer to a new team: scale, rubric and score tolerance.

### Out of scope

- Connections to live helpdesks.
- Writing scores back to tickets.
- Escalation: deciding which tickets to flag to a person.
- A user interface for corrections.
- Reply drafting.

## 4. How it works

The scorer does these steps for each ticket:

1. Measure the signals.
2. Give the ticket, the signals and the rubric to the LLM.
3. Check that the LLM output is complete and valid.
4. Record the decision.

In normal use, the scorer scores each ticket once, as it is now. Only the consistency test (section 7.1) scores the same ticket more than once.

### 4.1 Measured signals

The signals are facts that a count can give. They are measured, not judged by the LLM.

| Signal | Description |
|---|---|
| Recent contacts | Earlier contacts from the same customer in a recent period |
| Reassignments | Changes of agent or group |
| Reopens | Times the ticket went from solved back to open |

### 4.2 LLM judgment

The LLM judges only what a count cannot show. Examples:

- The customer explains the same problem again.
- The problem stops the customer's business at a busy time.
- The customer shows frustration or says they will leave.

### 4.3 Scorer output

For each ticket, the scorer gives:

| Item | Description |
|---|---|
| Effort score | The customer's effort, as a value on the configured scale |
| Evidence | The signals and the exact quotes from the ticket that support the score |
| Reason | One short sentence |
| Grounded | Yes or no, from the evidence check (section 5) |

## 5. Consistency controls

These controls make the scorer give the same result for the same input:

- A written rubric with one anchored example for each score level.
- A fixed model version.
- A version for the prompt and the rubric. Each recorded decision shows these versions.
- Evidence checks: each quote in the evidence must occur in the ticket. The check ignores differences in case, spacing and quotation-mark style, and nothing else. If a quote does not occur, the decision is marked as not grounded. A decision that is not grounded is flagged to a person to check. It counts in the metrics like any other decision.

## 6. Data

### 6.1 Ticket format

A ticket holds what a live scorer could see: the conversation, the changes to the ticket, such as reassignments and reopens, and the customer's earlier contacts with support.

Tickets from a real helpdesk are converted into this format. This project does not include this conversion.

### 6.2 Synthetic dataset

The dataset is a small set of synthetic tickets from a fictional software company for small businesses. The tickets cover all levels of the effort scale.

All tickets are written as open tickets. Each ticket stops before the final fix, at a point where a live scorer would see it. The scorer cannot see how the ticket ends, because the ticket has no ending yet. All names, companies and details are invented.

The dataset includes:

- Easy tickets with a simple question and a first contact.
- Repeat contacts about the same problem.
- Tickets that move between agents.
- Tickets that were reopened after a fix that did not work.
- Tickets where the problem stops the customer's business.
- Tickets that look calm but have high effort, and the opposite.

### 6.3 Gold labels

Each ticket has one gold label:

| Item | Description |
|---|---|
| Effort score | The customer's effort so far, at the point where the ticket stops |
| Note | One or two sentences that explain the label |

The author wrote the labels to simulate the judgment of a support team. The report states this clearly.

## 7. Evaluation

### 7.1 Metrics

These metrics suit a small synthetic dataset. With a team's real data, the team adds metrics from the cost of each type of mistake (`ADAPTING.md`, step 1).

| Metric | Question it answers |
|---|---|
| Score agreement | How often is the effort score close to the label, within the tolerance set in the configuration? |
| Consistency | When the same ticket is scored several times, how often is the result the same? |

The evaluation also reports the cost for each ticket.

"Score agreement" is the main metric.

### 7.2 Comparison

Count-only baseline: an effort score from the measured signals only, with no LLM. Example: start at the lowest level and add one level for each recent contact, reassignment or reopen. The baseline is compared on "score agreement" only. The scorer is useful only if its score agreement is clearly higher than the baseline's.

### 7.3 Real data (later, not in this project)

For a real team, the same evaluation runs on past tickets from the team's helpdesk. Past tickets show how they ended. Each past ticket must be cut before the final fix, so the scorer sees only what a live scorer would see. If the scorer sees the ending, the results are too good. Team members label a blind sample. If two team members label the same sample, their agreement shows the highest result that the scorer can be expected to reach. If survey CES results exist, the evaluation also compares the scores with them.

### 7.4 Outputs

- A record of every scored ticket.
- A report with the metrics in section 7.1 and the comparison in section 7.2.
- A list of the tickets where the scorer and the label disagree most on the effort score, with the reason from each side.
- A list of the tickets where the scorer agrees with the label and the baseline does not. For each ticket, the list shows the LLM judgment that changed the score.

## 8. Configuration for a new team

One configuration sets:

- The effort scale.
- The rubric and the anchored examples.
- The tolerance for score agreement.

The scorer itself does not change between teams.

## 9. Definition of done

1. The scorer scores the full synthetic dataset and records every decision.
2. The report shows all metrics in section 7.1 and the comparison in section 7.2.
3. The report states whether the scorer does better than the count-only baseline, as section 7.2 defines it.
4. The results summary and the cost for each ticket are published with the project.
5. The project contains no real customer data and no client details.

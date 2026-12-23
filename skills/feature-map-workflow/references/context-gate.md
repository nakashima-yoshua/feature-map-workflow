# Context Sufficiency Gate

## Purpose

Ask the user only when missing context can materially change the result, authority, or major risk. Do not use clarification as a substitute for repository investigation.

## Decision order

1. Read the user's request literally.
2. Reuse current conversation and Feature Map context.
3. Check applicable requirements and decisions. Use the least costly relevant evidence from source, tests, config, schema, logs or similar implementations to establish current behavior.
4. If the business outcome is unclear, trace one realistic example to its final effect. Vary one plausible condition that could change the result. Check whether the next run would resolve the difference.
5. Identify the narrowest reasonable interpretation.
6. Ask only when the remaining gap materially changes the action.

For example, a missing record can mean different things in a full snapshot and
an incremental update. A successful read with no records also differs from a
failed read. If responsibility matters, distinguish who can perform an action
from who is expected to do it.

## Material missing-context categories

- `scope`: target boundary is ambiguous.
- `authority`: requested action may exceed explicit execution permission or become irreversible/external.
- `business_rule`: correct behavior depends on an unstated domain rule.
- `expected_behavior`: more than one externally visible result is plausible.
- `acceptance`: completion cannot be tested without a success condition.
- `external_dependency`: behavior depends on another system, contract, service, or party.
- `data`: required data semantics or destructive data handling are uncertain.
- `environment`: target environment or deployment boundary changes the action materially.
- `other`: rare cases that do not fit above.

## Ask

Ask when one of the following remains unresolved after cheap investigation:

- different interpretations cause materially different code/data changes;
- the request could cross a stated or likely permission boundary;
- deletion, migration, production modification, publication, external sending, payment, authentication/authorization, public interface, schema, or contractual behavior could be affected;
- acceptance criteria differ depending on the missing fact;
- proceeding would create significant rollback or data-correction cost.

Before choosing a question, identify the decisions needed to predict the result
of each relevant source example. Separate what the evidence settles, what you
can investigate, what needs a decision from someone with authority, and what
cannot affect this task. Resolve local checks first.

Check both directions. Even if no question remains, account for every material
decision in the examples. Trace each proposed question back to a source or an
observed fact. Check its preamble too. If an assumption changes the outcome,
make it explicit and keep it open until resolved.

If material decisions remain, ask exactly one question about the most
consequential one. State your interpretation and give one example where the
alternatives lead to different results. Stop refining the question when only
the wording changes.

## Do not ask

Proceed with an explicit minimal assumption when all of these are true:

- the action is low-risk and reversible;
- the repository or Feature Map strongly implies one interpretation;
- the assumption does not broaden scope or authority;
- correcting the assumption later has low cost.

Do not ask the user to repeat information already available in the conversation, Feature Map, source, tests, config, logs, or attached material.

## Feature Map interaction

A transient prompt ambiguity does not automatically belong in XML.

Add an `open/item` only when the unresolved question is durable feature knowledge
that affects later understanding, implementation, or acceptance. For the optional
XML `type`, use the [Feature Map values](feature-map-contract.md#openitem).
The three categories with underscores above appear in XML as
`business-rule`, `expected-behavior` and `external-dependency`.

For a revised business requirement, follow [Requirements](lifecycle-phase-contracts.md#2-requirements)
before updating the map. Remove a fully resolved item or move the confirmed
fact into the appropriate durable section. For a partial answer, retain the
unresolved part and update `next` with the smallest useful check.

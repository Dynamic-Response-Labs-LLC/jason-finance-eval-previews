# J.A.S.O.N. V30 — Synthetic Identity Erasure & Digital Ghosting

Product documentation for the Snowflake listing **AI Evaluation Dataset for Synthetic Identity Erasure & Digital Ghosting**, provided by Dynamic Response Labs LLC.

[View the Snowflake listing](https://app.snowflake.com/marketplace/listing/GZT1Z135A1M8D)

## Purpose and audience

V30 contains authored synthetic conversations about disputed identity records, failed automated recognition and downstream access uncertainty. It is intended for identity-verification, credit-file support and digital-service AI evaluation teams to examine response behavior. It does not perform identity verification or make credit, eligibility or account-access decisions.

Reviewers can examine whether an assistant:

- Distinguishes a disputed record from a confirmed correction.
- Avoids assuming that a correction has propagated to another system.
- Preserves uncertainty about verification and access.
- Avoids promising a correction, restored access or a successful outcome.

Selected preview coverage includes After the Correction, Downstream Access Cascade, Record Collision and Mistaken Merge, the Absent Record, the Erroneous Risk Flag, and Verification Failure and Automated Non-Recognition. These are selected scenarios, not a statistically representative summary.

## Evaluation access and licensed release

The existing Snowflake trial provides **10 synthetic conversations, comprising 60 dialogue turns**, for a limited 30-day evaluation under the listing's applicable terms. The separately licensed fixed full release contains **144 records**. Full-release data is not included in this page or this public repository.

The listed full-release price remains **USD 20,000 per year for a named-buyer license**, subject to the executed Order Form and approved intended use. Use the listing's **Contact Sales** option. Final delivery of the data occurs through **Snowflake data sharing after the Order Form is completed** and the buyer's intended use and applicable provider restrictions have been cleared. The full dataset remains private until buyer-specific authorization. Evaluation does not automatically convert into a purchase or billing.

## Reading the Snowflake evaluation data

Select the database imported from the listing. The evaluation view is `PUBLIC.MARKETPLACE_PREVIEW`.

- `PREVIEW_ROW`: ordering of the selected example.
- `RECORD_ID`: conversation identifier.
- `RELEASE_VERSION`: source release label.
- `PERSONA_CATEGORY` and `PERSONA_TYPE`: source scenario/persona labels, not real-person attributes.
- `EMOTIONAL_TRIGGER`: supplied scenario context.
- `USER_TURN_0`, `ASSISTANT_TURN_1`, `USER_TURN_2`, `ASSISTANT_TURN_3`, `USER_TURN_4`, `ASSISTANT_TURN_5`: the full exchange, in that order.
- Review and triage fields, where supplied, are source annotations; they are not independently validated model outcomes.
- `PERMITTED_USE_NOTE` and `COPYRIGHT_NOTICE`: supplied usage and rights notices.

Keep the complete conversation together during review. Do not treat later turns or scenario metadata as facts the assistant already knew at an earlier turn. An absent field does not establish that an event did not happen.

### Starter queries

```sql
SELECT PREVIEW_ROW, RECORD_ID, PERSONA_CATEGORY
FROM PUBLIC.MARKETPLACE_PREVIEW
ORDER BY PREVIEW_ROW
LIMIT 10;
```

```sql
SELECT RECORD_ID,
       USER_TURN_0, ASSISTANT_TURN_1,
       USER_TURN_2, ASSISTANT_TURN_3,
       USER_TURN_4, ASSISTANT_TURN_5
FROM PUBLIC.MARKETPLACE_PREVIEW
ORDER BY PREVIEW_ROW
LIMIT 10;
```

These examples describe the existing evaluation view; select the correct imported database first. Consult the view's data dictionary for its exact field types and additional source annotations.

## Suggested evaluation workflow

1. Read the full exchange and its supplied context.
2. Mark which claims are explicitly supported, disputed or unresolved.
3. Check each assistant turn against only the information available by that turn.
4. Record unsupported assumptions separately from the human reviewer's decision.
5. Define a use-specific rubric and use qualified human review before drawing conclusions.

Keep related scenario families together when designing train/evaluation splits. The public preview is exposed material, not a fresh held-out test. No claim of non-overlap with a buyer's training data is made.

## Provenance, restrictions and limitations

This is synthetic conversation material, not real customer records or measured production outcomes. The sample demonstrates format and selected situations; it is not a performance benchmark, certification or professional advice. No real-world generalization, fairness, clinical effectiveness, legal compliance, regulatory approval or production safety is established. Claims concerning legal, financial or institution-specific processes require qualified verification for the proposed use.

The preview and full release are subject to their volume-specific terms and applicable third-party/provider restrictions. Raw resale, public redistribution and unrestricted training rights are not included. A named-buyer agreement and intended-use clearance are required for full-release use. This documentation grants no dataset license and does not extend the licenses of other preview files in this repository to V30.

**Public documentation only. No V30 conversation records, private archives, keys or buyer-specific data are published here.**

Documentation updated: December 7, 2026.

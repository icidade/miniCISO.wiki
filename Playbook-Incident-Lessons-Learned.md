# Incident Lessons Learned

## Objective

Turn a failed process, rejected report, or quality miss into a durable improvement in workflow or guidance.

## Inputs

- incident summary
- what happened
- what evidence existed
- what gate failed
- what change would have prevented repetition

## SMEs involved

Usually `chief-of-staff`, the relevant analysis SME, and `security-qa`.

## Flow

1. reconstruct the event
2. identify the failing assumption or gate
3. define preventive controls
4. update workflow, prompt, or template
5. capture the lesson learned

## Gates

- distinguish process failure from target behavior
- tie the lesson to a real preventive change
- QA review if the lesson changes external reporting behavior

## Outputs

- lessons-learned note
- workflow or template changes
- residual risk and follow-up actions

## Limitations

Not every rejected report implies a product vulnerability; some incidents are process failures.

## Sanitized example

Convert an externally rejected candidate into a stricter internal impact gate.

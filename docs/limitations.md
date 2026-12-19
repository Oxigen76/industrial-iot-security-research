# Interpreting the evidence

[Study overview](../README.md) · [Methods](methodology.md) · [Architecture](proposed-architecture.md)

## What the evidence supports

The survey describes how one group of 27 professionals viewed industrial cybersecurity in 2023. The open responses add context about staff knowledge, trust in automation and responsibility for monitoring.

## Where the evidence ends

- **Recruitment.** Industry contacts and referrals can bring together people with similar experiences. The sample cannot represent the whole sector.
- **Response wording.** The agreement scale offered three degrees of agreement and two of disagreement. It had no neutral category. The [counts](findings.md) keep *somewhat agree* separate.
- **Risk ratings.** The mean treats adjacent categories as equally spaced. A small difference in means alone gives little reason to rank one issue ahead of another. The two leading risks differed by a single point across all 27 ratings.
- **Subgroup comparisons.** Several expected counts in the dissertation’s contingency tables are small or zero. This summary reports descriptive results only and draws no conclusions about associations between roles and risk perceptions.
- **Technical performance.** The study did not collect device telemetry, train a detection model or benchmark the proposed architecture.

## A question for future work

Could shared observations help an analyst distinguish a single-device failure from a gateway outage? A future lab could compare a single-sensor alert with a group-level view using synthetic status messages. Useful measures would include time to identify the affected component, missed events and false alarms. These are proposed tests.

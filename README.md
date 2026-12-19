<picture>
  <source media="(max-width: 640px)" srcset="assets/banner-mobile.svg">
  <img src="assets/banner.svg" width="100%" alt="Industrial IoT Security — Edge computing and cloud swarms. BSc dissertation, 2023.">
</picture>

**How could industrial devices help detect unusual behaviour?** This study explores how sensors could share observations at the edge of a network and help security teams investigate changes across a factory.

BSc Computing Technologies · University of Roehampton · 2023

[One-page summary (PDF)](research-summary.pdf) · [Architecture](docs/proposed-architecture.md) · [Survey results](docs/findings.md) · [Methods](docs/methodology.md)

## What the study found

**26 of 27 respondents** agreed or strongly agreed that active monitoring is critical to industrial security. They gave the highest average risk ratings to supplier vulnerabilities and system inconsistencies or communication failures.

Ten participants also answered open questions. Their responses highlighted gaps in the training and technical knowledge needed to work with automated systems.

## Proposed architecture

A *swarm* is a group of connected devices that share observations. If a device stops reporting, a security analyst could compare its behaviour with that of neighbouring devices. A shared outage and a fault on a single sensor would call for different investigations.

<picture>
  <source media="(max-width: 640px)" srcset="assets/architecture-mobile.svg">
  <img src="assets/architecture.svg" width="100%" alt="Operations teams map risks and access paths. A cloud platform supports coordinated monitoring through edge computing, shared device signals, machine learning and human oversight.">
</picture>

*Redrawn from Figure 18, p. 38. The dissertation proposed this model without deploying it or measuring detection performance.*

[Read the model and an illustrative monitoring scenario](docs/proposed-architecture.md)

## Survey results

Each of the 27 cybersecurity professionals rated seven statements and ten risks. The first chart shows all five response categories. The percentages combine the two strongest levels of agreement.

<picture>
  <source media="(max-width: 640px)" srcset="assets/survey-responses-mobile.svg">
  <img src="assets/survey-responses.svg" width="100%" alt="Agreement ranged from 26 of 27 on active monitoring to 7 of 27 on the statement about vulnerable IoT nodes.">
</picture>

*Figures 11–13, pp. 26–28. [Read the response counts and calculation](docs/findings.md#agreement).*

<picture>
  <source media="(max-width: 640px)" srcset="assets/risk-ratings-mobile.svg">
  <img src="assets/risk-ratings.svg" width="100%" alt="Mean risk ratings ranged from 2.04 for cloud breach to 4.26 for supplier vulnerabilities on a five-point scale.">
</picture>

*Table 1, p. 29. [Read all ten ratings](docs/findings.md#perceived-risk). These scores describe perceived risk. The study did not measure incident frequency.*

## Scope and limitations

The study recruited participants through industry contacts and referrals. The results describe this group and cannot establish how well an automated detection system would perform across industrial sites.

[Study limitations](docs/limitations.md) · [Dissertation and figure references](docs/references.md)

Only aggregate findings appear here. The research records, interview transcripts and administrative forms remain private.

# Sentence cards generator handoff

This package is prepared before the handoff with the Customer and completed after it.
The handoff is held in writing, in the group chat, because the live meeting was cancelled with the Customer's agreement.
It links the [Week 9 preparation](reports/week-09/README.md#handoff-preparation).
The private values are in the Week 10 Moodle wrapper, under `## For customer`.

| Item                            | Status                                                                            | Where it lives                                                                                                                                                                                                                                                                           |
| ------------------------------- | --------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| MVP and REL-10                  | Released and deployed; the Customer's decision is pending                         | [Protected tag v0.5.1 and release](https://github.com/itpd-team-6/sentence-cards-generator-team-6/releases/tag/v0.5.1). Production runs the commit `cb579c91795c74ba100c2c162c54742b2523a204` of this tag.                                                                               |
| Repository                      | Public                                                                            | [Product repository](https://github.com/itpd-team-6/sentence-cards-generator-team-6)                                                                                                                                                                                                     |
| Deployment instructions         | Verified on a freshly created VM on 2026-12-05, without the telemetry pipelines   | [docs/deployment.md](docs/deployment.md) and its [verification record](docs/deployment.md#verification-on-a-freshly-created-vm). The Customer asked for this check ([DEC-096](docs/decisions.md#dec-096)).                                                                               |
| Handoff UAT results             | Offered to the Customer to run again in the written handoff, if he feels the need | [docs/user-acceptance-tests.md](docs/user-acceptance-tests.md). The three active tests passed in Sprint 9, as the [Week 9 meeting report](reports/week-09/meeting-report.md#user-acceptance-tests) records.                                                                              |
| Deployed data                   | Only on the VM; no copy outside it                                                | Each environment keeps its data in a database file and in the folder `libraries` next to it ([docs/deployment.md](docs/deployment.md#configuration)). The VM holds this data and is shut down after the handoff. The only documented copy of the data is the backup before a deployment. |
| Product documentation           | Delivered                                                                         | [README.md](README.md), [docs/setup.md](docs/setup.md) and [docs/README.md](docs/README.md)                                                                                                                                                                                              |
| Dashboards and access           | To be provided privately                                                          | Week 10 Moodle wrapper, For customer. [docs/analytics.md](docs/analytics.md) and [docs/observability.md](docs/observability.md) say what the dashboards show.                                                                                                                            |
| Credentials                     | To be provided privately                                                          | Week 10 Moodle wrapper, For customer.                                                                                                                                                                                                                                                    |
| Limitations                     | Open                                                                              | See [Limitations](#limitations).                                                                                                                                                                                                                                                         |
| Open issues                     | Open                                                                              | [Repository Issues page](https://github.com/itpd-team-6/sentence-cards-generator-team-6/issues)                                                                                                                                                                                          |
| Private usability-data deletion | Planned after the handoff                                                         | Dated confirmation in the Week 10 Moodle wrapper, For customer.                                                                                                                                                                                                                          |
| Usability results               | Published                                                                         | [Sanitized usability results](docs/usability-tests/ut-01/results.md)                                                                                                                                                                                                                     |

## Limitations

- **The learner's own model key in the browser is not built.**
  Only the backend asks the language model, with the key of the server ([`DEC-040`](docs/decisions.md#dec-040), [`ADR-004`](docs/architecture/adr/ADR-004.md)).
  A person who runs their own copy sets their own key in the `.env` file, as [docs/setup.md](docs/setup.md) explains.
- **Audio, daily limits, a mobile version that works offline and sign-in are not built.**
  [docs/future-work.md](docs/future-work.md) lists each one with the decision it comes from.
- **The Reorder box has no field that limits the cards due today.**
  The Customer asked for one, and the rule the team chose is recorded and not built ([`DEC-097`](docs/decisions.md#dec-097), [`DEC-099`](docs/decisions.md#dec-099)).
- **The deployment instructions were verified without the telemetry pipelines.**
  The analytics and observability backends were not set up on the new VM, so their instructions in [docs/deployment.md](docs/deployment.md#the-telemetry-pipelines) were not checked on a freshly created VM.
- **There is no hosted copy after the handoff.**
  The product ran on a university VM that only the university network reaches, and the VM is shut down after the handoff.
  To use the product, run your own copy, as the [README](README.md) says.
- **Unresolved failures of the handoff UATs.**
  None are known before the handoff, and this page is updated after it.

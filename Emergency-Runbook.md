This site is hosted on [AWS Amplify](https://aws.amazon.com/amplify/) and is maintained / supported by New Relic's [_Developer Experience_](https://github.com/orgs/newrelic/teams/developer-experience) team. If you have any questions or comments, feel free to [create an issue](https://github.com/newrelic/docs-website/issues/new/choose) or reach out to us at [devexperience@newrelic.com](mailto:devexperience@newrelic.com).

# Helpful links
* [Troubleshooting dashboard](https://staging.one.nr/0e1wZmDZQ6P)
* [#help-dev-experience](https://newrelic.slack.com/archives/CPE597DNY) (for engineering requests)
* [#documentation](https://newrelic.slack.com/archives/C0DSGL3FZ) (for content requests)
* [Alert policy](https://staging.one.nr/0BoQDBP1Ryv)
* Architecture diagram (TODO: add link when [#823](https://github.com/newrelic/docs-website/issues/823) has been completed)

# Troubleshooting
| Scenario | Severity | Resolution |
| - | - | - |
| Site is not loading | ❗ High | [Rollback a release](#rollback-a-release) |
| Functionality is broken | ⚠️ Medium | [Rollback a release](#rollback-a-release) |
| Alert has been triggered | ⚠️ Medium | [Respond to an incident](#respond-to-an-incident) |
| Copy needs to be adjusted | 👀 Unknown | [Create an issue](https://github.com/newrelic/docs-website/issues/new/choose) or ping `@hero` in [#documentation](https://newrelic.slack.com/archives/C0DSGL3FZ) |

## Rollback a release
If the site is not loading, or a piece of functionality is broken, you may will likely need to rollback to a stable release using the following steps:
1. To do.

## Respond to an incident
The following steps are for on-call engineers working at New Relic:
1. Don't panic, you've got this!
2. Check to see if there is already an ongoing incident in [#emergency-room](https://newrelic.slack.com/archives/C0STV9GSU) (or one of the supplemental rooms).
3. If there is not an ongoing incident, start one by following the steps in the [Incident Commander Runbook](https://docs.google.com/document/d/1EfAQi74h1bONoiqgJ3BtJH2ZE7TuUorLGJPbS0IBsAI/edit).
4. Refer to the [**_troubleshooting dashboard_**](https://staging.one.nr/0e1wZmDZQ6P) to get an idea for what could be going on.
5. Look at the [recent deployments](https://github.com/newrelic/docs-website/pulls?q=is%3Apr+is%3Aclosed+base%3Amain) to production to identify a PR that can be reverted.

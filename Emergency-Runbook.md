This site is hosted on [Gatsby Cloud][Gatsby Cloud Product] and is maintained / supported by New Relic's [Developer Enablement][Developer Enablement Github Team] team. If you have any questions or comments, feel free to [create an issue](https://github.com/newrelic/docs-website/issues/new/choose) or reach out to us at <developer-enablement@newrelic.com>.

# Helpful links
* [Troubleshooting dashboard](https://staging.one.nr/0e1wZmDZQ6P)
* [#help-dev-experience](https://newrelic.slack.com/archives/CPE597DNY) (for engineering requests)
* [#documentation](https://newrelic.slack.com/archives/C0DSGL3FZ) (for content requests)
* [#devex-bots](https://newrelic.slack.com/archives/CPRSYR26M) (alert and deployment updates)
* [Alert policy](https://staging.one.nr/0BoQDBP1Ryv)
* [Architecture notes](https://github.com/newrelic/docs-website/wiki/Site-Architecture)

# Troubleshooting
| Scenario | Severity | Resolution |
| - | - | - |
| Site is not loading | ❗ High | [Rollback a release](#rollback-a-release) |
| Functionality is broken | ⚠️ Medium | [Rollback a release](#rollback-a-release) |
| Alert has been triggered | ⚠️ Medium | [Respond to an incident](#respond-to-an-incident) |
| Copy needs to be adjusted | 👀 Unknown | [Create an issue](https://github.com/newrelic/docs-website/issues/new/choose) or ping `@hero` in [#documentation](https://newrelic.slack.com/archives/C0DSGL3FZ) |

## Rollback a release
If the site is not loading, or a piece of functionality is broken, you may will likely need to rollback to a stable release using the following steps. There are two ways to rollback a release:

### Via Gatsby Cloud
If you are an engineer who has access to the Gatsby Cloud UI, the following steps will be the fastest way to rollback a release:

1. Log into Gatsby Cloud using your GitHub login. 
2. Select the `opensource-website` site, main branch.
3. Click the `View production history` button to see all the previous builds that have run.
4. ind the appropriate build corresponding to the release you located from the repo releases. This is the build to roll back to. Click `Publish` to select that build for deployment.
5. That should produce a pop up. Uncheck `Disable automatic deploys` and click `Publish`.
6. Notify the hero in [#help-deven-websites][Help Deven Websites] of the rollback so we can address the underlying issue.

### Via Github
If you do not have access to Amplify, you can perform a rollback using Github:
1. [Find the pull request](https://github.com/newrelic/docs-website/pulls?q=is%3Apr+is%3Aclosed+base%3Amain) (into `main`) that you would like to rollback.
2. Click `Revert` to create a new pull request that undoes this work.
3. Have someone review the rollback and approve the pull request.
4. Once the necessary checks have passed, merge into `main`.
5. A build will be triggered in Amplify. Once complete, the rollback will be released.
6. Notify the engineering team so that the issue which caused the rollback can be addressed.

## Respond to an incident
The following steps are for on-call engineers working at New Relic:
1. Don't panic, you've got this!
2. Check to see if there is already an ongoing incident in [#emergency-room](https://newrelic.slack.com/archives/C0STV9GSU) (or in [2](https://newrelic.slack.com/archives/C10R2M1KQ), [3](https://newrelic.slack.com/archives/C10R9P8NB), and [4](https://newrelic.slack.com/archives/C016QC6HVLM)).
3. If there is not an ongoing incident, start one by following the steps in the [Incident Commander Runbook](https://docs.google.com/document/d/1EfAQi74h1bONoiqgJ3BtJH2ZE7TuUorLGJPbS0IBsAI/edit).
4. Refer to the [**_troubleshooting dashboard_**](https://staging.one.nr/0e1wZmDZQ6P) to get an idea for what could be going on.
5. Look at the [recent deployments](https://github.com/newrelic/docs-website/pulls?q=is%3Apr+is%3Aclosed+base%3Amain) to production to identify a PR that can be reverted.

## Common Issues

### Build Failing
```
TypeError:Cannot read property 'slug' of undefined
```
If you run into this error, it is likely the generic error coming from Gatsby ([#1164](https://github.com/newrelic/docs-website/issues/1164)). The solution to this is to "reset" the cache by making an update to one of the `gatsby-` files.

[//]: # (Link References)  

[Gatsby Cloud Product]: https://www.gatsbyjs.com/products/cloud/ "Gatsby Cloud"  
[Developer Enablement Email]: developer-enablement@newrelic.com "Developer Enablement Email"  
[Developer Enablement Github Team]: https://github.com/orgs/newrelic/teams/developer-enablement "Developer Enablement Github Team"  
[Help Deven Websites]: https://newrelic.slack.com/archives/C01R2TB8BUZ "#help-deven-websites slack channel"

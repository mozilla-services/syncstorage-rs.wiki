## Workflow

We track our workflow internally via Jira, but synchronize our work to issues in this repository. The [deprecated GitHub board](https://github.com/orgs/mozilla-services/projects/10) will eventually be cleaned out and phased out. 

## Best Practices

* We follow these [Rust security related best practices](https://github.com/mozilla-services/websec-check/blob/master/rust.md).

## Troubleshooting

* See the [main project README](https://github.com/mozilla-services/syncstorage-rs#troubleshooting) for detailed troubleshooting instructions.

## PR Process

* See the [main project CONTRIBUTING.md section on PRs](https://github.com/mozilla-services/syncstorage-rs/blob/master/CONTRIBUTING.md#sending-pull-requests).
* When opening a PR, please be sure to use the existing project [PR Template](https://github.com/mozilla-services/syncstorage-rs/blob/master/PULL_REQUEST_TEMPLATE.md).
* Please try to provide detailed testing instructions for reviewers; your code should be reviewed, but we also try to do a review for functional changes that aren’t already covered by automated tests.

## Dependency Upgrades

* For minor upgrades, we're using dependabot.
* For major upgrades, we typically review once per quarter. However if you have a specific request, let us know.
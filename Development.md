## Workflow

We track our workflow using [this GitHub board](https://github.com/orgs/mozilla-services/projects/10). 
* Newly filed issues do not appear there automatically, so make sure to add them to the board if you’re filing.
* The “scheduled” column is what we intend to actively work on during any given week. We prune the “done” column every week or two, so it’s usually a good place to look for recently completed issues.
* For estimation, we use GitHub labels and follow [this guide](https://github.com/mozilla-services/services-engineering/blob/master/docs/estimation.md) when adding/adjusting estimates.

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
## Deployments
A set of conditions around systems deployment; jenkins config and deployments, circleci services, k8s configuration restrictions, lives [here](https://github.com/mozilla-services/cloudops-deployment).

## Logging & Monitoring

Lives in [this internal doc](https://docs.google.com/document/d/1nYJA8-W8sTCo8vlUwlVCu1zTRNbx6SEiWZsM5JnzEDE/edit#).

### Metric definitions

Within Grafana, there are a number of custom metrics that you can explore. These are all prefixed with “syncstorage” and include:

* [storage.pool.connections.active](https://github.com/mozilla-services/syncstorage-rs/blob/master/src/db/mod.rs#L298): active connections in a connection pool
* [storage.pool.connections.idle](https://github.com/mozilla-services/syncstorage-rs/blob/master/src/db/mod.rs#L304): idle connections in a connection pool
* [distinct_fxa_uid](https://github.com/mozilla-services/syncstorage-rs/blob/master/tools/spanner/count_users.py#L58): used to count users of the service. See here for current count.

## Config Vars

For non-confidential default config variable values, the simplest way to get them updated across the various envs is to merge the default into master, ie [here](https://github.com/mozilla-services/syncstorage-rs/blob/master/src/settings.rs#L73).
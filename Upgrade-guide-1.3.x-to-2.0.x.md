## Removed Configuration Options

The following configuration options have been removed, so Dropwizard configuration files should no longer use these options

- `soLingerTime`: the configuration option would have become a noop anyways. See [#2490](https://github.com/dropwizard/dropwizard/pull/2490) for more info
- `blockingTimeout`: was previously used as an internal jetty failsafe mechanism, [and that use case was no longer deemed necessary](https://github.com/eclipse/jetty.project/issues/2525). If one had previously used `blockingTimeout` to discard slow clients, please use the new configuration options `minRequestDataPerSecond` and `minResponseDataPerSecond`
- `minRequestDataRate`: has been renamed to `minRequestDataPerSecond` and changed from a number to a size like "100 bytes"



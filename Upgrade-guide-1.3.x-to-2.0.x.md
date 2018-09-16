## Removed Configuration Options

The following configuration options have been removed, so Dropwizard configuration files should no longer use these options

- `soLingerTime`: the configuration option would have become a noop anyways. See [#2490](https://github.com/dropwizard/dropwizard/pull/2490) for more info
- `blockingTimeout`: was previously used as an internal jetty failsafe mechanism, [and that use case was no longer deemed necessary](https://github.com/eclipse/jetty.project/issues/2525). If one had previously used `blockingTimeout` to discard slow clients, please use the new configuration options `minRequestDataPerSecond` and `minResponseDataPerSecond`
- `minRequestDataRate`: has been renamed to `minRequestDataPerSecond` and changed from a number to a size like "100 bytes"

## More Secure TLS

Dropwizard 2.0, by default, only allows cipher suites that support forward secrecy. The only cipher suites newly disabled are those under `TLS_RSA_*`. Clients who don't support forward secrecy (expected to be a small amount) may now find that they can't communicate with a Dropwizard 2.0 server. If necessary one can override what cipher suites are blacklisted using the `excludedCipherSuites` configuration option.

Dropwizard 2.0, by default, only supports TLS 1.2. While Dropwizard 1.x effectively only supported TLS 1.2, due to the supported cipher suites, one could still conceivably configure their server or receive a client that could negotiate a TLS 1.0 or 1.1 connection. One can still decide what TLS protocols are on the blacklist by configuring `excludedProtocols`
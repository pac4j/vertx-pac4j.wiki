You need to define the security configuration (authentication and authorization mechanisms) in a `Config` component.

**>> Read the [documentation](http://www.pac4j.org/docs/config.html) of the `Config` component**.

It can be built via a configuration factory (`org.pac4j.core.config.ConfigFactory`).

See a [full example here](https://github.com/pac4j/vertx-pac4j-demo/blob/master/src/main/java/org/pac4j/vertx/config/Pac4jConfigurationFactory.java).

For HTTP sessions and SSO logout mappings, including the optional `org.pac4j.vertx.core.store` components, see [Session stores and clustering](https://github.com/pac4j/vertx-pac4j/wiki/Session-stores-and-clustering).

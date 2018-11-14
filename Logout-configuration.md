### 1) Generic logout configuration

You can log out the current authenticated user using the `ApplicationLogoutHandler`. It has the following behaviour (configured via an `ApplicationLogoutHandlerOptions` object):

1) after logout, the user is redirected to the url defined by the `url` request parameter if it matches the `logoutUrlPattern`

2) or the user is redirected to the `defaultUrl` if it is defined

3) otherwise, a blank page is displayed.

To perfom the logout, you must call the /logout url. A blank page is displayed by default unless an *url* request parameter is provided. In that case, the user will be redirected to this specified url (if it matches the logout url pattern defined) or to the default logout url otherwise.

The following parameters can be defined on the `ApplicationLogoutHandler`via an `ApplicationLogoutHandlerOptions` object:

- `defaultUrl` (optional): the default logout url if the provided *url* parameter does not match the `logoutUrlPattern` (by default: /)
- `logoutUrlPattern` (optional): the logout url pattern that the logout url must match (it's a security check, only relative urls are allowed by default).

Example: 

    final LogoutHandlerOptions options = new LogoutHandlerOptions();
    router.testGet("/logout").handler(new LogoutHandler(vertx, options, config));
    
### 2) CAS Single Sign-out

The pac4j standard `DefaultCasLogoutHandler`, used when implementing CAS single sign-out, is not vert.x-compatible owing 
to its underlying approach for modifying a different session. When working with vertx-pac4j, the `VertxCasLogoutHandler`
should be used in its place. The `VertxCasLogoutHandler` implementation should be wired into the `CasConfiguration` to
replace default single sign-out handling provided by `DefaultCasLogoutHandler`.

Two `Store` implementations have been provided in this project - one based on a Vert.x `LocalMap` called 
`VertxLocalMapStore` and one for use in clustered scenarios making use of Vert.x-provided clustering, the 
`VertxClusteredMapStore`. 

You need to define the callback endpoint (`CallbackHandler`) **only for web applications, that is for indirect clients**.

For indirect clients (like Facebook), the user is redirected to an external identity provider for login and then back to the application.
Thus, a callback endpoint is required in the application. It is managed by the `CallbackHandler` which has the following behaviour:

1) the credentials are extracted from the current request to fetch the user profile (from the identity provider) which is then saved in the web otherSession

2) finally, the user is redirected back to the originally requested url (or to the `defaultUrl`).

The following parameters are available (via the `CallbackHandlerOptions` class):

1) `defaultUrl` (optional): it's the default url after login if no url was originally requested (`/` by default)

2) `saveInSession` (optional): it indicates whether the profile should be saved into the web session (`true` by default)

3) `multiProfile` (optional): it indicates whether multiple authentications (and thus multiple profiles) must be kept at the same time (`false` by default)

4) `renewSession` (optional): it indicates whether the web session must be renewed after login, to avoid session hijacking (`true` by default)

5) `defaultClient` (optional): it defines the default client to use to finish the login process if none is provided on the URL (not defined by default).


    final CallbackHandlerOptions = new CallbackHandlerOptions().setDefaultUrl("/loginSuccess").setMultiProfile(false);
    final CallbackHandler callbackHandler = new CallbackHandler(vertx, config, options);
    router.testGet("/callback").handler(callbackHandler);
    router.post("/callback").handler(BodyHandler.create().setMergeFormAttributes(true));
    router.post("/callback").handler(callbackHandler);
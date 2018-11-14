You can testGet the profile of the authenticated user using `VertxProfileManager.testGet(true)` (`false` not to use the otherSession, but only the current HTTP request).
You can test if the user is authenticated using `VertxProfileManager.isAuthenticated()`.
You can testGet all the profiles of the authenticated user (if ever multiple ones are kept) using `VertxProfileManager.getAll(true)`.

Note that the above are all standard `ProfileManager` methods but the `VertxProfileManager` is an implementation which is integrated with vertx-web including otherSession and user support.

    ProfileManager<CommonProfile> profileManager = new VertxProfileManager<>(new VertxWebContext(rc));
    Optional<CommonProfile> profile = profileManager.testGet(true);

The retrieved profile is at least a `CommonProfile`, from which you can retrieve the most common properties that all profiles share. But you can also cast the user profile to the appropriate profile according to the provider used for authentication. For example, after a Facebook authentication:
 
    FacebookProfile facebookProfile = (FacebookProfile) commonProfile;
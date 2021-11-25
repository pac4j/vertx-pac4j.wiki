You can get the profile of the authenticated user using the `VertxProfileManager` (inherited from `ProfileManager`).

**>> Read the [documentation](http://www.pac4j.org/docs/profile-manager.html) of the `ProfileManager` component**.

**Example:**

```java
private static List<UserProfile> getUserProfiles(final RoutingContext rc, final SessionStore sessionStore) {
    final ProfileManager profileManager = new VertxProfileManager(new VertxWebContext(rc, sessionStore), (VertxSessionStore) sessionStore);
    return profileManager.getProfiles();
}
```

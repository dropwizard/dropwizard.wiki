# MigratingAuth

See Diff [Working upgrade of example app from 8.1 to 9](https://github.com/dropwizard/dropwizard/compare/v0.8.1...carlo-rtr:upgradeDW8to9)

1. Any custom types representing a user need to implement the `Principal` interface
2. In your `Application#run` add
   
   ````java
   environment.jersey().register(RolesAllowedDynamicFeature.class);`
   ````

3. Write a function that maps an `AuthFilter.Tuple` to a `SecurityContext`

    ````java
    final String validUser = "testUser";
    final String validRole = "admin";
    final Function<AuthFilter.Tuple, SecurityContext> securityContextFunction =
            new Function<AuthFilter.Tuple, SecurityContext>() {
                @Override
                public SecurityContext apply(final AuthFilter.Tuple input) {
                    return new SecurityContext() {
                        @Override
                        public Principal getUserPrincipal() {
                            return input.getPrincipal();
                        }

                        @Override
                        public boolean isUserInRole(String role) {
                            return getUserPrincipal() != null
                                    && validUser.equals(getUserPrincipal().getName())
                                    && validRole.equals(role);
                        }

                        @Override
                        public boolean isSecure() {
                            return input.getContainerRequestContext().getSecurityContext().isSecure();
                        }

                        @Override
                        public String getAuthenticationScheme() {
                            return SecurityContext.BASIC_AUTH;
                        }
                    };
                }
            };
    ````

4. Create an `AuthFilter` using your `Authenticator` and `SecurityContextFunction`

    ````java
    final BasicCredentialAuthFilter<User> userBasicCredentialAuthFilter =
            new BasicCredentialAuthFilter.Builder<User, ExampleAuthenticator>()
                    .setAuthenticator(new ExampleAuthenticator())
                    .setRealm("SUPER SECRET STUFF")
                    .setSecurityContextFunction(securityContextFunction)
                    .buildAuthFilter();
    ````
    
5. Register `AuthDynamicFeature` with your `AuthFilter`

    ````java
    environment.jersey().register(new AuthDynamicFeature(userBasicCredentialAuthFilter));
    ````
    
6. Register the `AuthValueFactoryProvider.Binder` so with your custom user type if you have one

    ````java
    environment.jersey().register(new AuthValueFactoryProvider.Binder(User.class));
    ````
    
7. Annotate resources methods that already have `@Auth` with `@RolesAllowed("admin")` where admin is a role

    ````shell
    $ curl 'testUser:secret@localhost:8080/protected'
    Hey there, testUser. You know the secret!
    ````
    
# MigratingAuth

1. Any custom types representing a User need to implement the `Principal` interface 
2. in your `Application#run` add `environment.jersey().register(RolesAllowedDynamicFeature.class);`
3. Write a function that Maps an `AuthFilter.Tuple` to a `SecurityContext`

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
4. Create an `AuthFilter` using your `Authenticator` and `SecurityContextFunction` 

				final BasicCredentialAuthFilter<User> userBasicCredentialAuthFilter =
				    new BasicCredentialAuthFilter.Builder<User, ExampleAuthenticator>()
				    .setAuthenticator(new ExampleAuthenticator())
				    .setRealm("SUPER SECRET STUFF")
				    .setSecurityContextFunction(securityContextFunction).buildAuthFilter();
5. Register `AuthDynamicFeature` with your `AuthFilter`
`        environment.jersey().register(new AuthDynamicFeature(userBasicCredentialAuthFilter);`


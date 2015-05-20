# MigratingAuth

in your `Application#run`
`environment.jersey().register(RolesAllowedDynamicFeature.class);`


Any custom types representing a User need to implement the `Principal` interface
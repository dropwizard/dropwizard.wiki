# MigratingAuth

1. Any custom types representing a User need to implement the `Principal` interface 
2. in your `Application#run` add `environment.jersey().register(RolesAllowedDynamicFeature.class);`
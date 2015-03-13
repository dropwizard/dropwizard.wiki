* Update m-compiler-p source and target to 1.7 (think most ppl are on 1.7 now, but we were still running 1.6 at the time)
* Replace maven dependencies from com.yammer.dropwizard to io.dropwizard
* Replace package statements from com.yammer.dropwizard to io.dropwizard throughout the codebase
* Update configuration class to use DataSourceFactory
* Update Hibernate bundle, override getDataSourceFactory
* Update Migrations bundle to override getDataSourceFactory﻿
* Added dropwizard-assets and dropwizard-assets-freemarker to dependencies
* Updated application to override getName() instead of providing the bundle with the name
* Changed how resources are added from environment.addResource(resource) to environment.jersey().register(resource)
* Once everything is compiling, rename *Service class to *Application
* Change test classes extending ResourceTest to use ResourceTestRule
* Convert app.yml to new server layout (see ServerFactory and ConnectorFactory)
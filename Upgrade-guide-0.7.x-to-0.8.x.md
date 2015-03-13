# Migration of Apache Commons Lang

The classes were moved to a new package. You have to update the corresponding imports:

search for: `org.apache.commons.lang.`  
replace with: `org.apache.commons.lang3.`

# Use assertions from AssertJ

Instead of the FEST assertions you should use the AssertJ assertions:

search for: `org.fest.assertions.api.Assertions.`  
replace with: `org.assertj.core.api.Assertions.`
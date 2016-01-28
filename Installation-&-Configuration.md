# Installation

    bower install ngRights

# Configuration

To configure the ngRights library, you may use the ngRightsProvider provider, which API is defined 

    /* 
     * Sets the rules used by the library to assess if an element should be displayed
     * The ruleset parameter is an array of rules tha follow the [rule structure](Rule structure)
     */
    ngRightsProvider.setRules(ruleset)

    /* 
     * Tell the provider to load rules from a specific URL
     * This will check the cache first before attepting to download the file.
     * The file must be a ruleset (array of rules) in JSON format.
     */
    ngRightsProvider.setRulesUrl(url)

    ngRightsProvider.setSubjectGenerator(callback)


    
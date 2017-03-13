Since the underlying data store for the UX data is Elastic Search, using Kibana to access this data is very easy.  If you used the default docker-compose configuration, kibana is accessible on your server on port 5601.

http://opp-ui.mydomain.com:5601

When kibana first loads it will want you to setup your index pattern.

For the UX data, the index name is **wpt-summary** and the time-field name is **completed**

The data has been stripped a bit so it will perform better in elastic search but the schema is pretty much the same as the default XML schema in the webpagetest documentation found here:  https://sites.google.com/a/webpagetest.org/docs/advanced-features/webpagetest-restful-apis#TOC-Getting-test-results

The following root level object was added as metadata for the test.  


label: {
   full: "",
   full: "",
   full: "",
   full: "",
   full: "",
   full: "",

        labelMap.put("environment", labelParts[0]);
        labelMap.put("application", labelParts[1]);
        labelMap.put("page", labelParts[2]);
        labelMap.put("location", labelParts[3]);
        labelMap.put("browser", labelParts[4]);
        labelMap.put("connection", labelParts[5]);
        String misc = (labelParts.length > 6) ? labelParts[6] : "";
        labelMap.put("misc", misc);
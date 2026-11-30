**Unreleased**

* Migrated IPinfo to the Splunk SOAR SDK app layout
* Raised the minimum supported Splunk SOAR version to 7.0.0
* Removed Python 3.9 support; the app now supports Python 3.13 and 3.15
* lookup ip results are now shown in a custom widget with an offline world map and a details table, replacing the built-in map widget
* Added the make request action to call any ipinfo.io endpoint with the asset's token
* Added a 30 second timeout to ipinfo.io requests
* Error messages now show only the HTTP status code and ipinfo.io's error text, with the API token redacted, instead of the raw ipinfo.io response
* lookup ip, lookup asn and test connectivity now fail on a redirect or a reply that is not a JSON object, instead of treating it as a result
* A failed lookup asn still shows "<ASN> | failed" in the results table, as before; the result now also stores one data item with status "failed"
* make request completes for any HTTP status, including 404 and 500, and shows the status code in its summary and message; playbooks should branch on action_result.data.\*.status_code

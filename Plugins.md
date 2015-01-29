#POST /plugins
**Description:** Adds a plugin to the collection (use POST /plugins/{pluginId}/files to add files to the plugin)
##Parameters
Parameter|Description
---|---
apiKey|Developers individual API key. Required privilege is "PostPlugin"
##Example request
    POST http://api.sc4buddy.sexyfishhorse.com/plugins

**Payload:**  

	{
		"Name" : "My plugin",
		"Author" : "SexyFishHorse",
		"Link" : "http://example.com/link/to/plugin.html?pluginId=123",
		"Description" : "This is my awesome plugin\nI've spent a lot of time on this. I hope you enjoy it :)"
	}
##Example response
    201 Created  
  
**Response content:**

	{
		"Id" : "7020e783-7c2d-4edd-b9b8-c1551aeda590",
		"Name" : "My plugin",
		"Author" : "SexyFishHorse",
		"Link" : "http://example.com/link/to/plugin.html?pluginId=123",
		"Description" : "This is my awesome plugin\nI've spent a lot of time on this. I hope you enjoy it :)"
	}
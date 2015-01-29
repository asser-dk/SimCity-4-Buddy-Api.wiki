#GET /files
**Description:** Lists all plugins.
## Parameters
Parameter|Description
---|---
page|The page for the pagination. Default is 1
perPage|Maximum number of objects returned. Default and maximum is 100.
orderBy|The order in which the results should be displayed. valid fields are "filename.asc" or "filename.desc". "asc" or "desc" means ascending or descending. Default is "filename.asc".

##Example request
    GET http://api.sc4buddy.sexyfishhorse.com/files?page=1&perPage=100&orderBy=filename.asc
##Example result
    [
        {
            "Id": "A5F72B40-E161-48C8-87D7-6AD9137078E8",
            "Checksum": "7cbf00fcacd4fbfc9aadc780e3893e18",
            "Filename": "BlaM MX 3x4 Fire Station # 38_f215b461.SC4Lot",
            "Plugin": "4705A72E-CB8D-4ACD-B77A-358C024FA487"
        },
        {
            "Id": "506B3A55-A0D2-4C50-AE19-94D8562E54ED",
            "Checksum": "9f88138db0f659eff579b6f79ab2b2d6",
            "Filename": "BlaM_Fire Station-0x5ad0e817_0xd211c5c0_0x30000.SC4Model",
            "Plugin": "4705A72E-CB8D-4ACD-B77A-358C024FA487"
        },
        {
            "Id": "BCDA84AF-394E-47AF-B984-27259301F537",
            "Checksum": "b5049d7a1ef5b4adb8779e636c7784d1",
            "Filename": "BlaM_Fire Station-0x6534284a-0x106aa2a2-0xb2147dac.SC4Desc",
            "Plugin": "4705A72E-CB8D-4ACD-B77A-358C024FA487"
        },
        {
            "Id": "A4BF66B7-69C6-4142-A2C0-A99E77C93447",
            "Checksum": "3b8499ec78e55753b14ef470d449af8c",
            "Filename": "Props4FireStationDuhh.dat",
            "Plugin": "4705A72E-CB8D-4ACD-B77A-358C024FA487"
        }
    ]
#POST /files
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
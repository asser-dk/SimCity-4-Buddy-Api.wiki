#GET
**Description:** Gets info for a specific plugin.
##Example request
    GET http://api.sc4buddy.sexyfishhorse.com/plugins/C9E4EC71-8545-427E-9761-B4EB1ACA1AD9
##Example response
    {
        "Id": "C9E4EC71-8545-427E-9761-B4EB1ACA1AD9",
        "Name": "My plugin",
        "Author": "SexyFishHorse",
        "Link": "http://example.com/link/to/plugin.html?pluginId=123",
        "Description": "This is my awesome plugin\nI've spent a lot of time on this. I hope you enjoy it :)"
    }
#PUT
**Description:** Updates an existing plugin
##Parameters
Parameter|Description
---|---
apiKey|Developers individual API key. Required privilege is "PutPlugin"

##Example request

    PUT http://api.sc4buddy.sexyfishhorse.com/plugins/C9E4EC71-8545-427E-9761-B4EB1ACA1AD9?apikey=8ad97e8c-495b-40d3-9569-d101d562a6f4

**Payload**

    {
        "Name": "My updated plugin",
        "Author": "SexyFishHorse",
        "Link": "http://example.com/link/to/plugin.html?pluginId=123",
        "Description": "This is my awesome plugin\nI've spent a lot of time on this. I hope you enjoy it :)"
    }

## Example response
    200 OK

**Response content:**

    {
        "Id": "C9E4EC71-8545-427E-9761-B4EB1ACA1AD9",
        "Name": "My updated plugin",
        "Author": "SexyFishHorse",
        "Link": "http://example.com/link/to/plugin.html?pluginId=123",
        "Description": "This is my awesome plugin\nI've spent a lot of time on this. I hope you enjoy it :)"
    }
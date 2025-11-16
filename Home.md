## MCP (?) provides description of tools

In the following `self.mcp.session` is the `session` in an instance of `MCPClient` where `session` is initialised thus

```
        self.session: Optional[ClientSession] = None
``` 


```
response = await self.mcp.session.list_tools()
        available_tools = [{
            "name": tool.name,
            "description": tool.description,
            "input_schema": tool.inputSchema
        } for tool in response.tools]
```

Yields

```
[{'name': 'get_weather',
  'description': 'Get weather forecast for a location.\n'
                 '\n'
                 '    Args:\n'
                 '        latitude: Latitude of the location\n'
                 '        longitude: Longitude of the location\n'
                 '    ',
  'input_schema': {'properties': {'latitude': {'title': 'Latitude',
                                               'type': 'number'},
                                  'longitude': {'title': 'Longitude',
                                                'type': 'number'}},
                   'required': ['latitude', 'longitude'],
                   'title': 'get_weatherArguments',
                   'type': 'object'}}]
```
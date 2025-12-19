# 03 - HTTP Tools Agent

This example demonstrates how to create an agent that uses HTTP tools to call external APIs or services.

## What It Does

This agent can make HTTP requests to external services, REST APIs, or internal services. This is useful for integrating with:
- External APIs (weather, news, etc.)
- Internal microservices
- Webhooks
- Any HTTP-based service

## Agent Configuration

The agent demonstrates:
- Configuring HTTP tools with endpoints
- Setting up authentication (API keys, tokens)
- Handling different HTTP methods (GET, POST, PUT, DELETE)
- Custom headers and request bodies

## Example Use Cases

HTTP tools enable:
- Calling external REST APIs
- Integrating with web services
- Triggering webhooks
- Fetching data from HTTP endpoints
- Sending notifications

## Deployment

```bash
# From project root
./kagent-cluster install-agent 03-http-tools
```

## Configuration Notes

This example includes a placeholder HTTP tool. To use real HTTP tools:

1. **Update the HTTP tool configuration** in the agent YAML
2. **Set the correct endpoint URL**
3. **Configure authentication** if needed (API keys, tokens)
4. **Define request/response schemas**

## Example HTTP Tool Configuration

```yaml
tools:
  - type: HttpTool
    httpTool:
      name: weather-api
      description: Get weather information for a location
      method: GET
      url: https://api.weather.com/v1/forecast
      headers:
        Authorization: "Bearer ${API_KEY}"
      queryParams:
        - name: location
          description: City name or coordinates
```

## Learning Points

- How to configure HTTP tools
- How to set up authentication
- How to define request parameters
- How to handle HTTP responses
- Integrating external services with agents

## Testing

Once deployed, try asking:
- "What's the weather in San Francisco?" (if configured with weather API)
- "Call the API to get user information"
- "Fetch data from the external service"


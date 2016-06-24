# REST API v1

Cluster Broccoli provides an RESTful HTTP API for managing templates and instances. It is also used by the [Web UI](https://github.com/FRosner/cluster-broccoli/wiki/Web-UI), which utilizes [Restangular](https://github.com/mgonto/restangular) to submit the API calls.

There are two nouns in Cluster Broccoli: Templates and instances. A template is used to spawn new instances replacing variables with specified values. An instance has a status and a set of services. Cluster Broccoli queries Nomad for getting the status of an instance, while using Consul for discovering services associated with it.

## Templates

### /api/v1/templates

The general templates endpoint is used to query existing templates. Templates are read-only and will be loaded on application start-up.

#### GET

**Description:** List all available templates.

**Parameters:** None.

**Returns:**

```json
[
  "http-server",
  "jupyter",
  "zeppelin"
]
```

### /api/v1/templates/<templateId>

The specific templates endpoint is used to get more detailed information about a template.

#### GET

**Description:** Queries a single template for a description, the `template.json` content and a list of customizable parameters.

**Parameters:** None.

**Returns:**

```json
{
  "id": "jupyter",
  "template": "{\n    \"Job\": {\n        \"Region\": \"global\",\n        \"ID\": \"{{id}}\", ... \n}",
  "description": "Open source, interactive data science and scientific computing across over 40 programming languages.",
  "parameters": [
    "id"
  ]
}
```

## Instances

### /api/v1/instances

#### GET

#### POST

### /api/v1/instances/<instanceId>

#### GET

#### POST

#### DELETE
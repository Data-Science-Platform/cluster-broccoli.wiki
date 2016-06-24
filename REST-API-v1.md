# REST API v1

Cluster Broccoli provides an RESTful HTTP API for managing templates and instances. It is also used by the [Web UI](https://github.com/FRosner/cluster-broccoli/wiki/Web-UI), which utilizes [Restangular](https://github.com/mgonto/restangular) to submit the API calls.

There are two nouns in Cluster Broccoli: Templates and instances. A template is used to spawn new instances replacing variables with specified values. An instance has a status and a set of services. Cluster Broccoli queries Nomad for getting the status of an instance, while using Consul for discovering services associated with it.

## Templates

### /api/v1/templates

The templates endpoint is used to query existing templates. Templates are read-only and will be loaded on application start-up.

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

#### GET

## Instances

### /api/v1/instances

#### GET

#### POST

### /api/v1/instances/<instanceId>

#### GET

#### POST

#### DELETE
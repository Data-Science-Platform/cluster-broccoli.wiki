# REST API v1

Cluster Broccoli provides an RESTful HTTP API for managing templates and instances. It is also used by the [Web UI](https://github.com/FRosner/cluster-broccoli/wiki/Web-UI), which utilizes [Restangular](https://github.com/mgonto/restangular) to submit the API calls.

There are two nouns in Cluster Broccoli: Templates and instances. A template is used to spawn new instances replacing variables with specified values. An instance has a status and a set of services. Cluster Broccoli queries Nomad for getting the status of an instance, while using Consul for discovering services associated with it.

## Table of Contents

* [Templates](#templates)
  * [/api/v1/templates](#apiv1templates)
  * [/api/v1/templates/\<templateId\>](#apiv1templatestemplateid)
* [Instances](#instances)
  * [/api/v1/instances](#apiv1instances)
  * [/api/v1/instances/\<instanceId\>](#apiv1instancesinstanceid)

## Templates

A template defines the structure of a Nomad job. It consists of an ID, a description, the Nomad job JSON template  including variable parameters.

### /api/v1/templates

The general templates endpoint is used to query existing templates. Templates are read-only and will be loaded on application start-up.

#### GET

**Description:** Lists all available templates.

**Parameters:** None.

**Example query:**

```sh
curl 'localhost:9000/api/v1/templates'
```

**Example return value:**

```
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=utf-8
```

```json
[
  "http-server",
  "jupyter",
  "zeppelin"
]
```

### /api/v1/templates/\<templateId\>

The specific templates endpoint is used to get more detailed information about a template.

#### GET

**Description:** Queries a single template.

**Parameters:** None.

**Example query:** 

```sh
curl 'localhost:9000/api/v1/templates/jupyter'
```
**Example return value:**

```
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=utf-8
```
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

An instance represents a template with all parameter values being set. It is used to submit a Nomad job to the cluster. It consists of an ID, the template it is derived from, a parameter value mapping, a status, and a set of services.

### /api/v1/instances

The general instances endpoint is used to get all created instances, as well as creating new instances.

#### GET

**Description:** Lists all created instances.

**Parameters:** `templateId` (optional).

**Example query:**

```sh
curl 'localhost:9000/api/v1/instances?templateId=http-server'
```

**Example return value:**

```
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=utf-8
```
```json
[
  {
    "id": "my-http-server",
    "template": {
      "id": "http-server",
      "template": "{\n    \"Job\": {\n        \"Region\": \"global\",\n        \"ID\": \"{{id}}\",\n ... \n} \n}",
      "description": "A simple Python HTTP request handler. This class serves files from the current directory and below, directly mapping the directory structure to HTTP requests.",
      "parameters": [
        "id"
      ]
    },
    "parameterValues": {
      "id": "my-http-server"
    },
    "status": "running",
    "services": {
      "my-http-server-web-ui": {
        "name": "my-http-server-web-ui",
        "protocol": "http",
        "address": "127.0.0.1",
        "port": 8000
      }
    }
  }
]
```

#### POST

**Description:** Creates a new instance.

**Parameters:** Creation request JSON (`templateId`, `parameters`).

**Example query:**

```sh
curl -H 'Content-Type: application/json' \
  -X POST -d '{ "templateId": "http-server", "parameters": { "id": "my-http" } }' \
  'http://localhost:9000/api/v1/instances'
```

**Example return value:**

```
< HTTP/1.1 201 Created
< Location: /api/v1/instances/my-http
< Content-Type: application/json; charset=utf-8
```

```json
{
  "id": "my-http",
  "template": {
    "id": "http-server",
    "template": "{\n    \"Job\": {\n        \"Region\": \"global\",\n        \"ID\": \"{{id}}\",\n ... }\n }",
    "description": "A simple Python HTTP request handler. This class serves files from the current directory and below, directly mapping the directory structure to HTTP requests.",
    "parameters": [
      "id"
    ]
  },
  "parameterValues": {
    "id": "my-http"
  },
  "status": "stopped",
  "services": {}
}
```

### /api/v1/instances/\<instanceId\>

The specific instances endpoint is used to get details about, change the status of and delete single instances.

#### GET

**Description:** Queries a single instance.

**Parameters:** None.

**Example query:**

```sh
curl 'localhost:9000/api/v1/instances/my-http-server'
```

**Example return value:**

```
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=utf-8
```

```json
{
  "id": "my-http-server",
  "template": {
    "id": "http-server",
    "template": "{\n    \"Job\": {\n        \"Region\": \"global\",\n        \"ID\": \"{{id}}\",\n ... }\n}",
    "description": "A simple Python HTTP request handler. This class serves files from the current directory and below, directly mapping the directory structure to HTTP requests.",
    "parameters": [
      "id"
    ]
  },
  "parameterValues": {
    "id": "my-http-server"
  },
  "status": "running",
  "services": {
    "my-http-server-web-ui": {
      "name": "my-http-server-web-ui",
      "protocol": "http",
      "address": "127.0.0.1",
      "port": 8000
    }
  }
}
```

#### POST

**Description:** Sends a status update request to an instance.

**Parameters:** `desiredStatus`.

**Example query:**

```sh
curl -H 'Content-Type: application/json' \
  -X POST -d '"running"' \
  'http://localhost:9000/api/v1/instances/my-http-server'
```

**Example return value:**

```
< HTTP/1.1 200 OK
< Content-Type: application/json; charset=utf-8
```

```json
{
  "id": "my-http-server",
  "template": {
    "id": "http-server",
    "template": "{\n    \"Job\": {\n        \"Region\": \"global\",\n        \"ID\": \"{{id}}\",\n ... }\n }",
    "description": "A simple Python HTTP request handler. This class serves files from the current directory and below, directly mapping the directory structure to HTTP requests.",
    "parameters": [
      "id"
    ]
  },
  "parameterValues": {
    "id": "my-http-server"
  },
  "status": "pending",
  "services": {}
}
```

#### DELETE

**Description:** Stops and deletes an instance.

**Parameters:** None.

**Example query:**

```sh
curl -X DELETE 'localhost:9000/api/v1/instances/my-http-server'
```

**Example return value:**

```
< HTTP/1.1 200 OK
```
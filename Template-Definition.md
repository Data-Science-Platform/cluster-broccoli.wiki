## Templates Directory

On startup, Cluster Broccoli tries to read job templates from the templates directory. The default location is `templates`, but it can be configured by setting `broccoli.templatesDir`.

The directory must contain one sub-directory for each template. These template directories contain a template for a Nomad job (`template.json`) and an optional description text file (`description.txt`).

### Example Directory Layout

```
templates
├── http-server
│   ├── description.txt
│   └── template.json
├── jupyter
│   ├── template.hcl
│   └── template.json
└── zeppelin
    ├── description.txt
    ├── template.hcl
    └── template.json
```

## Template Definition

### Description File

The description file contains a small description of the template. It will be shown in the user interface to explain what to expect when creating a new instance based on this template.

### Nomad JSON Template File

The template file is basically a [Nomad job file in JSON format](https://www.nomadproject.io/docs/jobspec/json.html). In order to allow for customization (e.g. launching multiple instances of the same job with different names or settings), you can add parameters. A parameter is enclosed in two curly brackets (`{{...}}`).

Each template has to have at least a parameterized job ID:

```
{
    "Job": {
        "Region": "global",
        "ID": "{{id}}",
        "Name": "{{id}}",
        ...
    }
}
```

For your convenience you can write the job in [HCL syntax](https://www.nomadproject.io/docs/jobspec/index.html) and convert it using `nomad run -output template.hcl > template.json`.
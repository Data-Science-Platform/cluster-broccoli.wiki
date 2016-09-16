# Broccoli Web UI

## Description

Cluster Broccoli comes with a Web UI for creating and managing instances based on templates. It allows you to start and stop jobs as well as explore the services your jobs expose. It show the status of your job (according to Nomad) and the status of your services (according to Consul).

![image](https://cloud.githubusercontent.com/assets/3427394/18438860/6159e5f0-7903-11e6-9a59-b4ba0c884a50.png)

## Managing Instances

You can _start_ and _stop_ instances by clicking on the corresponding buttons (►, ◾) on the right. The label next to it will indicate whether the instance is currently stopped, pending or running.

In order to _change the parameter values_ of an instance, click the edit symbol on the left. Please keep in mind that the changes will only take effect if you resubmit the job (↺) or restart it.

To update a template of an instance (e.g. when you released a new template versions and want to migrate your running instances), just select the template from the dropdown menu in the edit form. Keep in mind however, that a running instance will keep running in Nomad the same way it was submitted. So in order to physically migrate the running job, you have to resubmit the job after changing the template.

If you want to delete an instance, please use the red button on the left. Note however, that deleting an instance will make Broccoli submit a stop request to Nomad as well.

## Managing Services

Each instance can expose services. Broccoli shows this services in the middle of each instance row. The service state is reflected in the color of the link. Healthy services are printed green, unhealthy ones are red. If Consul is not reachable (and thus the service cannot be discovered), it will be rendered grey.
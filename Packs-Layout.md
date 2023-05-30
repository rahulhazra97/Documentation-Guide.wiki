# Packs

All Spectro Cloud Packs docs are expected to have the same look and feel. The text and voice must adhere to the Spectro Cloud[ style guide](https://spectrocloud.atlassian.net/wiki/spaces/DE/pages/1765933057/Spectro+Cloud+Internal+Style+Guide) to have a universal look and feel. The packs doc layout must also feel familiar to the reader and follow the layout standard described on this page.

A Packs doc is no different than a regular documentation page, except that it includes supported versions and a References section that links to external sources as opposed to a Resources section.

## Markdown Layout

The following is a high-level overview of the markdown structure that packs docs should contain. Note  the markdown heading sizes. 
Since there are several packs categories, headings in green may vary depending on the pack.

```
# Title



# Versions Supported

< Tabs for multiple versions >

< Bullet for single version >



For each version tab: Prerequisites, Parameters, Usage



## Prerequisites



## Parameters



## Usage



# Troubleshooting



# Terraform



# References

```

| Section             | Description         |
|---------------------|---------------------|
| Title               |   A minimal overview of the feature. In pack docs that have a Components section, remove the heading and include the components list here. This is typically a list of resources that an integration adds, deploys, or creates such as a Controller, Ingress or Egress Gateway, or UI. Only a few of the packs docs have this section. If a pack adds only one resource, use a sentence to say what resource the pack adds.                  |
| Versions Supported  | Each numbered version tab has these headings: Prerequisites, Parameters and Usage. If several versions are supported, list them in tabs with the latest version at left. Label tabs as follows with a .x extension. Do not list specific versions.                    |
| Prerequisites       | List the required software version or hardware the user is required to have installed and available in order to integrate the pack.                    |
| Parameters          |  Most times parameters will apply, but if they don’t, then omit this section.                   |
| Usage               | Describe the common use case and an example if applicable. Include any customization information that may apply. This section should give the reader an idea of how to use the pack. This is not to be confused with informing the user how to add the pack.                    |
| Troubleshooting     | If no troubleshooting steps are available then omit this section.                     |
| Terraform           |                     |
| References          |                     |



Examples
Use the following examples to better understand how to structure a Packs page.
[Kubernetes](https://docs.spectrocloud.com/integrations/kubernetes) - No Defaults and Required column for parameters.
[Prometheus Agent](https://docs.spectrocloud.com/integrations/prometheus-agent) - Only a single required parameter
[Spectro Kubernetes Dashboard](https://docs.spectrocloud.com/integrations/spectro-k8s-dashboard) - Default values for parameters
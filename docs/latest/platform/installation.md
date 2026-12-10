---
layout: default
title: Installation
parent: X2Ansible Platform
nav_order: 1
---

# Installation

This guide covers deploying the X2A Backstage plugin on OpenShift using Red Hat Developer Hub.

## Prerequisites

- Access to an OpenShift or Kubernetes cluster
- Cluster-admin permissions (for operator installation)
- The `oc` or `kubectl` CLI tool, installed and configured ([documentation](https://docs.redhat.com/en/documentation/openshift_container_platform/4.18/html/cli_tools/openshift-cli-oc#cli-getting-started))
- LLM inference credentials for one of the supported providers: OpenAI-compatible endpoints, Anthropic, AWS Bedrock, Google Vertex AI, or Google Gemini. See the [LLM configuration reference]({% link latest/convertor-reference/configuration_options.md %}#llm-configuration) for the more detailed information. This example uses AWS Bedrock with a bearer token (`AWS_BEARER_TOKEN_BEDROCK`).
- An Ansible Automation Platform instance (optional, for publishing roles)
- Credentials for your Git provider (see the [Authentication]({% link latest/platform/authentication.md %}) page for setup instructions)


## Quick Start

Deploy to any namespace with these simple commands:

```bash
# 1. Git clone current x2a-ansible code
git clone https://github.com/x2ansible/x2ansible/
cd x2ansible

# 2. Install operator (cluster-scoped, one-time installation)
oc apply -f deploy/operator.yaml

# 3. Create your namespace (or use existing)
oc create namespace <your-namespace>

# 4. Configure and apply secrets
cp deploy/secrets.yaml.template deploy/secrets.yaml
oc apply -n <your-namespace> -f deploy/secrets.yaml

# 5. Deploy application resources
oc apply -n <your-namespace> -f deploy/app.yaml

# 6. Get the application URL
oc get route developer-hub -n <your-namespace> -o jsonpath='https://{.spec.host}{"\n"}'
```

## Installation Files

All deployment files are located in the `deploy/` directory at the root of the repository.

### 1. Operator Installation

**File:** `deploy/operator.yaml`

This installs the Red Hat Developer Hub operator. This is cluster-scoped and only needs to be installed once.

```yaml
{% include deploy/operator.yaml %}
```

Wait for the operator to be ready:

```bash
oc get csv -n openshift-operators | grep rhdh
```

### 2. Application Deployment

**File:** `deploy/app.yaml`

This file contains all the application resources: ConfigMaps, PersistentVolumeClaim, and the Backstage Custom Resource.

All resources intentionally omit the `namespace` field - specify your desired namespace using the `-n` flag when applying.

```yaml
{% include deploy/app.yaml %}
```

Apply to your namespace:

```bash
oc apply -n <your-namespace> -f deploy/app.yaml
```

### 3. Secrets Configuration

{: .warning }
**SECURITY WARNING: Never commit real credentials to git!**

**File:** `deploy/secrets.yaml.template`

This is a template file with placeholder values. You must create your own `secrets.yaml` from this template.

```yaml
{% include deploy/secrets.yaml.template %}
```

**Steps to configure secrets:**

1. Copy the template:
   ```bash
   cp deploy/secrets.yaml.template deploy/secrets.yaml
   ```

2. Edit with your credentials:
   ```bash
   vi deploy/secrets.yaml
   ```
   Replace all `REPLACE-WITH-YOUR-*` placeholders with your actual credentials.

3. Apply to your namespace:
   ```bash
   oc apply -n <your-namespace> -f deploy/secrets.yaml
   ```

4. Restart the Backstage pod to pick up the new secrets:
   ```bash
   oc delete pod -n <your-namespace> -l app.kubernetes.io/name=developer-hub
   ```

The `secrets.yaml` file is git-ignored and will not be committed to version control.

{: .note }
**For production environments**, consider using:
- External Secrets Operator (https://external-secrets.io/)
- HashiCorp Vault integration
- OpenShift Sealed Secrets
- Your organization's secret management solution

## Customization Options

The deployment files include clear comments (marked with `# CUSTOMIZATION:`) for common customization points.

### Namespace Selection

No file editing required - just specify the namespace when applying:

```bash
oc apply -n my-custom-namespace -f deploy/app.yaml
```

### Plugin Versions

To use different plugin versions, update the OCI image references in the `dynamic-plugins` ConfigMap section of `deploy/app.yaml`. The default manifest also includes the MCP server, X2A MCP extras, and the upstream `@backstage/plugin-auth` DCR consent UI alongside the Conversion Hub plugins.

{: .warning }
**Upgrading to plugins 2.1.0:** set `x2a.scm.authHosts` (no default; GitHub and GitLab tokens are refused until it is set) and add `X2ARepoUrlPickerExtension` to `scaffolderFieldExtensions`. If your app-config already defines `scaffolderFieldExtensions` for `red-hat-developer-hub.backstage-plugin-x2a`, add it there: that list replaces the one in the `dynamic-plugins` `pluginConfig`, so adding it only to `pluginConfig` has no effect and the repository fields stay plain text inputs. From plugins 2.2.0, Bitbucket Cloud also needs `x2a.scm.authHosts.bitbucket: bitbucket.org`; Bitbucket tokens are refused until it is set. `deploy/app.yaml` already has `X2ARepoUrlPickerExtension` and `authHosts.github`; the `gitlab` and `bitbucket` keys are commented out there, so uncomment and adjust them to your auth providers. Repository URLs must now be plain `https://` URLs without credentials, so existing projects stored with `http://`, `user@` or SSH-style URLs fail phase runs. Recreate them with a plain `https://` URL. See [Authentication]({% link latest/platform/authentication.md %}#scm-hosts-and-authhosts).

## MCP tools

The default [`deploy/app.yaml`]({% link latest/platform/installation.md %}#2-application-deployment) wires up Model Context Protocol (MCP) so assistants can call X2A MCP tools against your RHDH X2A route.

Use [MCP tools]({% link latest/platform/mcp-server.md %}) for the tool list and permissions description.

### Optional tweaks in `app-config`

Most teams can leave the bundled `app-config-rhdh` fragment as-is. Edit it when you need something different from the sample - for example:

- **`auth.experimentalDynamicClientRegistration`** - tighten `allowedRedirectUriPatterns` in production (the sample uses broad patterns suitable for labs).
- **`backend.cors`** - add or remove origins if you use browser-based MCP clients or the Inspector from a host that is not already listed.

YAML examples and behavior notes for those keys live on the [MCP tools]({% link latest/platform/mcp-server.md %}#advanced-configuration) page.

After any change to `deploy/app.yaml`, re-apply and restart the RHDH pod so configuration and dynamic plugins reload:

```bash
oc apply -n <your-namespace> -f deploy/app.yaml
oc delete pod -n <your-namespace> -l app.kubernetes.io/name=developer-hub
```

## Access the Application

Get the RHDH URL:

```bash
oc get route developer-hub -n <your-namespace> -o jsonpath='https://{.spec.host}{"\n"}'
```

Open the URL in your browser and navigate to the X2A menu item to start using the migration tool.

## Troubleshooting

### Check operator installation

```bash
oc get csv -n openshift-operators | grep rhdh
oc get pods -n openshift-operators
```

### Check Backstage deployment

```bash
oc get backstage -n <your-namespace>
oc get pods -n <your-namespace>
oc logs -n <your-namespace> deployment/backstage-developer-hub
```

### Verify secrets are loaded

```bash
oc get secret x2a-credentials -n <your-namespace>
oc describe secret x2a-credentials -n <your-namespace>
```

### Common Issues

**Issue:** Backstage pod fails to start

**Solution:** Check secrets are properly configured and applied:
```bash
oc get secret x2a-credentials -n <your-namespace>
oc logs -n <your-namespace> deployment/backstage-developer-hub
```

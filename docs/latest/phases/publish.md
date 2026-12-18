---
layout: default
title: Publish
parent: Phases
nav_order: 4
---

# Publish Phase

Makes the migrated Ansible project available in Ansible Automation Platform (AAP) and publishes its generated AAP Config-as-Code to a configuration repository.

The CLI and web interface expose these operations:

1. **publish-aap**: Syncs a Git repository to AAP Controller
2. **Publish AAP configuration** (web template): Finalizes the configuration generated during migration and commits it to an AAP configuration repository

In the web interface, migration already creates the Ansible project and its AAP configuration draft. The Publish phase checks that draft exists, syncs the project to AAP, and exposes the draft as a module artifact for the template.

## What Happens

### publish-aap

Creates or updates an AAP Project pointing to the target Git repository and triggers a project sync.

Required configuration:
- `AAP_CONTROLLER_URL`
- `AAP_ORG_NAME`
- `AAP_OAUTH_TOKEN` or `AAP_USERNAME` + `AAP_PASSWORD`

Optional:
- `AAP_PROJECT_NAME` (inferred from repository if not set)
- `AAP_SCM_CREDENTIAL_ID` (for private Git repositories)
- `AAP_CA_BUNDLE` (for self-signed certificates)

### Publish AAP configuration

During migration, the converter generates AAP Config-as-Code under the module's role directory:

```
<stable-project-directory>/ansible/collections/ansible_collections/x2a/project/roles/<role_name>/aap-configuration/
```

The draft resources are YAML definitions for an AAP Project, Inventory, Inventory Source, and Job Template in `controller_projects.yml`, `controller_inventories.yml`, `controller_inventory_sources.yml`, and `controller_job_templates.yml`. Credential-related configuration may also be included. They are called drafts because the playbook and inventory source paths still need the stable project directory prefix, and you can choose AAP settings before publishing them.

The Publish phase exposes this directory as the `aap_config` artifact. The **Publish AAP configuration** template reads it from the recorded source commit, validates resource references and referenced files, adds the project directory prefix to paths, applies any overrides, and commits the finalized files to the destination repository. Applying those files to AAP is handled by your configuration repository's automation.

## CLI Usage

```bash
# Sync to AAP (after pushing to Git)
uv run app.py publish-aap \
  --target-repo https://github.com/org/my-project.git \
  --target-branch main \
  --project-id my-project
```

## Platform Usage

In the web interface, migration writes the generated Ansible project and AAP configuration draft and pushes them to the target repository. The Publish phase checks that the draft directory exists, runs `publish-aap` to sync the project to AAP, and makes the draft available to the module as an artifact.

When that artifact is available, the module page can open the **Publish AAP configuration** software template. The template checks out the exact source commit, validates and finalizes the draft resources, and commits them to the selected AAP configuration repository. You can override the inventory, SCM credential, and execution environment; otherwise the generated values are retained.

The suggested destination is:

```
config/dev/<stable-project-directory>/<module>/
```

The destination path is editable. If you publish again to a different path, files from the earlier publication remain at the original path.

If the selected directory already contains `controller_*.yml` files, X2A merges resources within each YAML list by `name`. On a name collision, the generated resource replaces the entire existing entry, so manual fields on that entry can be lost. The exception is a Project's existing `scm_credential`, which is retained when the generated resource and template override omit it. Credential input sources use `target_credential` and `input_field_name` as their identity instead of `name`. Unmatched resources and unrelated YAML keys remain in place.

The template is safe to re-run for the generated resources: matching entries are updated rather than duplicated, and no commit is created when the resulting files are unchanged. Re-running reapplies the generated values and template overrides, so manual edits to matching entries are subject to the replacement rules above. Custom draft entries without a `name` or credential input source identity are appended on each run.

The template commits and pushes directly to the selected destination branch, creating the branch if needed. It does not open a pull request.

## Review Checklist

- Project structure follows Ansible conventions
- Playbook references the correct role
- `collections/requirements.yml` lists required collections
- `inventory/hosts.yml` contains intended hosts
- Generated AAP configuration is committed to the intended configuration repository
- AAP Project syncs successfully (if using AAP)

## Key Properties

- **No LLM calls**: The publish phase is deterministic with no AI involvement
- **Idempotent**: Re-running the configuration template with the same inputs does not duplicate generated resources or create a commit when the files are unchanged

# create-release

Creates a new CloudBees release for an application.

## Inputs

| Input | Description | Required | Default |
|---|---|---|---|
| `api-token` | CloudBees API Personal Access Token | Yes | |
| `application-id` | CloudBees application ID (provide this OR `application-name` + `org-id`) | No | |
| `org-id` | CloudBees organization ID (required if using `application-name`) | No | |
| `application-name` | Application name to resolve ID from (provide this OR `application-id`) | No | |
| `automation-name` | Workflow filename (e.g. `full-release.yaml`) to use for the release | Yes | |
| `release-name` | Name for the new release (e.g. `v1.0.4`) | Yes | |
| `manifest` | JSON manifest with `artifactVersions` | Yes | |
| `parameters` | Optional workflow parameters as JSON or YAML-style key:value lines | No | `""` |
| `description` | Optional description for the release | No | `""` |

## Outputs

| Output | Description |
|---|---|
| `release-id` | ID of the created release |
| `application-id` | Application ID the release was created for |
| `status` | Status of the created release |

## Usage example

```yaml
- name: Create a release
  uses: https://github.com/cb-demos/release-actions/create-release@v1
  with:
    api-token: ${{ secrets.UNIFY_PAT }}
    application-id: d31525f8-2da3-48f8-9cde-44bc5d096ae9
    automation-name: full-release.yaml
    release-name: v1.0.5
    parameters: |
      environment: qa
    manifest: ${{ inputs.manifest }}
```

Using application name instead of ID:

```yaml
- name: Create a release by name
  uses: https://github.com/cb-demos/release-actions/create-release@v1
  with:
    api-token: ${{ secrets.UNIFY_PAT }}
    org-id: a6631ebd-98a6-4fed-a8bf-4268cd02cfb0
    application-name: ld-march-hackers-app
    automation-name: full-release.yaml
    release-name: v1.0.5
    parameters: |
      environment: qa
    manifest: ${{ inputs.manifest }}
```

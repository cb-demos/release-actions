# run-release

Kicks off (runs) an existing CloudBees release.

## Inputs

| Input | Description | Required | Default |
|---|---|---|---|
| `api-token` | CloudBees API Personal Access Token | Yes | |
| `application-id` | CloudBees application ID (provide this OR `application-name` + `org-id`) | No | |
| `org-id` | CloudBees organization ID (required if using `application-name`) | No | |
| `application-name` | Application name to resolve ID from (provide this OR `application-id`) | No | |
| `release-id` | The release ID to run | Yes | |

## Outputs

| Output | Description |
|---|---|
| `trigger-id` | Trigger ID returned from kicking off the release |
| `status` | Run status (`RUNNING` if successful) |

## Usage example

```yaml
- name: Run a release
  uses: https://github.com/cb-demos/release-actions/run-release@v1
  with:
    api-token: ${{ secrets.UNIFY_PAT }}
    application-id: d31525f8-2da3-48f8-9cde-44bc5d096ae9
    release-id: 9f2d31ac-c9a5-495b-a039-9ba88f10e179
```

Using application name instead of ID:

```yaml
- name: Run a release by name
  uses: https://github.com/cb-demos/release-actions/run-release@v1
  with:
    api-token: ${{ secrets.UNIFY_PAT }}
    org-id: a6631ebd-98a6-4fed-a8bf-4268cd02cfb0
    application-name: ld-march-hackers-app
    release-id: 9f2d31ac-c9a5-495b-a039-9ba88f10e179
```

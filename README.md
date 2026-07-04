# Apigee Admin Skill

This skill is for use within Gemini CLI or other Agents that support skills.

## Features

Covers typical Apigee platform operations for developers entirely using `apigeecli`:
- **API Proxies & Shared Flows**: List, get details, import bundles, deploy, undeploy, export, fetch zip bundles, and debug sessions (trace).
- **API Products**: List, get details, create, update, export.
- **App Developers**: List, get profile, create, update, list developer apps.
- **Developer Apps & Keys**: List, get details, create, search app by API key, manage status, app key management.
- **KVMs & Entries**: List, create KVMs, list/get/create/update entries.
- **Target Servers**: List, get, create, update target servers.
- **Flow Hooks**: List, get, attach shared flow, detach flow hook.
- **Caches & Resources**: List/create caches, list/create environment resource files.
- **Environments & Env Groups**: List and inspect environments and environment groups.
- **Keystores**: List, inspect, create keystores.

## Key Rules

1. **`apigeecli` Only**: Does not fall back to `curl` or direct API calls.
2. **Application-Default Token**: Always authenticates using application-default access tokens (`--default-token` or `-t $(gcloud auth application-default print-access-token)`).
3. **No Deletions**: Deletion operations are strictly forbidden by policy.

## Usage

Example requests:
```
Import and deploy the Apigee API proxy found here.
```
```
Create an API Product for dev environment with auto approval.
```
```
Find the developer app associated with API Key xyz123.
```

## Disclaimer

This example is not an official Google product, nor is it part of an official Google product.

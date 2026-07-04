---
name: apigee-admin
description: Administer Apigee entities and cover typical Apigee platform operations for developers entirely using apigeecli. Use when managing Apigee APIs, proxies, shared flows, products, developers, apps, KVMs, target servers, flow hooks, caches, and environments using apigeecli with application-default access tokens.
---

# Apigee Admin Skill

## Core Rules & Operational Policy

1. **Exclusive Use of `apigeecli`**: All Apigee platform operations MUST be performed strictly using the `apigeecli` tool. **Do NOT fall back to `curl` or direct Apigee REST API access under any circumstances.**
2. **Application-Default Access Token Only**: Always authenticate using the Google Application-Default access token. Pass the `--default-token` flag to `apigeecli` or use `-t $(gcloud auth application-default print-access-token)`.
3. **NO Delete Operations**: **Do NOT perform, execute, or suggest any delete operations** (e.g., `apigeecli <entity> delete`, `clean`, etc.). If a user requests a deletion, inform them that deletion operations are prohibited by safety policy.

---

## Prerequisites & Installation

Before running Apigee operations, verify that `gcloud` and `apigeecli` are installed and authenticated.

### 1. Check for `gcloud`
Verify `gcloud` is installed:
```bash
command -v gcloud
```

### 2. Check for `apigeecli`
1. Check if `apigeecli` is in system PATH:
   ```bash
   command -v apigeecli
   ```
2. If not found, check default binary path `~/.apigeecli/bin/apigeecli`.
3. If still missing, ask the user for permission to install:
   ```bash
   curl -L https://raw.githubusercontent.com/apigee/apigeecli/main/downloadLatest.sh | sh -
   ```
4. When installed at `~/.apigeecli/bin/apigeecli`, call it directly via that path or add it to system PATH.

### 3. Application-Default Authentication
Ensure Application Default Credentials (ADC) are configured:
```bash
gcloud auth application-default login
```
To print the application-default access token directly:
```bash
gcloud auth application-default print-access-token
```

---

## Developer Workflows & Operations

All commands below assume `--default-token` or `-t $(gcloud auth application-default print-access-token)`.

### 1. API Proxies (`apis`)

* **List API Proxies**:
  ```bash
  apigeecli apis list -o <org-name> --default-token
  ```
  *Include revisions:*
  ```bash
  apigeecli apis list -o <org-name> -i --default-token
  ```

* **Get Proxy Details**:
  ```bash
  apigeecli apis get -n <proxy-name> -o <org-name> --default-token
  ```

* **Import / Create API Proxy Bundle**:
  Import a local proxy bundle directory containing an `apiproxy` folder into Apigee:
  ```bash
  apigeecli apis create bundle -f /path/to/proxy/bundle/apiproxy -n <proxy-name> -o <org-name> --default-token
  ```

* **Deploy API Proxy**:
  Deploy a specific proxy revision to an environment:
  ```bash
  apigeecli apis deploy --wait -n <proxy-name> --ovr -o <org-name> -e <env-name> [sa_args] --default-token
  ```
  *(Optional Service Account: `--sa <service-account-email>`)*

* **Import AND Deploy (Combined Flow)**:
  ```bash
  apigeecli apis create bundle -f /path/to/proxy/bundle/apiproxy -n <proxy-name> -o <org-name> --default-token
  apigeecli apis deploy --wait -n <proxy-name> --ovr -o <org-name> -e <env-name> --default-token
  ```

* **Undeploy API Proxy**:
  ```bash
  apigeecli apis undeploy -n <proxy-name> -o <org-name> -e <env-name> -v <revision> --default-token
  ```

* **List Deployments**:
  ```bash
  apigeecli apis listdeploy -n <proxy-name> -o <org-name> --default-token
  ```

* **Export Proxy Bundle**:
  ```bash
  apigeecli apis export -n <proxy-name> -o <org-name> --default-token
  ```

* **Fetch Proxy Revision Zip**:
  ```bash
  apigeecli apis fetch -n <proxy-name> -r <revision> -o <org-name> --default-token
  ```

* **Debug Sessions (Trace)**:
  *Create Debug Session:*
  ```bash
  apigeecli apis debugsessions create -n <proxy-name> -e <env-name> -o <org-name> --default-token
  ```
  *List Debug Sessions:*
  ```bash
  apigeecli apis debugsessions list -n <proxy-name> -e <env-name> -o <org-name> --default-token
  ```
  *Get Debug Session Details:*
  ```bash
  apigeecli apis debugsessions get -n <proxy-name> -e <env-name> -s <session-id> -o <org-name> --default-token
  ```

---

### 2. Shared Flows (`sharedflows`)

* **List Shared Flows**:
  ```bash
  apigeecli sharedflows list -o <org-name> --default-token
  ```

* **Get Shared Flow Details**:
  ```bash
  apigeecli sharedflows get -n <sharedflow-name> -o <org-name> --default-token
  ```

* **Import / Create Shared Flow Bundle**:
  ```bash
  apigeecli sharedflows create bundle -f /path/to/sf/bundle/sharedflowbundle -n <sharedflow-name> -o <org-name> --default-token
  ```

* **Deploy Shared Flow**:
  ```bash
  apigeecli sharedflows deploy --wait -n <sharedflow-name> --ovr -o <org-name> -e <env-name> --default-token
  ```

* **Undeploy Shared Flow**:
  ```bash
  apigeecli sharedflows undeploy -n <sharedflow-name> -o <org-name> -e <env-name> -v <revision> --default-token
  ```

* **List Deployments**:
  ```bash
  apigeecli sharedflows listdeploy -n <sharedflow-name> -o <org-name> --default-token
  ```

---

### 3. API Products (`products`)

* **List API Products**:
  ```bash
  apigeecli products list -o <org-name> --default-token
  ```

* **Get API Product Details**:
  ```bash
  apigeecli products get -n <product-name> -o <org-name> --default-token
  ```

* **Create API Product**:
  ```bash
  apigeecli products create -n <product-name> -m "<display-name>" -e <env1>,<env2> -p <proxy1>,<proxy2> -f <auto|manual> -o <org-name> --default-token
  ```

* **Update API Product**:
  ```bash
  apigeecli products update -n <product-name> -m "<display-name>" -e <env1>,<env2> -p <proxy1>,<proxy2> -f <auto|manual> -o <org-name> --default-token
  ```

* **Export API Products**:
  ```bash
  apigeecli products export -o <org-name> --default-token
  ```

---

### 4. App Developers (`developers`)

* **List Developers**:
  ```bash
  apigeecli developers list -o <org-name> --default-token
  ```

* **Get Developer Profile**:
  ```bash
  apigeecli developers get -n <email-or-id> -o <org-name> --default-token
  ```

* **Create Developer**:
  ```bash
  apigeecli developers create -n <email> -f <first-name> -s <last-name> -u <username> -o <org-name> --default-token
  ```

* **Update Developer Profile**:
  ```bash
  apigeecli developers update -n <email> -f <first-name> -s <last-name> -u <username> -o <org-name> --default-token
  ```

* **List Apps Owned by Developer**:
  ```bash
  apigeecli developers getapps -n <email> -o <org-name> --default-token
  ```

---

### 5. Developer Apps & App Keys (`apps`)

* **List Developer Apps**:
  ```bash
  apigeecli apps list -o <org-name> --default-token
  ```
  *Filter by developer email:*
  ```bash
  apigeecli apps list -e <developer-email> -o <org-name> --default-token
  ```

* **Get Developer App Details**:
  ```bash
  apigeecli apps get -n <app-id> -o <org-name> --default-token
  ```

* **Find App for a given API Key / Consumer Key**:
  ```bash
  apigeecli apps list --key <api-key> -o <org-name> --default-token
  ```

* **Create Developer App**:
  ```bash
  apigeecli apps create -n <app-name> -e <developer-email> -p <product1>,<product2> -o <org-name> --default-token
  ```

* **Approve / Revoke Developer App**:
  ```bash
  apigeecli apps manage -n <app-name> -e <developer-email> --action <approve|revoke> -o <org-name> --default-token
  ```

* **Manage Developer App Keys**:
  *Get Key:*
  ```bash
  apigeecli apps keys get --key <consumer-key> -n <app-name> -d <developer-email> -o <org-name> --default-token
  ```
  *Create Custom Key / Pair:*
  ```bash
  apigeecli apps keys create -n <app-name> -d <developer-email> --key <consumer-key> --secret <consumer-secret> -o <org-name> --default-token
  ```
  *Approve / Revoke Key:*
  ```bash
  apigeecli apps keys manage --key <consumer-key> -n <app-name> -d <developer-email> --action <approve|revoke> -o <org-name> --default-token
  ```

---

### 6. Key Value Maps (KVMs) & Entries (`kvms`)

* **List KVMs**:
  ```bash
  apigeecli kvms list -e <env-name> -o <org-name> --default-token
  ```

* **Create KVM**:
  ```bash
  apigeecli kvms create -n <kvm-name> -e <env-name> -o <org-name> --default-token
  ```

* **List KVM Entries**:
  ```bash
  apigeecli kvms entries list -m <kvm-name> -e <env-name> -o <org-name> --default-token
  ```

* **Get KVM Entry**:
  ```bash
  apigeecli kvms entries get -m <kvm-name> -k <key-name> -e <env-name> -o <org-name> --default-token
  ```

* **Create KVM Entry**:
  ```bash
  apigeecli kvms entries create -m <kvm-name> -k <key-name> --value <entry-value> -e <env-name> -o <org-name> --default-token
  ```

* **Update KVM Entry**:
  ```bash
  apigeecli kvms entries update -m <kvm-name> -k <key-name> --value <entry-value> -e <env-name> -o <org-name> --default-token
  ```

---

### 7. Target Servers (`targetservers`)

* **List Target Servers**:
  ```bash
  apigeecli targetservers list -e <env-name> -o <org-name> --default-token
  ```

* **Get Target Server**:
  ```bash
  apigeecli targetservers get -n <targetserver-name> -e <env-name> -o <org-name> --default-token
  ```

* **Create Target Server**:
  ```bash
  apigeecli targetservers create -n <targetserver-name> -s <hostname> -p <port> --enable -e <env-name> -o <org-name> --default-token
  ```

* **Update Target Server**:
  ```bash
  apigeecli targetservers update -n <targetserver-name> -s <hostname> -p <port> --enable -e <env-name> -o <org-name> --default-token
  ```

---

### 8. Flow Hooks (`flowhooks`)

* **List Flow Hooks**:
  ```bash
  apigeecli flowhooks list -e <env-name> -o <org-name> --default-token
  ```

* **Get Flow Hook**:
  ```bash
  apigeecli flowhooks get -n <flowhook-name> -e <env-name> -o <org-name> --default-token
  ```

* **Attach Shared Flow to Flow Hook**:
  ```bash
  apigeecli flowhooks attach -n <flowhook-name> -s <sharedflow-name> -e <env-name> -o <org-name> --default-token
  ```

* **Detach Flow Hook**:
  ```bash
  apigeecli flowhooks detach -n <flowhook-name> -e <env-name> -o <org-name> --default-token
  ```

---

### 9. Caches & Environment Resources (`cache`, `resources`)

* **List Caches**:
  ```bash
  apigeecli cache list -e <env-name> -o <org-name> --default-token
  ```

* **Create Cache**:
  ```bash
  apigeecli cache create -n <cache-name> -e <env-name> -o <org-name> --default-token
  ```

* **List Environment Resource Files**:
  ```bash
  apigeecli resources list -e <env-name> -o <org-name> --default-token
  ```

* **Create Environment Resource File**:
  ```bash
  apigeecli resources create -n <resource-name> -t <resource-type> -f /path/to/resource -e <env-name> -o <org-name> --default-token
  ```

---

### 10. Environments & Environment Groups (`environments`, `envgroups`)

* **List Environments**:
  ```bash
  apigeecli environments list -o <org-name> --default-token
  ```

* **Get Environment Details**:
  ```bash
  apigeecli environments get -e <env-name> -o <org-name> --default-token
  ```

* **List Environment Groups**:
  ```bash
  apigeecli envgroups list -o <org-name> --default-token
  ```

* **Get Environment Group Details**:
  ```bash
  apigeecli envgroups get -n <group-name> -o <org-name> --default-token
  ```

---

### 11. Keystores & Key Aliases (`keystores`)

* **List Keystores**:
  ```bash
  apigeecli keystores list -e <env-name> -o <org-name> --default-token
  ```

* **Get Keystore**:
  ```bash
  apigeecli keystores get -n <keystore-name> -e <env-name> -o <org-name> --default-token
  ```

* **Create Keystore**:
  ```bash
  apigeecli keystores create -n <keystore-name> -e <env-name> -o <org-name> --default-token
  ```

---

## Command Discovery

If asked for an operation or entity not explicitly detailed here, use `apigeecli <entity> --help` to discover available commands, flags, and arguments. 
Always enforce:
- Use `apigeecli` exclusively (no `curl` or direct API calls).
- Use `--default-token` or `-t $(gcloud auth application-default print-access-token)`.
- Never execute delete operations.

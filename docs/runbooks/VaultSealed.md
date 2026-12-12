# VaultSealed

## Meaning

Pod (`vault-0`) is running, but its storage backend is currently sealed (`Sealed: true`) and cannot decrypt the master key or serve secrets.

<details>
<summary>Full context</summary>

Vault starts in a sealed state after every pod restart or VPS reboot. Until an operator manually supplies the required unseal keys, Vault blocks all read/write operations to secret engines and authentication backends.

</details>

## Impact

* **Existing workloads continue running:** Kubernetes `Secret` objects already synced by External Secrets Operator (ESO) remain in the cluster, so active applications do not crash immediately.
* **Secret delivery is blocked:** ESO cannot sync new secrets or rotate credentials (`SecretSyncedError`), and any service querying the Vault API directly will fail.

## Diagnosis

1. Check the pod status and whether Vault is sealed:
   ```bash
   kubectl get pods -n vault
   kubectl exec -n vault vault-0 -- vault status | grep Sealed
   ```
   If the output shows `Sealed          true`, the alert is confirmed.
   
## Mitigation

1. Unseal Vault by running the command below and entering the unseal key quorum (3 keys):
   ```bash
   kubectl exec -it -n vault vault-0 -- vault operator unseal
   ```
2. Check for `ExternalSecret` resources stuck in `SecretSyncedError` (due to backoff/refresh intervals) and trigger an immediate sync:
   ```bash
   kubectl get externalsecret -A
   kubectl annotate externalsecret <name> -n <namespace> force-sync=$(date +%s) --overwrite
   ```
3. Verify that recovery is complete:
   * `kubectl get pods -n vault` shows `vault-0` in `1/1 Ready` state.
   * `kubectl get externalsecret -A` shows `SecretSynced` with `READY: True`.
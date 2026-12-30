<!-- Image URLs are absolute because this file is shown on github.com/farhoodlabs, outside the repository. -->
<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/farhoodlabs/.github/main/profile/assets/farhood-labs-logo-on-dark.svg">
  <img src="https://raw.githubusercontent.com/farhoodlabs/.github/main/profile/assets/farhood-labs-logo-on-light.svg" alt="Farhood Labs" width="360">
</picture>
</p>

Plugins for [Headlamp](https://headlamp.dev/), the Kubernetes UI. All are open source under Apache-2.0.

## Headlamp plugins

| Plugin | What it does | Install |
| :--- | :--- | :--- |
| [**Intel GPU**](https://github.com/farhoodlabs/headlamp-intel-gpu-plugin) | Shows which nodes have Intel GPUs, which pods use them, how much is still free, and the state of the Intel GPU device plugin. Read-only. | [Artifact&nbsp;Hub](https://artifacthub.io/packages/headlamp/headlamp-intel-gpu/headlamp-intel-gpu) |
| [**kube-vip**](https://github.com/farhoodlabs/headlamp-kube-vip-plugin) | Shows whether kube-vip is healthy, which node leads, and which virtual IPs and LoadBalancer Services it handles. Read-only. | [Artifact&nbsp;Hub](https://artifacthub.io/packages/headlamp/headlamp-kube-vip/headlamp-kube-vip) |
| [**Polaris**](https://github.com/farhoodlabs/headlamp-polaris-plugin) | Shows Fairwinds Polaris audit results: the cluster score, the most serious issues, and the failing checks per namespace and workload. Also manages exemptions. | [Artifact&nbsp;Hub](https://artifacthub.io/packages/headlamp/headlamp-polaris/headlamp-polaris) |
| [**Rook**](https://github.com/farhoodlabs/headlamp-rook-plugin) | Shows the health, capacity, storage resources and CSI drivers of a Rook-Ceph deployment. Read-only. | [Artifact&nbsp;Hub](https://artifacthub.io/packages/headlamp/headlamp-rook/headlamp-rook-plugin) |
| [**Sealed Secrets**](https://github.com/farhoodlabs/headlamp-sealed-secrets-plugin) | Creates and manages Bitnami Sealed Secrets. Values are encrypted in your browser. | [Artifact&nbsp;Hub](https://artifacthub.io/packages/headlamp/headlamp-sealed-secrets/headlamp-sealed-secrets) |

## Installing

**Desktop app:** open the Plugin Catalog, turn off "Only official plugins" in its settings, then search for the plugin and install it.

**In a cluster:** list the plugins in the values of Headlamp's Helm chart, with each one's Artifact Hub link as its `source`:

```yaml
pluginsManager:
  enabled: true
  configContent: |
    plugins:
      - name: headlamp-polaris
        source: https://artifacthub.io/packages/headlamp/headlamp-polaris/headlamp-polaris
```

Each plugin's README lists its requirements and the permissions it needs.

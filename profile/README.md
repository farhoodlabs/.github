<!-- Image URLs are absolute because this file is shown on github.com/farhoodlabs, outside the repository. -->
<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/farhoodlabs/.github/main/profile/assets/farhood-labs-logo-on-dark.svg">
  <img src="https://raw.githubusercontent.com/farhoodlabs/.github/main/profile/assets/farhood-labs-logo-on-light.svg" alt="Farhood Labs" width="360">
</picture>
</p>

Personal projects: Kubernetes tools, AI integrations and 3D printers.

[Sponsor Farhood Labs](https://github.com/sponsors/farhoodlabs) · [Other ways to help](https://github.com/farhoodlabs/.github/blob/main/SPONSORSHIP.md#other-ways-to-help)

## Headlamp plugins

Plugins for [Headlamp](https://headlamp.dev/), the Kubernetes UI. All five are Apache-2.0.

| Plugin | What it does | Install |
| :--- | :--- | :--- |
| [**Intel GPU**](https://github.com/farhoodlabs/headlamp-intel-gpu-plugin) | Shows which nodes have Intel GPUs, which pods use them, how much is still free, and the state of the Intel GPU device plugin. Read-only. | [Artifact&nbsp;Hub](https://artifacthub.io/packages/headlamp/headlamp-intel-gpu/headlamp-intel-gpu) |
| [**kube-vip**](https://github.com/farhoodlabs/headlamp-kube-vip-plugin) | Shows whether kube-vip is healthy, which node leads, and which virtual IPs and LoadBalancer Services it handles. Read-only. | [Artifact&nbsp;Hub](https://artifacthub.io/packages/headlamp/headlamp-kube-vip/headlamp-kube-vip) |
| [**Polaris**](https://github.com/farhoodlabs/headlamp-polaris-plugin) | Shows Fairwinds Polaris audit results: the cluster score, the most serious issues, and the failing checks per namespace and workload. Also manages exemptions. | [Artifact&nbsp;Hub](https://artifacthub.io/packages/headlamp/headlamp-polaris/headlamp-polaris) |
| [**Rook**](https://github.com/farhoodlabs/headlamp-rook-plugin) | Shows the health, capacity, storage resources and CSI drivers of a Rook-Ceph deployment. Read-only. | [Artifact&nbsp;Hub](https://artifacthub.io/packages/headlamp/headlamp-rook/headlamp-rook-plugin) |
| [**Sealed Secrets**](https://github.com/farhoodlabs/headlamp-sealed-secrets-plugin) | Creates and manages Bitnami Sealed Secrets. Values are encrypted in your browser. | [Artifact&nbsp;Hub](https://artifacthub.io/packages/headlamp/headlamp-sealed-secrets/headlamp-sealed-secrets) |

<details>
<summary>How to install them</summary>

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

</details>

## 3D printing

- [**Bob**](https://git.farh.net/farhoodlabs/printer-bob) is a Voron V0 being rebuilt as a Pandora’s Box with three Galileo 2 Z drives. See the [SolidCraft rendering](https://git.farh.net/api/v1/repos/farhoodlabs/printer-bob/raw/cad/assembly.png), [build status](https://git.farh.net/farhoodlabs/printer-bob#user-content-build-status) and [printable parts](https://git.farh.net/farhoodlabs/printer-bob#user-content-parts-in-this-repository).
- [**Dr. Nefario**](https://git.farh.net/farhoodlabs/printer-drnefario) is a ZeroG Mercury One.1 rebuild with four CoreXY motors and a three-point Hydra bed. See the [SolidCraft rendering](https://git.farh.net/api/v1/repos/farhoodlabs/printer-drnefario/raw/cad/assembly.png), [build status](https://git.farh.net/farhoodlabs/printer-drnefario#user-content-print-status) and [printable parts](https://git.farh.net/farhoodlabs/printer-drnefario#user-content-parts-in-this-repository).
- [**Kevin**](https://git.farh.net/farhoodlabs/printer-kevin) is a black and yellow RatRig V-Minion with a cantilevered X beam and Squirrelbrain’s belted Z drive. See the [SolidCraft rendering](https://git.farh.net/api/v1/repos/farhoodlabs/printer-kevin/raw/cad/assembly.png), [build status](https://git.farh.net/farhoodlabs/printer-kevin#user-content-build-status) and [printable parts](https://git.farh.net/farhoodlabs/printer-kevin#user-content-parts-in-this-repository).

## Intervals.icu for Claude

A self-hosted MCP server that lets Claude read and update training data in [Intervals.icu](https://intervals.icu/). It runs as three services:

- [**intervalsicu-mcp**](https://github.com/farhoodlabs/intervalsicu-mcp): the MCP server, covering activities, events, wellness, power curves and gear. A fork of [mvilanova/intervals-mcp-server](https://github.com/mvilanova/intervals-mcp-server), reworked for multiple users.
- [**intervalsicu-mcp-ui**](https://github.com/farhoodlabs/intervalsicu-mcp-ui): the portal where users sign in and connect their Intervals.icu account, and admins approve them.
- [**intervalsicu-mcp-auth**](https://github.com/farhoodlabs/intervalsicu-mcp-auth): the OAuth 2.1 server the other two rely on.

## Other plugins

- [**paperclip-plugin-k8s**](https://github.com/farhoodlabs/paperclip-plugin-k8s): runs [Paperclip](https://github.com/paperclipai/paperclip) agent environments in Kubernetes pods.
- [**dify-plugin-minimax-kit**](https://github.com/farhoodlabs/dify-plugin-minimax-kit): MiniMax image, music, voice and video generation for [Dify](https://github.com/langgenius/dify). A fork of [quicksandznzn/dify-plugin-minimax-kit](https://github.com/quicksandznzn/dify-plugin-minimax-kit) that uses the `minimax.io` API.

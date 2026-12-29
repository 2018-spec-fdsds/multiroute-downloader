# MultiRoute Downloader

<!-- product-languages:start -->
<p align="center" dir="ltr">
<strong>English</strong> · <a href="README.ru.md">Русский</a> · <a href="docs/overview/de.md">Deutsch</a> · <a href="docs/overview/es.md">Español</a> · <a href="docs/overview/fr.md">Français</a> · <a href="docs/overview/zh.md">中文</a><br />
<a href="docs/overview/ko.md">한국어</a> · <a href="docs/overview/ar.md">العربية</a> · <a href="docs/overview/it.md">Italiano</a> · <a href="docs/overview/ja.md">日本語</a> · <a href="docs/overview/hi.md">हिन्दी</a> · <a href="docs/overview/vi.md">Tiếng Việt</a>
</p>
<!-- product-languages:end -->

**Before using gateways, open Network settings, select a free virtual IP address for the application, click Check and apply, and wait for confirmation that the address has been assigned. Then test the gateways. Entering the address alone is not enough.**

**4.6.15 — Download comments:** Right-click any active, paused, failed or completed download and choose **Add/edit comment…**. Enter or edit several lines, then click **Save**. The comment survives application restarts and appears in File details and the download tooltip.

When you save, MultiRoute writes the exact comment as UTF-8 in `filename.ext.md` beside the target file, retaining the complete filename and extension. If writing fails or an existing Markdown file is unowned or externally changed, the comment remains in the application and that file is preserved. Saving an empty comment clears the application comment and removes only its own unchanged sidecar.

Opening MultiRoute again brings the existing window to the front, including when it is minimized or hidden in the tray, without restarting downloads or the queue. Activation requests during the first startup are retained until the window is ready. Duplicate autostart launches remain quiet; strict service identity and secret checks continue to protect the local API.


<p align="center"><img src="docs/images/multiroute-hero-4.6.15.svg" width="1320" alt="MultiRoute Downloader — More connections. One download." /></p>

<p align="center"><strong>Download large files with the connections you already have.</strong><br />Combine independent broadband and mobile gateways for large downloads, preserve resumable progress and check the finished file.</p>

<p align="center">
  <a href="https://github.com/2018-spec-fdsds/multiroute-downloader/releases/tag/v4.6.15"><strong>Download 4.6.15</strong></a> ·
  <a href="downloads/README.md">Current downloads</a> ·
  <a href="docs/en.md">User guide</a> ·
  <a href="docs/support.md">Support the project</a> ·
  <a href="API.ru.txt">API reference</a> ·
  <a href="README.ru.md">Русский</a>
</p>

**On macOS:** [Install, first start and permissions](docs/macos/en.md) · [Русский](docs/macos/ru.md) · [12 languages](docs/macos/README.md)

**HLS video (4.5+):** [Illustrated Chrome / Edge walkthrough](docs/hls/HLS-CHROME-EDGE.en.md) · [Try the GitHub test stream](docs/examples/hls/README.md) · [12 languages](docs/hls/README.md)

## Why MultiRoute exists

The idea came from a familiar home-network problem: wired broadband, a mobile router and a backup Internet connection were all available, but a large download still used only the computer’s default gateway. When that connection slowed down or failed, the other links could not help.

MultiRoute brings those independent links into one download workspace. Available gateways take file segments from a shared queue; faster gateways take more work, and unfinished segments from a stalled connection can be reassigned. The app preserves supported resumable progress, assembles the result and compares it with an available reference checksum.

- **More bandwidth for one file.** Independent uplinks fetch different parts concurrently. Their combined capacity can shorten a large download when the source and local network can keep up.
- **Progress through interruptions.** Completed parts are saved; working gateways keep downloading and stalled segments can return to the shared pool.
- **Visible control.** Follow total and per-gateway speed, change gateway selection during a transfer and see how each connection contributes.
- **Repeatable workflows.** Reuse site profiles, queue link lists or hand transfers to the local API from scripts and development tools.

Actual gains depend on independent uplinks, source limits and the local network. Routers sharing one upstream connection do not multiply its bandwidth.

![Shared gateways, reliable progress, verification, protected DNS and transfer controls](docs/images/multiroute-features.svg)

### Traffic paths

![MultiRoute traffic with and without the system VPN](docs/images/traffic-paths-en.svg)

This LAN example uses **192.168.1.60** for Windows and **192.168.1.70** for MultiRoute. The virtual address sends file segments through the selected routers while other applications follow Windows routing. With HAPP as the system HTTP proxy, **127.0.0.1:10809** is the listener on the PC. The VPN client reaches its server over the physical connection. The remote site sees the public exit address.

In the 4.6.7 desktop video mode, the **OS** symbol identifies the system path. Checking a URL and transferring its data are separate stages. A red **×** is a failed check for that URL on that path. A gateway that passes the check can fetch segments alongside the system path.

### Useful with a single connection, too

Use supported resume, published-checksum comparison, protected DNS, batch queues, schedules, site profiles, uploads and the local API. Start with one gateway; add others when available.

## Video, automation and the new courier

- **Video downloads.** The Chrome/Edge integration can detect supported HLS streams and send video pages to MultiRoute. Select an available quality; supported HLS fragments can be resumed and assembled in playlist order. Encrypted or DRM-protected streams and unsupported live streams cannot be downloaded with this HLS path. [Illustrated guide](docs/hls/HLS-CHROME-EDGE.en.md).
- **OS / VPN and gateways.** The app checks access through the system connection and selected gateways. The OS indicator shows when a transfer uses the system path; failed path checks are marked in the gateway column. Availability depends on the site and connection.
- **Folders and file types.** Choose a default save folder and video, audio and image destinations, with editable extensions for each category.
- **Automation.** The local API lets other applications and scripts create and monitor downloads. The product also provides CLI, MCP and webhook adapters; availability depends on licensing and configuration. [API reference](API.ru.txt).
- **Courier.** Four adult courier appearances use alternating walking and running cycles, with a selectable 40–200% size. The sack reflects the combined remaining data; an error animation and delivery animation show changes in transfer state.

## From everyday need to practical control

| You want to… | MultiRoute provides |
| --- | --- |
| **Use available connections** | A shared HTTP segment queue, 1–8 editable gateway profiles and live selection of one, several or all gateways. |
| **Keep and check large files** | Supported resume, saved parts, automatic assembly and publisher-reference checks using MD5, SHA-256 or SHA-512. |
| **Protect DNS requests** | Encrypted DoH/DoT, presets or custom providers and local DNSSEC, without changing OS DNS settings or routes. |
| **Organize multiple downloads** | Bulk links, priorities, daily windows, delayed starts, speed/job limits, per-gateway statistics, graphs and dated history. |
| **Reuse familiar sites** | Saved profiles, remote folder browsing, FTP/FTPS/SFTP uploads and archive previews. |
| **Fit your workflow** | Browser link delivery, a local API, twelve languages, light/dark/system themes, keyboard paste, system folder dialogs, a speed tray and optional start at sign-in. |

| Transfer | Supported options |
| --- | --- |
| **Download** | HTTP/HTTPS, FTP, explicit FTPS, SFTP, WebDAV, Metalink, BitTorrent and magnet; Hugging Face links and repository file selection. |
| **Upload** | FTP, explicit FTPS and SFTP, with site profiles and SHA-256 readback verification. |
| **Archive preview** | ZIP, TAR, 7Z and RAR listings before the full download, when byte ranges and supported headers are available. |

### Know what was verified

File checks compare assembled data with a trusted reference when available; a local hash alone does not establish publisher identity. DoH/DoT encrypt DNS transport; DNSSEC separately validates signed DNS data. These checks do not establish that downloaded content is harmless. Hugging Face CDN responses with 18 or 25 IPv4 addresses now pass DNSSEC validation within the bounded 64-address limit. If local validation encounters a technical failure in Validate mode, the lookup can recover through the same encrypted DoH/DoT provider and selected gateway without local DNSSEC validation. Logs record the cause, provider, transport, gateway and result. The configured DNSSEC mode stays enabled; strict mode and invalid signatures remain fail closed, and OS routes and system DNS are unchanged. The download list shows the start date and time immediately before Gateways.

## Download and install

**Current version: 4.6.15.** Native installers include private Java 21 and the platform network component. Open the application from its normal icon.

| Your computer | Single-file installer |
| --- | --- |
| **Windows 11 · x64** | [Windows Setup EXE](https://github.com/2018-spec-fdsds/multiroute-downloader/releases/download/v4.6.15/MultiRoute-Downloader-4.6.15-Windows-x64-Setup.exe) |
| **Mac · Apple Silicon · macOS 26+** | [Apple Silicon PKG](https://github.com/2018-spec-fdsds/multiroute-downloader/releases/download/v4.6.15/MultiRoute-Downloader-4.6.15-macOS-arm64.pkg) |
| **Mac · Intel · macOS 15+** | [Intel PKG](https://github.com/2018-spec-fdsds/multiroute-downloader/releases/download/v4.6.15/MultiRoute-Downloader-4.6.15-macOS-x86_64.pkg) |

[Chrome / Edge integration](docs/en.md#chrome-and-edge-integration) · [Checksums and report](downloads/v4.6.15/README.md) · [Download details](downloads/README.md)

Windows Setup uses English and creates a desktop shortcut. Npcap is checked separately and its official installer is offered when needed; macOS uses system libpcap. See your language guide for installation and security confirmations. Public native installers cover Windows and macOS; a Linux 4.x installer is not included here.

**Free / Pro in 4.6.15:** Free uses up to **2 gateways**, **3 simultaneous downloads** and creates **3 site profiles**, with Graphite/System appearance. The corresponding Pro capabilities allow up to **8 gateways**, **32 simultaneous downloads**, additional profiles, priorities, gateway history/reports, batch operations, the external API and extra styles. Free does not deliberately throttle download speed. [Full capability details](docs/licensing.en.md).




## Mac gateway transport

- **Mac gateway replies with a manual address.** The POSIX capture setup is corrected so both a manually selected application address and DHCP use a receive mode that accepts replies addressed to the application’s own MAC, matching the existing Windows behavior. A working system ping tests the computer’s own connection; it does not prove that the application’s virtual address can receive gateway replies.

- Existing DHCP diagnostics keep their twelve-language wording instead of being replaced by a generic error. The existing authorization behavior is unchanged: normal network checks reuse the prepared component. This changes neither API endpoints nor interface controls, OS routes or the physical adapter MAC. First privileged Ethernet BPF access may still need normal administrator authorization.

This addresses one capture-mode mismatch, not every cause of an unreachable gateway. Address availability, subnet and DHCP-lease/conflict checks remain active. Physical Mac transfers with a manual address still require hardware confirmation; wired Ethernet remains required.

### Transfer controls at a glance

- **Safer Mac startup and gateway setup.** Native Mac startup recovers the recognizable legacy relative default, including a missing leading slash, using a verified existing profile or an empty user-owned default. Ambiguous custom locations still require an explicit choice instead of guessing.

- After gateway preparation fails or is cancelled, remaining gateways and background checks stop repeating authorization requests until you explicitly retry network setup. The first privileged start may still require the normal macOS administrator confirmation to open the Ethernet BPF device.

- The Mac network component 4.3.2 handles an adapter MAC hidden by macOS while retaining checks that protect the physical adapter. The application keeps its own MAC; OS routes and the physical adapter MAC are not changed. Mac icon and application name now use the same MultiRoute identity as Windows. Exit the app before running the PKG updater. The caller label of a real authorization dialog and physical LAN/DHCP transfers still require hardware confirmation; wired Ethernet remains required for this transport.



- **Remaining download data.** The download table now has a separate **Remaining data** column. It shows the bytes still to download, independently of the remaining-time estimate, and sorts numerically. The value uses current saved and in-flight progress, never falls below zero, and is shown as a dash while the total size is unknown.


- **Give your gateways a preference.** Set 0–1000 priorities and see them beside the gateway indicators. Higher-priority links are preferred for small files and receive more parallel segments for larger files. Other working gateways still help. This needs the separate `gateway_priorities` Pro capability.

- **See why a transfer stopped.** Open a file’s individual log from its context menu, including after completion, or use the searchable 25-topic error guide in Settings. Disk-full errors are explicit, and save locations show free space in GB.

- **Keep control of a busy queue.** Configure simultaneous downloads within your licence limit and automatic retries. Copy names of selected files, pause/resume selected supported jobs, and open a file’s folder with a double-click. Saved-prefix progress stays visible while a resumed segment waits for data.


<details>
<summary><strong>Searchable error guide — 25 topics in twelve languages</strong></summary>

![MultiRoute Downloader — Searchable error guide — 25 topics in twelve languages](docs/images/v4.6.15/multiroute-4.6.15-error-guide-en.png)

</details>

## See your transfers clearly

The workspace puts your files at the center: separate name and size columns, individual progress, total and per-gateway speed, a speed graph and file details. Graphite and System are included in Free; additional styles such as Rose require the corresponding Pro capability.

![MultiRoute Downloader — download queue and gateway speeds](docs/images/v4.6.15/multiroute-4.6.15-downloads-en.png)

<!-- comments-4.6.15 -->

![Download comments](docs/images/v4.6.15/multiroute-4.6.15-comment-editor-en.png)


*Current Windows interface, captured in an isolated demonstration profile. Example files, progress, speeds and Pro-enabled views illustrate the controls and are not performance measurements.*

<details>
<summary><strong>Network settings and speed history</strong></summary>

![Application address and protected DNS](docs/images/v4.6.15/multiroute-4.6.15-network-en.png)

![Gateway selection and speed checks](docs/images/v4.6.15/multiroute-4.6.15-network-gateways-en.png)

![MultiRoute Downloader — download speed history](docs/images/v4.6.15/multiroute-4.6.15-speed-graph-en.png)

</details>


## Choose your look

Choose from nine appearances: Graphite, Nordic, Streams Studio, Neon, Community, Chat, Studio, Rose and System. Graphite is the default. Graphite and System are included in Free; the other choices require the corresponding Pro appearance capability. Open Settings → Appearance to change the style and rounded controls. Your downloads continue while you choose.

<table>
<tr>
<td width="50%" valign="top"><strong>Graphite</strong><br /><a href="docs/images/v4.6.15/multiroute-4.6.15-downloads-en.png"><img src="docs/images/v4.6.15/multiroute-4.6.15-downloads-en.png" width="420" alt="Graphite" /></a></td>
<td width="50%" valign="top"><strong>Nordic</strong><br /><a href="docs/images/v4.6.15/multiroute-4.6.15-clean-nordic-en.png"><img src="docs/images/v4.6.15/multiroute-4.6.15-clean-nordic-en.png" width="420" alt="Nordic" /></a></td>
</tr>
<tr>
<td width="50%" valign="top"><strong>Streams Studio</strong><br /><a href="docs/images/v4.6.15/multiroute-4.6.15-clean-streams-en.png"><img src="docs/images/v4.6.15/multiroute-4.6.15-clean-streams-en.png" width="420" alt="Streams Studio" /></a></td>
<td width="50%" valign="top"><strong>Neon</strong><br /><a href="docs/images/v4.6.15/multiroute-4.6.15-clean-neon-en.png"><img src="docs/images/v4.6.15/multiroute-4.6.15-clean-neon-en.png" width="420" alt="Neon" /></a></td>
</tr>
<tr>
<td width="50%" valign="top"><strong>Community</strong><br /><a href="docs/images/v4.6.15/multiroute-4.6.15-clean-community-en.png"><img src="docs/images/v4.6.15/multiroute-4.6.15-clean-community-en.png" width="420" alt="Community" /></a></td>
<td width="50%" valign="top"><strong>Chat</strong><br /><a href="docs/images/v4.6.15/multiroute-4.6.15-clean-chat-en.png"><img src="docs/images/v4.6.15/multiroute-4.6.15-clean-chat-en.png" width="420" alt="Chat" /></a></td>
</tr>
<tr>
<td width="50%" valign="top"><strong>Studio</strong><br /><a href="docs/images/v4.6.15/multiroute-4.6.15-clean-studio-en.png"><img src="docs/images/v4.6.15/multiroute-4.6.15-clean-studio-en.png" width="420" alt="Studio" /></a></td>
<td width="50%" valign="top"><strong>Rose</strong><br /><a href="docs/images/v4.6.15/multiroute-4.6.15-clean-rose-en.png"><img src="docs/images/v4.6.15/multiroute-4.6.15-clean-rose-en.png" width="420" alt="Rose" /></a></td>
</tr>
<tr>
<td width="50%" valign="top"><strong>System</strong><br /><a href="docs/images/v4.6.15/multiroute-4.6.15-skin-system-en.png"><img src="docs/images/v4.6.15/multiroute-4.6.15-skin-system-en.png" width="420" alt="System" /></a></td>
<td width="50%" valign="top"></td>
</tr>
</table>

## A courier that follows your downloads

The optional desktop courier turns download progress into a visible load. Choose the man or woman in Appearance settings and set the size from 40% to 200%. The bag shows the combined known remaining data of active downloads and shrinks as bytes arrive. Movement follows their combined download speed; at zero speed the courier stands still. Small loads are carried on the shoulder, larger loads are dragged and very large loads show more effort.

Use the Avatar button to show or hide the courier. Drag it to move it, double-click with the left mouse button to show the application, or right-click for its options. This is a visual companion: files remain in their selected folders.

When a download finishes, the courier puts down the delivered load and fades. If work continues, it returns with the remaining data.

### Small remaining load

<table>
<tr>
<td width="50%" valign="top"><strong>Male courier</strong><br /><a href="docs/images/v4.6.15/man-256mib-walk.png"><img src="docs/images/v4.6.15/man-256mib-walk.png" width="420" alt="Male courier" /></a></td>
<td width="50%" valign="top"><strong>Female courier</strong><br /><a href="docs/images/v4.6.15/woman-256mib-walk.png"><img src="docs/images/v4.6.15/woman-256mib-walk.png" width="420" alt="Female courier" /></a></td>
</tr>
<tr>
<td width="50%" valign="top"><strong>Male courier 2</strong><br /><a href="docs/images/v4.6.15/male_brown-256mib-walk.png"><img src="docs/images/v4.6.15/male_brown-256mib-walk.png" width="420" alt="Male courier" /></a></td>
<td width="50%" valign="top"><strong>Female courier 2</strong><br /><a href="docs/images/v4.6.15/female_brown-256mib-walk.png"><img src="docs/images/v4.6.15/female_brown-256mib-walk.png" width="420" alt="Female courier" /></a></td>
</tr>
</table>

### Medium remaining load

<table>
<tr>
<td width="50%" valign="top"><strong>Male courier</strong><br /><a href="docs/images/v4.6.15/man-2048mib-walk.png"><img src="docs/images/v4.6.15/man-2048mib-walk.png" width="420" alt="Male courier" /></a></td>
<td width="50%" valign="top"><strong>Female courier</strong><br /><a href="docs/images/v4.6.15/woman-2048mib-walk.png"><img src="docs/images/v4.6.15/woman-2048mib-walk.png" width="420" alt="Female courier" /></a></td>
</tr>
<tr>
<td width="50%" valign="top"><strong>Male courier 2</strong><br /><a href="docs/images/v4.6.15/male_brown-2048mib-walk.png"><img src="docs/images/v4.6.15/male_brown-2048mib-walk.png" width="420" alt="Male courier" /></a></td>
<td width="50%" valign="top"><strong>Female courier 2</strong><br /><a href="docs/images/v4.6.15/female_brown-2048mib-walk.png"><img src="docs/images/v4.6.15/female_brown-2048mib-walk.png" width="420" alt="Female courier" /></a></td>
</tr>
</table>

### Large remaining load

<table>
<tr>
<td width="50%" valign="top"><strong>Male courier</strong><br /><a href="docs/images/v4.6.15/man-12288mib-walk.png"><img src="docs/images/v4.6.15/man-12288mib-walk.png" width="420" alt="Male courier" /></a></td>
<td width="50%" valign="top"><strong>Female courier</strong><br /><a href="docs/images/v4.6.15/woman-12288mib-walk.png"><img src="docs/images/v4.6.15/woman-12288mib-walk.png" width="420" alt="Female courier" /></a></td>
</tr>
<tr>
<td width="50%" valign="top"><strong>Male courier 2</strong><br /><a href="docs/images/v4.6.15/male_brown-12288mib-walk.png"><img src="docs/images/v4.6.15/male_brown-12288mib-walk.png" width="420" alt="Male courier" /></a></td>
<td width="50%" valign="top"><strong>Female courier 2</strong><br /><a href="docs/images/v4.6.15/female_brown-12288mib-walk.png"><img src="docs/images/v4.6.15/female_brown-12288mib-walk.png" width="420" alt="Female courier" /></a></td>
</tr>
</table>

## Settings at a glance

Set the download folder, site profiles and language, then adjust appearance, courier size and completion sounds. Network settings keep the application address, MAC, gateways and DNS in one place. Optional sounds can distinguish a single completed file from the completed queue, with built-in melodies or your own MP3/WAV clips up to 10 seconds.

<table>
<tr>
<td width="50%" valign="top"><strong>Application settings</strong><br /><a href="docs/images/v4.6.15/multiroute-4.6.15-settings-en.png"><img src="docs/images/v4.6.15/multiroute-4.6.15-settings-en.png" width="420" alt="Application settings" /></a></td>
<td width="50%" valign="top"><strong>Appearance, courier and sounds</strong><br /><a href="docs/images/v4.6.15/multiroute-4.6.15-appearance-en.png"><img src="docs/images/v4.6.15/multiroute-4.6.15-appearance-en.png" width="420" alt="Appearance, courier and sounds" /></a></td>
</tr>
<tr>
<td width="50%" valign="top"><strong>Application address and protected DNS</strong><br /><a href="docs/images/v4.6.15/multiroute-4.6.15-network-en.png"><img src="docs/images/v4.6.15/multiroute-4.6.15-network-en.png" width="420" alt="Application address and protected DNS" /></a></td>
<td width="50%" valign="top"><strong>Gateway selection and speed checks</strong><br /><a href="docs/images/v4.6.15/multiroute-4.6.15-network-gateways-en.png"><img src="docs/images/v4.6.15/multiroute-4.6.15-network-gateways-en.png" width="420" alt="Gateway selection and speed checks" /></a></td>
</tr>
</table>

<details>
<summary><strong>Download and upload workspaces</strong></summary>

<table>
<tr>
<td width="50%" valign="top"><strong>Create a download</strong><br /><a href="docs/images/v4.6.15/multiroute-4.6.15-new-download-en.png"><img src="docs/images/v4.6.15/multiroute-4.6.15-new-download-en.png" width="420" alt="Create a download" /></a></td>
<td width="50%" valign="top"><strong>Upload workspace</strong><br /><a href="docs/images/v4.6.15/multiroute-4.6.15-uploads-en.png"><img src="docs/images/v4.6.15/multiroute-4.6.15-uploads-en.png" width="420" alt="Upload workspace" /></a></td>
</tr>
</table>

</details>

## An API for your applications and AI coding workflow

Scripts, third-party applications and AI coding agents can ask MultiRoute to fetch model weights, datasets, libraries, assets and project artifacts needed for development. The caller receives progress, completion and checksum results, and can control the queue while MultiRoute handles gateways, retries and supported resume.

### Set it once in project instructions

Add MultiRoute as the default downloader in **Claude Code's `CLAUDE.md`**, **Codex's `AGENTS.md`**, or another agent's persistent project instructions. The agent can then create downloads for required project assets, retain job IDs, follow completion and check available publisher checksums without repeating the API setup in every prompt. A cloud model works when its tool runs locally; a remote chat needs a connected bridge to your computer.

**[One-time setup for AI agents](docs/ai-agents.en.md)** · **[Copy the project instruction block](docs/examples/ai-agent-instructions.md)** · [Русский](docs/ai-agents.ru.md)

The API runs locally at **`http://127.0.0.1:8765/api/v1`**. For example, send this JSON to **`POST /api/v1/jobs`** with `Content-Type: application/json`:

```json
{
  "url": "https://example.org/model.bin",
  "directory": "C:/Users/YOUR_USER/Downloads",
  "routes": [
    {"type": "gateway", "gateway": "192.168.1.1", "enabled": true}
  ]
}
```

General external API management requires the corresponding Pro capability; batch creation and gateway limits are checked separately. Replace the URL, folder and gateway with your values; configure the network first. Set routes explicitly: UI checkboxes are not copied into API requests. `201` means job creation; retain `id` and read `GET /jobs/{id}` for progress, `complete`/`failed` status and checksum details. The example is illustrative and does not submit a download.

[API reference](API.ru.txt) · [OpenAPI schema](openapi.yaml) · [Integration guide](docs/en.md#multiroute-api)

## Start in four steps

1. **Install** your platform’s package and follow its guide.
2. **Choose network settings:** wired Ethernet, gateways in the same IPv4 LAN and an unused application virtual address. This leaves other applications’ OS routes unchanged.
3. **Select and test gateways.** Defaults are `192.168.1.1`–`192.168.1.4`, with virtual address `192.168.1.70`; edit them for your network.
4. **Paste a link or list, choose a folder and start.** Follow each gateway’s contribution and final verification.

<details>
<summary><strong>Requirements and transfer details</strong></summary>

- Multi-gateway transport supports public IPv4 over wired Ethernet; Wi-Fi-only/VPN-only adapters, IPv6-only sources and local-LAN torrent peers are outside this mode.
- Segmented resume needs range support and stable source identity. HTTP segments default to 20 MiB; stalled work can be reassigned after 60 seconds without data, once its writer closes. Non-resumable HTTP restarts after interruption. Torrent pieces use metadata hashes.
- One upload file uses one gateway; multiple files can use different gateways. Readback verification uses bandwidth and needs remote read/write/rename permissions. Archive preview has metadata/header limits.
- Schedules require the app running and computer awake; they do not wake it or schedule the separate upload queue.
- System DNS follows OS/VPN policy. DNSSEC root anchors update with releases. Encrypted DNS does not itself encrypt HTTP/FTP file contents.
- Installers are unsigned; macOS packages are not Developer ID signed or notarized. Follow normal confirmations in the guides without disabling system protections. Each release includes its verification report and remaining limits.

</details>

## Guides in twelve languages

[English](docs/en.md) · [Русский](docs/ru.md) · [Deutsch](docs/de.md) · [Español](docs/es.md) · [Français](docs/fr.md) · [中文](docs/zh.md)<br />
[한국어](docs/ko.md) · [العربية](docs/ar.md) · [Italiano](docs/it.md) · [日本語](docs/ja.md) · [हिन्दी](docs/hi.md) · [Tiếng Việt](docs/vi.md)


<a name="application-virtual-ip"></a>

### Application address and current packages

The application uses its own local IPv4 address and application MAC so its selected gateways can operate independently of the OS default gateway, without changing OS routes or the physical adapter MAC. Use a free address in the same actual subnet. Keep a manual address outside automatic DHCP allocation, or reserve/exclude it on the LAN DHCP servers; then use **Check and apply** in Network settings. [Address selection and checks](docs/en.md#application-virtual-ip).

The Windows 4.6.15 installer payload and metadata have been verified. macOS packages passed native and Java runtime checks on the target Mac runners. Physical Mac LAN/DHCP gateway transfers still need hardware validation. [Verification report](NATIVE-INSTALLER-TESTS.json).


## Support the project

If MultiRoute is useful to you, you can [support its development voluntarily](docs/support.md).

<p align="center"><a href="docs/support.md"><img src="docs/images/support-qr.png" width="130" alt="Support MultiRoute — QR code" /></a></p>

## Owner and licence

Created by **[2018-spec-fdsds](https://github.com/2018-spec-fdsds)**. Free use includes personal and organizational/business use. Selling the original application, charging for its licence or paid redistribution requires separate written permission. General modification/redistribution rights are not granted; third-party terms remain applicable.

[Licence](LICENSE.txt) · [Licence summary](LICENSING.md) · [Third-party notices](THIRD-PARTY-NOTICES.txt)

This distribution area contains the current 4.6.15 installers and user documentation.

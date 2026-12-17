# Perfect Streamer Meshwork — all-in-one IPTV / OTT head-end software for TV operators

**Perfect Streamer Meshwork** (Perfect Streamer®, PSS) is operator-grade streaming server software for TV operators, ISPs and
OTT services. One Linux install is a complete IPTV / OTT head-end: **DVB-S/S2, DVB-T/T2 and DVB-C ingest** with CI/CAM and BISS
descrambling, IP ingest (SRT, RIST, UDP/RTP multicast, HLS, RTMP, RTSP and the **Perfect Stream (PS1)** protocol), re-multiplexing
and MPTS, **transcoding** on NVIDIA or Intel GPUs or the CPU, an **IPTV head-end with multicast and EPG**, **OTT delivery over
HLS, LL-HLS and MPEG-DASH** with encryption, a **network DVR with catch-up and timeshift of up to 90 days**, and TR 101 290
monitoring. Several servers form a Meshwork domain with one web console and redundancy across nodes. One licence per server
includes every feature; a free 30-day trial runs on your own servers. It runs on Linux (RHEL / AlmaLinux and Debian / Ubuntu)
and is managed from a web UI and an HTTP API.

[Website](https://meshwork.pstreamer.tv) · [Documentation](https://doc2.pstreamer.tv/en/) · [Download the demo](https://github.com/perfect-soft/perfect-streamer/releases/tag/v2.2.0.702) · [Pricing](https://meshwork.pstreamer.tv/en/pricing/) · [Free 30-day trial](https://meshwork.pstreamer.tv/en/trial/) · [Help Center](https://support.pstreamer.tv/) · [Pre-sales & purchase](https://support.pstreamer.tv/crm/support/new/purchase) · [Support](mailto:support@pstreamer.tv)

![Streams list](assets/streams-list.png)

## Features

- **Transport protocols:** Perfect Stream (PS1), SRT (caller / listener / rendezvous, AES), RIST, Pro-MPEG FEC,
  UDP / RTP unicast and multicast (IGMP v3 SSM), TCP, HTTP, HLS and RTSP input.
- **Stream reliability:** input failover with backup sources, jitter elimination and stream synchronization,
  PCR correction and restamping.
- **MPEG-TS processing:** MPTS multiplexer and demultiplexer (T-STD / TR 101 290 compliant), PID remapping,
  metadata (PSI/SI) modification, EIT generator, EPG server (XMLTV), AES encryption, mosaic.
- **Analysis and monitoring:** real-time TR 101 290 analyzer, per-PID bitrate statistics, charts, alerts;
  Zabbix, Prometheus, Telegraf / InfluxDB and Grafana integration.
- **DVB:** DVB-S/S2, DVB-C, DVB-T/T2 cards and ASI devices, DVB scanner, CI/CAM and BISS-1 / BISS-E descrambling, multi-stream T2-MI.
- **OTT and DVR:** HLS, LL-HLS, MPEG-DASH on CMAF with ABR and encryption, network DVR with catch-up and timeshift (up to 90 days), WebVTT subtitles.
- **Transcoding:** NVIDIA NVENC, Intel VPL and software (CPU) transcoders as separate packages.

The current version, **Perfect Streamer Meshwork** (2.x), adds Meshwork clustering (streamers managed from one UI), Low-Latency HLS / DASH on CMAF, DVR / timeshift,
and a new web UI.

<table>
  <tr>
    <td><img src="assets/meshwork-topology.png" alt="Meshwork topology: five streamers linked over PS1, SRT and UDP"></td>
    <td><img src="assets/pipeline-stream.png" alt="Signal path of a stream: inputs with failover, outputs, OTT and MPTS"></td>
  </tr>
  <tr>
    <td><img src="assets/stream-stats.png" alt="Live stream statistics with bitrate chart and continuity counters"></td>
    <td><img src="assets/stream-tr290.png" alt="TR 101 290 analysis report with priority 1 and 2 checks"></td>
  </tr>
</table>

*Screenshots: Perfect Streamer Meshwork web UI.*

## Perfect Streamer Meshwork 2.2

**Version 2.2.0.702** (package 2.2.0.702-2, 2026-12-13) is the current stable release, in the main channel of the package
repository. It brings together everything from the 2.1 betas. The free demo is on the same version:
`pstreamer-demo` 2.2.0.702, see [Install the free demo](#install-the-free-demo).

New in 2.2:

- **Meshwork reserve for multicast outputs:** UDP, RTP and Pro-MPEG outputs of several streamers form one reserve group;
  one node sends, and if its node, input or output fails another node takes over on the common timeline, on a key frame,
  without a gap or a duplicate at the receivers.
- **OTT / DVR reserve for viewers:** an HLS viewer whose node fails keeps watching from another node of the group;
  a new viewer of a failed stream and a catch-up request for a period this node has not recorded are redirected to a
  node that can serve them.
- **Timeshift and archive export:** watch a stream with a DVR archive from a past moment as live, with a constant delay,
  over HLS, LL-HLS and DASH; export a fragment of the archive to an MPEG-TS or MP4 file without transcoding.
- **Console player:** watch a stream or an adaptive bundle in the browser the way a viewer sees it: live, archive and
  timeshift, seeking with the arrow keys, quality selection for adaptive bundles.
- **RTMP and RTMPS publishing:** software and hardware encoders publish streams to the node's own RTMP server.
- **SMPTE ST 2022-7 and ST 2022-1 FEC:** RTP and Pro-MPEG inputs take one stream over two network paths; standard
  Pro-MPEG FEC on inputs and outputs.
- **Transcoders:** AAC with the Fraunhofer FDK encoder (higher quality, about half the CPU load), audio encoded once for
  outputs with the same settings, overload alerts.
- **Monitoring:** «No data» on outputs, new alerts (transcoder overload, small UDP receive buffer, stalled processing
  thread, A/V drift), alerts to team messengers over a webhook, SRT round-trip time and retransmissions.
- **Security:** PSE2 encryption for Pro-MPEG and PS1.
- **Installation:** a test instance next to a production node; the node chooses the licence key itself.

[What's new in 2.2.0](https://doc2.pstreamer.tv/en/manual/whats_new/index.html#whats-new-2-2-0-702) ·
[Players and the OTT/DVR reserve](https://doc2.pstreamer.tv/en/manual/extras/ott_players.html) ·
[Free demo: editions compared](https://doc2.pstreamer.tv/en/manual/install/demo.html)

## Editions

| | Free demo | Perfect Streamer Meshwork trial | Perfect Streamer Meshwork licence |
|---|---|---|---|
| Where | package repository, [Releases](https://github.com/perfect-soft/perfect-streamer/releases) | package repository | package repository |
| Streams | up to 5 (SPTS) | unlimited | per licence |
| Transcoding | software (CPU), one profile | all transcoders | all transcoders |
| Meshwork | up to 3 nodes | unlimited | unlimited |
| Time limit | none | 30 days | per licence |
| Licence | [Demo licence](LICENSE.md): evaluation, non-commercial | EULA | EULA |

Full comparison of the editions: [Free demo](https://doc2.pstreamer.tv/en/manual/install/demo.html).

**Prices:** [yearly and perpetual licences per server](https://meshwork.pstreamer.tv/en/pricing/), every feature included.

**Pre-sales consultation and purchase:** [send a request](https://support.pstreamer.tv/crm/support/new/purchase) in the [Perfect Streamer Help Center](https://support.pstreamer.tv/) (prices, payment, a quote, the trial).
No password is needed: confirm with your Google account (Gmail or Google Workspace) or with a code sent to your email;
the sales team answers in your request and by email. Or write to
[support@pstreamer.tv](mailto:support@pstreamer.tv).

## Install Perfect Streamer Meshwork (2.x, trial)

The package repository works over HTTPS; packages and metadata are signed with the key
**Perfect Streamer Repository &lt;support@pstreamer.tv&gt;**, fingerprint
`E391 9454 BFD9 DEA4 6CDE C886 5BDD 7AE6 BEB5 D084`.

**RHEL / AlmaLinux / Rocky 8+:**

```sh
sudo dnf config-manager --add-repo=https://repo.pstreamer.tv/pub/pstreamer/pstreamer2.repo
sudo dnf -y install pstreamer
sudo /opt/pss/tools/activate.sh        # applies the 30-day trial licence and starts the service
```

**Debian / Ubuntu:**

```sh
sudo wget https://repo.pstreamer.tv/pub/pstreamer-archive-keyring.gpg -O /usr/share/keyrings/pstreamer-archive-keyring.gpg
sudo wget https://repo.pstreamer.tv/pub/deb/dists/pstreamer/pstreamer2.list -O /etc/apt/sources.list.d/pstreamer2.list
sudo apt-get update && sudo apt-get install -y pstreamer
sudo /opt/pss/tools/activate.sh
```

Then open `http://<server>:8808` (login `admin`, password `admin`) and change the password.
Full guide, RHEL 7 and other systems: [installation](https://doc2.pstreamer.tv/en/manual/install/index.html).

## Install the free demo

The demo is the `pstreamer-demo` package (2.2.0.702) from the same signed repository as the full edition, or a `.rpm` /
`.deb` file from the [2.2.0.702 release](https://github.com/perfect-soft/perfect-streamer/releases/tag/v2.2.0.702):

```sh
# RHEL / AlmaLinux / Rocky 8+
sudo dnf config-manager --add-repo=https://repo.pstreamer.tv/pub/pstreamer/pstreamer2.repo
sudo dnf -y install pstreamer-demo

# Debian / Ubuntu
sudo wget https://repo.pstreamer.tv/pub/pstreamer-archive-keyring.gpg -O /usr/share/keyrings/pstreamer-archive-keyring.gpg
sudo wget https://repo.pstreamer.tv/pub/deb/dists/pstreamer/pstreamer2.list -O /etc/apt/sources.list.d/pstreamer2.list
sudo apt-get update && sudo apt-get install -y pstreamer-demo
```

The demo needs no licence key and no activation and starts right after installation. Web UI: `http://<server>:8808`,
login `admin` / `admin`; change the password. `pstreamer-demo` and `pstreamer` exclude each other: to move to the trial or
a licence, remove the demo first, then install `pstreamer`.
The previous 1.x demo stays in the [1.11.1 release](https://github.com/perfect-soft/perfect-streamer/releases/tag/v1.11.1)
and the 1.x repository; its documentation is at [doc.pstreamer.tv](https://doc.pstreamer.tv/en/index.html).

## After installation

| Path | Content |
|---|---|
| `/usr/local/bin/pss` | the server binary |
| `/opt/pss/config/pss.properties` | global options |
| `/opt/pss/config/pss_default.json` | default configuration |
| `/usr/lib/systemd/system/pss.service` | systemd unit |
| `/var/log/pss/` | logs |

```sh
systemctl status pss              # service state
journalctl -u pss -n 20           # why the service did not start
tail -n 20 /var/log/pss/main.log  # application log
```

## Free tools

[**Perfect Streamer Toolkit**](https://github.com/perfect-soft/perfect-streamer-toolkit): open-source (Apache-2.0) command-line tools
for MPEG transport streams. The first one, **ts_analyze**, checks a live UDP stream or a TS file against ETSI TR 101 290, models the
T-STD buffers and measures PCR accuracy, with a pass/fail exit code for scripts and monitoring. Static Linux binaries in the
[releases](https://github.com/perfect-soft/perfect-streamer-toolkit/releases).

## Support

- Questions and ideas: [Discussions](https://github.com/orgs/perfect-soft/discussions)
- Bugs in the demo: [Issues](https://github.com/perfect-soft/perfect-streamer/issues)
- Pre-sales consultation, prices and purchase: [request form](https://support.pstreamer.tv/crm/support/new/purchase) in the [Perfect Streamer Help Center](https://support.pstreamer.tv/)
- Commercial questions, licences, trials: [support@pstreamer.tv](mailto:support@pstreamer.tv)
- Community: [forum](https://forum.pstreamer.tv/), [Telegram](https://t.me/PerfectStreamer)

© Perfect Soft LLC. Perfect Streamer® is a registered trademark. The software is distributed under the
[demo licence](LICENSE.md) (free demo) or the EULA (licensed versions); the source code is not published.

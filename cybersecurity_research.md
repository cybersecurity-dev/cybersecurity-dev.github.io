---
layout: default
title: Cybersecurity Research
---

# Cybersecurity Research

My research asks how malware and software vulnerabilities can be detected reliably, even when attackers try to hide them. I combine reverse engineering with machine learning, from static and dynamic features to graph-based models.

This page collects my reading lists and tools for each research area. "Research" links lead to lists of scientific papers.

```mermaid
flowchart TB
    CR(["Cybersecurity<br/>Research"])
    CR --> MD["<b>Malware detection</b><br/>Static · Dynamic<br/>Graph-based"]
    CR --> VD["<b>Vulnerability detection</b><br/>Source code · Binary<br/>Fuzzing"]
    CR --> SC["<b>Smart contracts</b><br/>Malicious<br/>Vulnerable"]
    CR --> NAD["<b>Network anomalies</b><br/>Packets and flows<br/>Time series"]

    MD & VD & SC & NAD --> PIPE

    subgraph PIPE["Shared research pipeline"]
        direction LR
        DS["Datasets and<br/>threat intelligence"] --> FE["Feature<br/>extraction"] --> ML["AI/ML<br/>models"] --> EV["Evaluation"] --> DP["Deployment"]
        EV -. "refine" .-> FE
    end

    click MD "#malware-detection" "Go to malware detection"
    click VD "#vulnerability-detection" "Go to vulnerability detection"
    click SC "#smart-contract-security" "Go to smart contracts"
    click NAD "#network-anomaly-detection" "Go to network anomaly detection"

    classDef root fill:#172554,stroke:#60a5fa,color:#fff,stroke-width:3px
    classDef malware fill:#7f1d1d,stroke:#f87171,color:#fff
    classDef vuln fill:#713f12,stroke:#fbbf24,color:#fff
    classDef contract fill:#134e4a,stroke:#2dd4bf,color:#fff
    classDef network fill:#14532d,stroke:#4ade80,color:#fff
    classDef shared fill:#3b0764,stroke:#c084fc,color:#fff
    class CR root
    class MD malware
    class VD vuln
    class SC contract
    class NAD network
    class DS,FE,ML,EV,DP shared
```

## Malware Detection

### By platform

| Platform | Static | Dynamic | Graph-based |
|---|---|---|---|
| [Android](https://github.com/cybersecurity-dev/awesome-android-malware-analysis) | [Analysis](https://github.com/cybersecurity-dev/awesome-static-android-malware-analysis)<br>[Research](https://github.com/cybersecurity-dev/awesome-static-android-malware-detection-scientific-research) | [Analysis](https://github.com/cybersecurity-dev/awesome-dynamic-android-malware-analysis)<br>[Research](https://github.com/cybersecurity-dev/awesome-dynamic-android-malware-detection-scientific-research) | [Detection](https://github.com/cybersecurity-dev/awesome-graph-based-android-malware-detection)<br>[Research](https://github.com/cybersecurity-dev/awesome-graph-based-android-malware-detection-scientific-research) |
| [Linux](https://github.com/cybersecurity-dev/awesome-linux-malware-analysis) | [Analysis](https://github.com/cybersecurity-dev/awesome-static-linux-malware-analysis)<br>[Research](https://github.com/cybersecurity-dev/awesome-static-linux-malware-detection-scientific-research) | [Analysis](https://github.com/cybersecurity-dev/awesome-dynamic-linux-malware-analysis)<br>[Research](https://github.com/cybersecurity-dev/awesome-dynamic-linux-malware-detection-scientific-research) | [Detection](https://github.com/cybersecurity-dev/awesome-graph-based-linux-malware-detection)<br>[Research](https://github.com/cybersecurity-dev/awesome-graph-based-linux-malware-detection-scientific-research) |
| [Windows](https://github.com/cybersecurity-dev/awesome-windows-malware-analysis) | [Analysis](https://github.com/cybersecurity-dev/awesome-static-windows-malware-analysis)<br>[Research](https://github.com/cybersecurity-dev/awesome-static-windows-malware-detection-scientific-research) | [Analysis](https://github.com/cybersecurity-dev/awesome-dynamic-windows-malware-analysis)<br>[Research](https://github.com/cybersecurity-dev/awesome-dynamic-windows-malware-detection-scientific-research) | [Detection](https://github.com/cybersecurity-dev/awesome-graph-based-windows-malware-detection)<br>[Research](https://github.com/cybersecurity-dev/awesome-graph-based-windows-malware-detection-scientific-research) |

### Advanced malware

| Type | Overview | Resources | Papers |
|---|---|---|---|
| Packed | [Overview](https://github.com/cybersecurity-dev/awesome-executable-packing) | | [Research](https://github.com/cybersecurity-dev/awesome-packed-malware-detection-scientific-research) |
| Oligomorphic | [Overview](https://github.com/cybersecurity-dev/awesome-oligomorphic-malware) | [Resources](https://github.com/cybersecurity-dev/awesome-oligomorphic-malware-resources) | [Research](https://github.com/cybersecurity-dev/awesome-oligomorphic-malware-detection-scientific-research) |
| Polymorphic | [Overview](https://github.com/cybersecurity-dev/awesome-polymorphic-malware) | [Resources](https://github.com/cybersecurity-dev/awesome-polymorphic-malware-resources) | [Research](https://github.com/cybersecurity-dev/awesome-polymorphic-malware-analysis-scientific-research) |
| Metamorphic | [Overview](https://github.com/cybersecurity-dev/awesome-metamorphic-malware) | [Resources](https://github.com/cybersecurity-dev/awesome-metamorphic-malware-resources) | [Research](https://github.com/cybersecurity-dev/awesome-metamorphic-malware-analysis-scientific-research) |
| Fileless | [Overview](https://github.com/cybersecurity-dev/awesome-fileless-malware) | [Resources](https://github.com/cybersecurity-dev/awesome-fileless-malware-resources) | [Research](https://github.com/cybersecurity-dev/awesome-powershell-based-fileless-malware-scientific-research) |
| Rootkit | [Overview](https://github.com/cybersecurity-dev/awesome-rootkit-malware) | [Resources](https://github.com/cybersecurity-dev/awesome-rootkit-malware-resources) | [Research](https://github.com/cybersecurity-dev/awesome-rootkit-malware-analysis-scientific-research) |
| Bootkit | [Overview](https://github.com/cybersecurity-dev/awesome-bootkit-malware) | [Resources](https://github.com/cybersecurity-dev/awesome-bootkit-malware-resources) | [Research](https://github.com/cybersecurity-dev/awesome-bootkit-malware-analysis-scientific-research) |
| Advanced persistent threat (APT) | [Overview](https://github.com/cybersecurity-dev/awesome-advanced-persistent-threat) | [Resources](https://github.com/cybersecurity-dev/awesome-advanced-persistent-threat-resources) | [Research](https://github.com/cybersecurity-dev/awesome-advanced-persistent-threat-scientific-research) |

See also [Evasive Malware](https://github.com/cybersecurity-dev/awesome-evasive-malware) and [Advanced Malware Evasion Techniques](https://github.com/cybersecurity-dev/awesome-advanced-malware-evasion-techniques).

### Malicious scripts

* [PowerShell Script Detection Research](https://github.com/cybersecurity-dev/awesome-malicious-powershell-script-detection-scientific-research)
* [Linux Shell Script Detection Research](https://github.com/cybersecurity-dev/awesome-malicious-linux-shell-script-detection-scientific-research)
* [LinuxShell2Features](https://github.com/cybersecurity-dev/LinuxShell2Features) - feature extraction from shell scripts

### Network-based detection

* [Malware Traffic Analysis](https://github.com/cybersecurity-dev/awesome-malware-traffic-analysis)
* [Malware Traffic Analysis Research](https://github.com/cybersecurity-dev/awesome-malware-traffic-analysis-scientific-research)
* [Network Flow Research](https://github.com/cybersecurity-dev/awesome-network-flow-based-malware-detection-scientific-research)
* [Raw Packet Research](https://github.com/cybersecurity-dev/awesome-raw-packet-level-malware-detection-scientific-research)
* [Time Series Malware Detection Research](https://github.com/cybersecurity-dev/awesome-time-series-malware-detection-scientific-research)

### Datasets and cookbooks

* [Malware Datasets](https://github.com/cybersecurity-dev/awesome-malware-datasets)
* [Fileless Malware Cookbook](https://github.com/cybersecurity-dev/Fileless-Malware-Cookbook)
* [Oligomorphic Malware Cookbook](https://github.com/cybersecurity-dev/Oligomorphic-Malware-Cookbook)
* [Polymorphic Malware Cookbook](https://github.com/cybersecurity-dev/Polymorphic-Malware-Cookbook)
* [Metamorphic Malware Cookbook](https://github.com/cybersecurity-dev/Metamorphic-Malware-Cookbook)

## Vulnerability Detection

* [Vulnerability Research](https://github.com/cybersecurity-dev/awesome-vulnerability-research) - general overview
* [Android Vulnerability Research](https://github.com/cybersecurity-dev/awesome-android-vulnerability-research)
* [Linux Vulnerability Research](https://github.com/cybersecurity-dev/awesome-linux-vulnerability-research)
* [Windows Vulnerability Research](https://github.com/cybersecurity-dev/awesome-windows-vulnerability-research)
* [Fuzzing](https://github.com/cybersecurity-dev/awesome-fuzzing)
* [reVulnShield](https://github.com/cybersecurity-dev/reVulnShield) - remote vulnerability scanner

## Smart Contract Security

* [Malicious Smart Contract Research](https://github.com/cybersecurity-dev/awesome-malicious-smart-contract-scientific-research)
* [Vulnerable Smart Contract Research](https://github.com/cybersecurity-dev/awesome-vulnerable-smart-contract-scientific-research)
* [Smart Contract Datasets](https://github.com/cybersecurity-dev/awesome-smartcontract-datasets)
* [Smart Contract Feature Extractors](https://github.com/cybersecurity-dev/awesome-smartcontract-feature-extractor)
* [smartVulnShield](https://github.com/cybersecurity-dev/smartVulnShield) - smart contract vulnerability detector

## Network Anomaly Detection

* [Network Anomaly Detection](https://github.com/cybersecurity-dev/awesome-network-anomaly-detection) - general overview
* [Time Series Anomaly Detection Research](https://github.com/cybersecurity-dev/awesome-time-series-anomaly-detection-scientific-research)
* [Intrusion Detection Systems](https://github.com/cybersecurity-dev/awesome-intrusion-detection-system)
* [PCAP Feature Extractors](https://github.com/cybersecurity-dev/awesome-pcap-feature-extractor)

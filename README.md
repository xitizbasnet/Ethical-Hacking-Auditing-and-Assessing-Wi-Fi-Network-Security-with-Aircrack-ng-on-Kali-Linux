# Ethical Hacking: Auditing and Assessing Wi-Fi Network Security with Aircrack-ng on Kali Linux

![Kali Linux](https://img.shields.io/badge/Platform-Kali%20Linux-557C94?logo=kalilinux&logoColor=white)
![Aircrack-ng](https://img.shields.io/badge/Tool-Aircrack--ng-blue)
![Wireshark](https://img.shields.io/badge/Analysis-Wireshark-1679A7?logo=wireshark&logoColor=white)
![Wireless Security](https://img.shields.io/badge/Focus-Wireless%20Security-success)
![Lab](https://img.shields.io/badge/Environment-Authorized%20Lab-orange)

## 1. Project Overview

Wireless networks are widely used in homes, offices, and enterprise environments. Although Wi-Fi provides convenient connectivity, improperly configured wireless networks can expose organizations to unauthorized access, weak password attacks, and other security threats.

**Aircrack-ng** is a collection of command-line tools designed for wireless network security assessment. It supports wireless monitoring, packet capture, testing wireless adapter capabilities, and auditing WEP and WPA/WPA2 pre-shared keys.

This project demonstrates how to use Aircrack-ng on Kali Linux to examine wireless network security in an authorized laboratory environment.

The project covers:

- Installing and verifying Aircrack-ng.
- Identifying a compatible wireless adapter.
- Enabling monitor mode.
- Discovering nearby wireless networks.
- Capturing wireless traffic from an authorized access point.
- Capturing WPA/WPA2 authentication handshakes passively.
- Performing an offline password-strength assessment against an authorized capture.
- Analyzing captured packets using Wireshark.
- Understanding wireless security weaknesses and mitigation strategies.

> [!IMPORTANT]
> Perform these exercises only against a wireless access point that you own or have explicit written permission to assess. Do not capture private traffic, attempt to recover credentials from third-party networks, or disrupt other users' wireless connections.

## 2. Project Objectives

1. Understand wireless networking concepts such as SSID, BSSID, channels, and encryption.
2. Learn the functionality of Aircrack-ng tools.
3. Configure a wireless adapter for monitor mode.
4. Discover wireless networks in an authorized lab.
5. Understand how WPA/WPA2 authentication handshakes work.
6. Capture wireless traffic without disrupting connected clients.
7. Perform an offline password-strength assessment using a test wordlist.
8. Analyze captured wireless packets using Wireshark.
9. Identify weaknesses in wireless security configurations.
10. Understand how to secure Wi-Fi networks against common attacks.

## 3. Lab Environment and Architecture

### 3.1 Lab Components

| Component | Description | Example |
|---|---|---|
| Attacker / Assessment Machine | Kali Linux workstation | `192.168.1.100` |
| Wireless Access Point | Owned test router | `192.168.1.1` |
| Test Wireless Client | Authorized client connected to the test AP | `192.168.1.101` |
| Wireless Adapter | Monitor-mode-compatible Wi-Fi adapter | `wlan0` |
| Wireless Assessment Tool | Aircrack-ng suite | Aircrack-ng |
| Packet Analyzer | Wireshark | Wireshark |

The example IP addresses are illustrative. Replace them with addresses from your own isolated lab.

### 3.2 Required Hardware

A wireless adapter that supports monitor mode is required.

Some adapters also support packet injection, but packet injection is not necessary for the passive capture exercises in this project.

Before purchasing or using an adapter, verify:

- Linux driver compatibility.
- Monitor-mode support.
- Support for the required Wi-Fi frequency bands.
- Compatibility with your Kali Linux kernel.
- Whether the adapter requires an additional driver.

### 3.3 Network Architecture

```mermaid
flowchart TD
    A["Kali Linux Assessment Machine<br/>192.168.1.100"]
    B["Compatible Wireless Adapter<br/>Monitor Mode"]
    C["Authorized Wi-Fi Access Point<br/>192.168.1.1"]
    D["Authorized Test Client<br/>192.168.1.101"]
    E["Captured Wireless Traffic<br/>PCAP / CAP File"]
    F["Aircrack-ng<br/>Offline Assessment"]
    G["Wireshark<br/>Packet Analysis"]

    A --> B
    B <-->|"Passive wireless monitoring"| C
    D <-->|"Normal authorized Wi-Fi connection"| C
    B --> E
    E --> F
    E --> G

    style A fill:#dbeafe,stroke:#2563eb,color:#111827
    style B fill:#dcfce7,stroke:#16a34a,color:#111827
    style C fill:#fef3c7,stroke:#d97706,color:#111827
    style D fill:#ede9fe,stroke:#7c3aed,color:#111827
    style E fill:#cffafe,stroke:#0891b2,color:#111827
    style F fill:#fce7f3,stroke:#db2777,color:#111827
    style G fill:#e0e7ff,stroke:#4f46e5,color:#111827
```

### 3.4 Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Wireless security assessment environment |
| Aircrack-ng | Wireless security auditing |
| Airmon-ng | Monitor-mode management |
| Airodump-ng | Wireless packet capture |
| Aircrack-ng CLI | Offline WEP/WPA-PSK password assessment |
| Wireshark | Wireless packet analysis |
| iw | Wireless interface inspection |
| Wordlist | Authorized password-strength testing |

## 4. Prerequisites

Before starting, ensure that you have:

- Kali Linux installed on a physical machine or compatible virtual machine.
- A USB or built-in wireless adapter that supports monitor mode.
- Basic understanding of wireless networking.
- Basic Linux command-line knowledge.
- An authorized test wireless access point.
- An authorized test wireless client.
- Sufficient disk space for packet captures.

### 4.1 Important Wireless Security Concepts

| Term | Description |
|---|---|
| SSID | Wireless network name |
| BSSID | MAC address identifying a wireless access point or radio |
| Channel | Radio frequency channel used by the wireless network |
| RSSI / Signal | Received wireless signal strength |
| WPA | Wi-Fi Protected Access |
| WPA2 | Wireless security standard commonly using AES-CCMP |
| WPA3 | Newer wireless security standard using SAE for personal networks |
| Monitor Mode | Wireless adapter mode that captures 802.11 frames without joining a network |
| EAPOL | Extensible Authentication Protocol over LAN, used in WPA/WPA2 authentication |
| Handshake | Authentication exchange used to establish wireless session keys |

### 4.2 WEP, WPA, WPA2, and WPA3

| Security Protocol | Security Status | Assessment Notes |
|---|---|---|
| WEP | Obsolete and insecure | Should never be used |
| WPA | Legacy and insecure | Replace with modern security |
| WPA2-Personal | Still widely deployed | Security depends on configuration and passphrase strength |
| WPA2-Enterprise | Enterprise authentication | Requires appropriate RADIUS/802.1X assessment |
| WPA3-Personal | Modern security | Uses SAE and has different assessment requirements |

> [!WARNING]
> The traditional Aircrack-ng WPA/WPA2 handshake dictionary workflow does not apply directly to WPA3-SAE. Do not interpret an unsuccessful WPA2-style dictionary assessment as proof that a WPA3 network is secure or insecure.

## 5. Project Implementation

### Task 1: Install and Verify Aircrack-ng

**Objective:** Install the Aircrack-ng suite and verify that the required tools are available.

**Execution environment:** Kali Linux terminal.

#### Step 1.1: Update Kali Linux

```bash
sudo apt update
```

#### Step 1.2: Install Aircrack-ng

```bash
sudo apt install -y aircrack-ng
```

#### Step 1.3: Verify the Installation

```bash
aircrack-ng --version
```

Check the available tools:

```bash
airmon-ng
airodump-ng --help
aircrack-ng --help
```

#### Step 1.4: Install Supporting Tools

```bash
sudo apt install -y iw wireless-tools wireshark-common
```

**Expected Output:**

The terminal should display the installed Aircrack-ng version and available command options.

**Validation:**

```bash
which aircrack-ng
which airmon-ng
which airodump-ng
which wireshark
```

All installed tools should return their executable paths.

Official reference: [Kali Linux – Aircrack-ng](https://www.kali.org/tools/aircrack-ng/).

---

### Task 2: Identify the Wireless Adapter

**Objective:** Identify the wireless interface and confirm that Kali Linux recognizes the adapter.

**Execution environment:** Kali Linux terminal.

#### Step 2.1: Display Wireless Interfaces

```bash
iw dev
```

Alternative:

```bash
iwconfig
```

#### Step 2.2: Display Network Interfaces

```bash
ip link show
```

#### Step 2.3: Check Wireless Device Information

```bash
sudo airmon-ng
```

This command lists detected wireless interfaces and their chipset information where available.

**Example Interface:**

```text
wlan0
```

Your interface may have another name, such as `wlan1`, `wlp2s0`, or a USB adapter-specific name.

#### Step 2.4: Check Wireless Capabilities

```bash
iw list
```

Review the supported interface modes and verify that monitor mode is available.

**Expected Output:**

Kali Linux should identify the wireless adapter and display its supported wireless modes.

**Validation:**

```bash
iw dev
```

Confirm that your wireless interface is present.

> [!NOTE]
> If Kali Linux is running inside VirtualBox or VMware, the virtual machine may not directly access the host's internal Wi-Fi adapter. A compatible USB wireless adapter passed through to the virtual machine is often required.

---

### Task 3: Enable Monitor Mode

**Objective:** Configure the wireless adapter to capture wireless frames for an authorized assessment.

**Execution environment:** Kali Linux terminal.

#### Step 3.1: Check for Conflicting Processes

```bash
sudo airmon-ng check
```

Some network-management processes can interfere with monitor mode.

If you decide to stop conflicting processes, understand that this may temporarily interrupt your normal Wi-Fi connection.

#### Step 3.2: Enable Monitor Mode

Replace `wlan0` with your actual wireless interface:

```bash
sudo airmon-ng start wlan0
```

#### Step 3.3: Verify Monitor Mode

```bash
iw dev
```

Check the interface type. The monitor interface should report:

```text
type monitor
```

The resulting interface may be named `wlan0mon`, although interface names vary depending on the driver and system.

**Expected Output:**

The wireless adapter should operate in monitor mode.

#### Step 3.4: Stop Monitor Mode When Finished

```bash
sudo airmon-ng stop wlan0mon
```

Replace `wlan0mon` with the actual monitor interface.

If normal network connectivity was interrupted, restart the network manager:

```bash
sudo systemctl restart NetworkManager
```

**Validation:**

```bash
iw dev
```

Confirm that the interface is no longer in monitor mode.

---

### Task 4: Discover Nearby Wireless Networks

**Objective:** Identify wireless networks and inspect their SSIDs, BSSIDs, channels, and security configurations.

**Execution environment:** Kali Linux terminal.

Only inspect networks within the scope of your authorization.

#### Step 4.1: Start Wireless Discovery

```bash
sudo airodump-ng wlan0mon
```

Replace the interface name with your actual monitor-mode interface.

#### Step 4.2: Understand the Output

Airodump-ng displays wireless access points and associated client information.

Common columns include:

| Column | Description |
|---|---|
| BSSID | Access point MAC address |
| PWR | Received signal strength indicator |
| Beacons | Number of beacon frames captured |
| #Data | Number of captured data packets |
| CH | Wireless channel |
| MB | Advertised maximum data rate |
| ENC | Encryption type |
| CIPHER | Encryption cipher |
| AUTH | Authentication method |
| ESSID | Wireless network name |

#### Step 4.3: Identify Your Test Access Point

Record the following information for your own test network:

- SSID.
- BSSID.
- Wireless channel.
- Encryption type.
- Authentication method.

**Expected Output:**

Airodump-ng should display nearby wireless networks that your adapter can receive.

**Validation:**

Confirm that your authorized test access point appears in the discovery output.

> [!IMPORTANT]
> Network discovery is not permission to capture or analyze other people's private wireless traffic. Restrict the subsequent capture to your authorized test access point.

---

### Task 5: Capture Wireless Traffic Passively

**Objective:** Capture wireless frames from your own test access point without disconnecting clients.

Passive capture allows you to observe authentication activity when an authorized test client naturally connects or reconnects to the test access point.

**Execution environment:** Kali Linux terminal.

#### Step 5.1: Select Your Test Access Point

Identify the following values from Task 4:

```text
BSSID: <YOUR_TEST_AP_BSSID>
Channel: <YOUR_TEST_AP_CHANNEL>
Interface: wlan0mon
```

#### Step 5.2: Start a Restricted Capture

```bash
sudo airodump-ng \
  --bssid <YOUR_TEST_AP_BSSID> \
  -c <YOUR_TEST_AP_CHANNEL> \
  -w wifi_audit \
  wlan0mon
```

Replace the placeholders with your own access point's details.

**Command explanation:**

| Option | Description |
|---|---|
| `--bssid` | Limits capture to the specified access point |
| `-c` | Selects the wireless channel |
| `-w` | Specifies the output filename prefix |
| `wlan0mon` | Monitor-mode interface |

#### Step 5.3: Wait for Normal Authentication Activity

Keep the capture running while your authorized test client connects or reconnects normally.

Do not force another person's client to disconnect.

#### Step 5.4: Stop the Capture

Press:

```text
Ctrl + C
```

The captured files may include:

```text
wifi_audit-01.cap
wifi_audit-01.csv
wifi_audit-01.kismet.csv
wifi_audit-01.kismet.netxml
```

The exact files depend on the capture options and Aircrack-ng version.

#### Step 5.5: Verify the Capture

```bash
ls -lh wifi_audit*
```

**Expected Output:**

The capture files should be saved in the current working directory.

**Validation:**

Confirm that the `.cap` file exists and has a non-zero size.

> [!NOTE]
> A capture file does not automatically contain a complete WPA/WPA2 handshake. A normal authentication exchange must occur while the adapter is listening on the correct channel.

---

### Task 6: Verify WPA/WPA2 Handshake Capture

**Objective:** Determine whether the authorized capture contains the required authentication exchange.

A WPA/WPA2 four-way handshake is part of the authentication and key-establishment process between a wireless client and an access point.

#### Step 6.1: Review the Capture in Airodump-ng

During capture, Airodump-ng may display a handshake notification associated with your test access point.

The presence of this notification indicates that the capture contains handshake information recognized by the tool.

#### Step 6.2: Inspect the Capture Using Wireshark

Open the capture:

```bash
wireshark wifi_audit-01.cap
```

Apply this display filter:

```text
eapol
```

This filters for EAPOL packets.

#### Step 6.3: Review the Authentication Exchange

Examine the available EAPOL packets and identify whether the capture includes the relevant authentication exchange.

**Expected Output:**

Wireshark should display EAPOL frames if they were captured.

**Validation:**

Confirm that the capture contains sufficient handshake information for the intended authorized offline assessment.

> [!NOTE]
> EAPOL frames alone do not necessarily prove that a complete, usable handshake was captured. Packet completeness, message relationships, and the target security configuration matter.

---

### Task 7: Perform an Offline Password-Strength Assessment

**Objective:** Assess the strength of a test WPA/WPA2-Personal passphrase using an authorized capture and a controlled wordlist.

This exercise evaluates whether a weak test passphrase can be recovered through an offline dictionary assessment.

It does not involve attempting access to a third-party wireless network.

#### Step 7.1: Prepare the Kali Linux Wordlist

Kali Linux commonly provides the RockYou wordlist in compressed form.

Check whether it exists:

```bash
ls -lh /usr/share/wordlists/
```

If `rockyou.txt.gz` is available, extract it:

```bash
sudo gzip -dk /usr/share/wordlists/rockyou.txt.gz
```

If the file is already extracted, do not run the extraction command again.

#### Step 7.2: Create a Small Controlled Test Wordlist

For a reproducible lab, create a wordlist containing a disposable test passphrase.

```bash
cat > test-wordlist.txt <<'EOF'
Password123!
Welcome123!
KaliLab2026!
SecureLab2026!
EOF
```

Use a test access point whose passphrase is deliberately selected from this list.

Do not include real organizational or personal passwords in a testing wordlist.

#### Step 7.3: Assess the Authorized Capture

For your own WPA/WPA2-Personal test access point:

```bash
sudo aircrack-ng \
  -w test-wordlist.txt \
  wifi_audit-01.cap
```

The command evaluates candidate passphrases against the captured authentication material.

#### Step 7.4: Understand the Result

**Possible outcomes:**

| Result | Meaning |
|---|---|
| Key successfully recovered | A candidate in the wordlist matched the captured authentication material |
| No valid key found | No candidate in the supplied wordlist matched |
| Handshake missing or invalid | The capture may not contain sufficient authentication data |
| Unsupported security configuration | The capture or protocol may not be compatible with this assessment method |

**Expected Output:**

If the test access point uses a weak passphrase included in the wordlist and the capture contains suitable authentication data, Aircrack-ng may recover the test key.

**Validation:**

Compare the result with the known test passphrase configured on your own access point.

> [!IMPORTANT]
> Failure to recover a password does not prove that the network is secure. It only means that the supplied candidates did not produce a match under the tested conditions.

#### Step 7.5: Understand Why Password Strength Matters

Offline dictionary assessments work by testing candidate passphrases against captured authentication material.

Weak or commonly used passwords are more susceptible to guessing.

A strong wireless passphrase should be:

- Long.
- Unique.
- Difficult to guess.
- Not based on common dictionary words or personal information.
- Different from administrative passwords used elsewhere.

---

### Task 8: Analyze Captured Packets Using Wireshark

**Objective:** Examine the captured wireless traffic and understand the authentication exchange.

**Execution environment:** Kali Linux terminal and Wireshark.

#### Step 8.1: Open the Capture File

```bash
wireshark wifi_audit-01.cap
```

#### Step 8.2: Apply Useful Display Filters

Display EAPOL frames:

```text
eapol
```

Display beacon frames:

```text
wlan.fc.type_subtype == 0x0008
```

Display authentication frames:

```text
wlan.fc.type_subtype == 0x000b
```

Display association requests:

```text
wlan.fc.type_subtype == 0x0000
```

Display association responses:

```text
wlan.fc.type_subtype == 0x0001
```

#### Step 8.3: Examine EAPOL Packets

Select an EAPOL packet and inspect:

- Source and destination MAC addresses.
- EAPOL packet type.
- Key information.
- Replay counter.
- Packet timestamps.

#### Step 8.4: Understand Captured Traffic

Wireshark allows analysts to understand the authentication exchange and identify which wireless frames were captured.

**Expected Output:**

The capture should display the wireless frames available in the recording, including EAPOL frames when authentication activity was captured.

**Validation:**

Confirm that the captured traffic corresponds to your authorized test access point and test client.

> [!CAUTION]
> Packet captures may contain device identifiers and private network information. Store them securely, limit access, and remove or anonymize sensitive information before publishing the project.

---

## 6. Wireless Security Assessment and Findings

The purpose of the assessment is to identify weaknesses and recommend improvements.

### 6.1 Security Assessment Checklist

| Assessment Area | What to Examine | Recommended Action |
|---|---|---|
| Encryption | WEP, WPA, WPA2, or WPA3 | Use WPA3 where supported or properly configured WPA2-AES |
| Authentication | Personal or Enterprise | Use an appropriate authentication design |
| Passphrase | Length and predictability | Use a long, unique passphrase |
| WPS | Whether WPS is enabled | Disable WPS where not required |
| Firmware | Access point firmware version | Apply security updates |
| Guest Network | Guest network isolation | Separate guest and internal networks |
| Management Interface | Router administration exposure | Restrict administrative access |
| Protected Management Frames | PMF configuration | Enable required or capable PMF as appropriate |

### 6.2 Understanding Deauthentication Attacks

Deauthentication attacks send wireless management frames that can cause clients to disconnect from an access point.

They have historically been used in wireless security assessments to trigger client reconnections and observe authentication handshakes.

However, sending deauthentication frames can disrupt legitimate users and may violate applicable laws or organizational policies.

This project deliberately uses passive capture instead.

### 6.3 Protected Management Frames (PMF)

Protected Management Frames, standardized through IEEE 802.11w and incorporated into modern Wi-Fi security configurations, help protect certain management frames against spoofing and tampering.

PMF is an important security control when assessing wireless networks.

### 6.4 WEP Security

WEP is an obsolete wireless security protocol with well-known cryptographic weaknesses.

It should not be used for modern wireless deployments.

If a legacy WEP network is identified during an authorized assessment, document it as a critical configuration weakness and recommend migration rather than deploying it in a production environment.

## 7. Troubleshooting

### Problem 1: Wireless Adapter Is Not Detected

Check wireless interfaces:

```bash
iw dev
```

Check available USB devices:

```bash
lsusb
```

Check kernel messages:

```bash
sudo dmesg | tail -n 50
```

**Possible causes:**

- Missing driver.
- Unsupported chipset.
- USB passthrough not configured.
- Hardware disabled.
- Kernel compatibility issue.

### Problem 2: Monitor Mode Cannot Be Enabled

Check the adapter:

```bash
sudo airmon-ng
```

Check for conflicting processes:

```bash
sudo airmon-ng check
```

Verify supported modes:

```bash
iw list
```

**Possible causes:**

- Unsupported wireless chipset.
- Driver limitations.
- Network-manager conflicts.
- Virtual-machine hardware limitations.

### Problem 3: No Wireless Networks Are Detected

Check the monitor interface:

```bash
iw dev
```

Verify the interface is active:

```bash
ip link show
```

Check that the adapter supports the frequency band used by the test access point.

**Possible causes:**

- Incorrect interface selection.
- Incorrect channel or frequency band.
- Weak wireless signal.
- Unsupported adapter capabilities.

### Problem 4: No Handshake Is Captured

Check that:

- The correct BSSID is selected.
- The adapter is listening on the correct channel.
- The authorized test client connects or reconnects during capture.
- The capture file contains EAPOL frames.
- The adapter supports the required frequency band.

A passive capture may require waiting for a normal authentication event.

### Problem 5: Aircrack-ng Cannot Find a Valid Key

Check that:

- The capture belongs to your test access point.
- The capture contains suitable authentication data.
- The test network uses a compatible WPA/WPA2-Personal configuration.
- The test passphrase is included in the wordlist.
- The wordlist path is correct.

Remember that an unsuccessful dictionary assessment is not proof of strong security.

### Problem 6: Wireshark Does Not Display EAPOL Packets

Apply the display filter:

```text
eapol
```

If no packets are displayed, the capture may not contain EAPOL traffic.

Check the capture file:

```bash
file wifi_audit-01.cap
```

Review the capture process and confirm that the test client authenticated while the adapter was monitoring the correct channel.

---

## 8. Wireless Network Security Best Practices

To strengthen wireless network security, follow these recommendations:

1. **Use WPA3:** Prefer WPA3-Personal where supported.
2. **Use WPA2-AES:** If WPA3 is unavailable, use WPA2 with AES-CCMP rather than legacy TKIP.
3. **Use Strong Passphrases:** Choose long and unique wireless passwords.
4. **Disable WEP:** Never use WEP encryption.
5. **Disable WPS:** Disable Wi-Fi Protected Setup where it is not required.
6. **Enable PMF:** Use Protected Management Frames according to the capabilities of the access point and clients.
7. **Update Firmware:** Keep router and access point firmware current.
8. **Secure Administration:** Change default administrative credentials and restrict management access.
9. **Segment Guest Networks:** Isolate guest devices from internal systems.
10. **Monitor Wireless Activity:** Review access point logs and investigate unexpected authentication attempts.
11. **Use Enterprise Authentication:** Consider WPA2/WPA3-Enterprise with 802.1X and RADIUS for enterprise deployments.
12. **Review Connected Devices:** Periodically audit authorized wireless clients.

> [!TIP]
> Hiding an SSID or enabling MAC address filtering should not be treated as a replacement for strong encryption and authentication. These controls do not provide meaningful protection against a determined attacker.

## 9. Cleanup and Restore Wireless Connectivity

After completing the lab, stop monitor mode:

```bash
sudo airmon-ng stop wlan0mon
```

Replace the interface name with your actual monitor interface.

Restart NetworkManager if necessary:

```bash
sudo systemctl restart NetworkManager
```

Check the wireless interface:

```bash
iw dev
```

Check network connectivity:

```bash
ip addr
```

Remove temporary files only after confirming that you no longer need the captured evidence:

```bash
rm -f wifi_audit-01.cap
rm -f wifi_audit-01.csv
rm -f wifi_audit-01.kismet.csv
rm -f wifi_audit-01.kismet.netxml
rm -f test-wordlist.txt
```

> [!WARNING]
> Preserve required lab evidence before deleting capture files. Wireless captures may contain sensitive identifiers and traffic information.

## 10. Learning Outcomes

After completing this project, you should understand:

- Wireless networking fundamentals.
- The role of SSID, BSSID, and channels.
- The purpose of monitor mode.
- How to discover wireless networks using Airodump-ng.
- How passive packet capture works.
- How WPA/WPA2 authentication handshakes are represented in packet captures.
- How to perform an authorized offline password-strength assessment.
- How to analyze EAPOL frames using Wireshark.
- Why WEP is insecure and should be retired.
- How WPA3, strong passphrases, and PMF improve wireless security.
- How to document wireless security findings and recommend remediation.

## 11. Technical Corrections and Implementation Notes

The following corrections improve the accuracy and safety of the original project:

| Original Item | Technical Correction |
|---|---|
| `iwconfig` for interface discovery | `iw dev` and `ip link show` are preferred modern commands; `iwconfig` is a legacy alternative. |
| `wlan0mon` as a guaranteed interface name | The monitor interface name depends on the adapter, driver, and Aircrack-ng version. |
| `airodump-ng` network discovery | Use the correct monitor-mode interface and restrict subsequent captures to the authorized test access point. |
| Deauthentication to force a handshake | Passive capture is used in this project to avoid disrupting wireless clients. |
| `aircrack-ng -w` against a capture | This is an offline dictionary assessment, not a guarantee that a key can be recovered. |
| `rockyou.txt` availability | Kali commonly distributes the wordlist compressed as `rockyou.txt.gz`; it may need extraction. |
| WEP/WPA/WPA2/WPA3 treated alike | Their security mechanisms and assessment methods differ. Traditional WPA/WPA2-Personal handshake dictionary testing does not directly apply to WPA3-SAE. |
| Wireshark handshake analysis | EAPOL packets are useful indicators, but their presence alone does not prove a complete, usable handshake. |
| Wi-Fi adapter compatibility | Monitor-mode support depends on the chipset, driver, kernel, and frequency band. |

## 12. Additional Resources and Official Documentation

### Aircrack-ng

- [Aircrack-ng Official Website](https://www.aircrack-ng.org/)
- [Aircrack-ng Documentation](https://aircrack-ng.com/documentation.html)
- [Airmon-ng Documentation](https://aircrack-ng.com/doku.php?id=airmon-ng)
- [Airodump-ng Documentation](https://aircrack-ng.com/doku.php?id=airodump-ng)
- [Aircrack-ng WPA/WPA2 Documentation](https://aircrack-ng.com/doku.php?id=cracking_wpa)

### Kali Linux

- [Kali Linux Documentation](https://www.kali.org/docs/)
- [Kali Linux Aircrack-ng Package](https://www.kali.org/tools/aircrack-ng/)

### Wireshark

- [Wireshark Official Website](https://www.wireshark.org/)
- [Wireshark User Guide](https://www.wireshark.org/docs/wsug_html_chunked/)
- [Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/)

### Wireless Security

- [Wi-Fi Alliance](https://www.wi-fi.org/)
- [NIST Computer Security Resource Center](https://csrc.nist.gov/)
- [NIST SP 800-153: Guidelines for Securing Wireless Local Area Networks](https://csrc.nist.gov/pubs/sp/800/153/final)

## 13. Project Summary

This project demonstrates how to assess wireless network security using Aircrack-ng on Kali Linux.

The exercises introduce wireless adapter configuration, monitor mode, network discovery, passive packet capture, WPA/WPA2 authentication analysis, offline password-strength assessment, and Wireshark packet inspection.

The project also highlights the importance of modern wireless encryption, strong passphrases, protected management frames, and secure access point configurations.

**Key takeaway:** Wireless security assessment is not simply about attempting to recover a Wi-Fi password. It is about understanding wireless protocols, identifying weaknesses, evaluating security controls, and recommending practical improvements.

---

**Disclaimer:** This project is intended exclusively for authorized wireless security assessments, personal lab environments, and cybersecurity education. Obtain permission before testing any wireless network. Unauthorized interception, credential attacks, and disruption of wireless communications may violate applicable laws and policies.

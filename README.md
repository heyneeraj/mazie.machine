# Maize — Penetration Testing Write-up

Walkthrough of the **Maize** (Maze) lab machine from the Offenso Hackers Academy practice environment, covering network discovery through to initial access.

> **Disclaimer:** This write-up documents testing against an intentionally vulnerable lab VM that I was authorised to attack. Do not use these techniques against systems you do not own or have explicit permission to test.

| | |
|---|---|
| **Target** | `10.0.2.21` |
| **Attacker OS** | Kali Linux |
| **Result** | Initial access as `mike` via SSH |
| **Tools** | arp-scan, Nmap, enum4linux, smbclient, ssh |

## Attack chain

1. [Host discovery](#1-host-discovery)
2. [Port scanning](#2-port-scanning)
3. [SMB enumeration](#3-smb-enumeration)
4. [Anonymous share access](#4-anonymous-share-access)
5. [Credential discovery](#5-credential-discovery)
6. [Initial access via SSH](#6-initial-access-via-ssh)
7. [Findings & remediation](#findings--remediation)

## 1. Host discovery

Use ARP scanning to find every device on the local network.

```bash
arp-scan -l
```

![arp-scan output](images/01-arp-scan.png)

The target machine is **10.0.2.21**.

## 2. Port scanning

Service scan with Nmap (Network Mapper):

![nmap output](images/02-nmap.png)

| Port | State | Service |
|------|-------|---------|
| 22/tcp | open | ssh |
| 139/tcp | open | netbios-ssn |
| 445/tcp | open | microsoft-ds |
| 3306/tcp | open | mysql |
| 8080/tcp | open | http-proxy |
| 8081/tcp | open | blackice-icecap |
| 8082/tcp | open | blackice-alerts |
| 12345/tcp | open | netbus |

Two SMB ports are open (**139** and **445**), so SMB is the first thing to enumerate.

## 3. SMB enumeration

```bash
enum4linux 10.0.2.21
```

Enumeration returned 11 local users: `ray`, `chris`, `david`, `john`, `jessica`, `mike`, `jane`, `sarah`, `emily`, `code`, `alex`.

![enum4linux users](images/03-enum4linux.png)

## 4. Anonymous share access

With SMB exposed, connect to the `anonymous` share with a null session (`-N`, no password):

```bash
smbclient //10.0.2.21/anonymous -N
```

![smbclient session](images/04-smbclient.png)

The share contains a single file, `internal_memo.txt`, which can be downloaded with `get`.

## 5. Credential discovery

```bash
cat internal_memo.txt
```

![internal_memo.txt contents](images/05-memo.png)

The memo leaks a default credential:

```
mike:mikey@247
```

## 6. Initial access via SSH

Since SSH (port 22) is open and `mike` is one of the enumerated users, try the leaked credential:

```bash
ssh mike@10.0.2.21
# password: mikey@247
```

![SSH session as mike](images/06-ssh.png)

**Initial access obtained** as `mike` on host `code`. The home directory listing matches the users found during enumeration.

## Findings & remediation

| # | Finding | Impact | Recommendation |
|---|---------|--------|----------------|
| 1 | SMB share allows anonymous (null session) access | Unauthenticated file disclosure | Disable guest/anonymous access; restrict share permissions |
| 2 | SMB/RPC allows user enumeration | Valid usernames exposed to attackers | Restrict anonymous RPC/SAMR enumeration |
| 3 | Plaintext credentials in `internal_memo.txt` | Direct account compromise | Never store credentials in files; rotate the exposed password |
| 4 | Default/weak password reused for SSH | Remote shell access | Enforce strong unique passwords, key-based SSH auth, MFA |
| 5 | Unnecessary services exposed (MySQL, 8080-8082, 12345) | Larger attack surface | Firewall or disable unused services |

## Repository layout

```
maize-writeup/
├── README.md          # the write-up
├── images/            # screenshots
└── original/          # source .docx report
```

## Author

**Neeraj Rajeev** — Cybersecurity Researcher
[Website](https://neerajrajeev.in) · [GitHub](https://github.com/heyneeraj) · [LinkedIn](https://linkedin.com/in/neerajrajeev)

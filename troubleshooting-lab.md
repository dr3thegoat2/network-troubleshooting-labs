# Network Troubleshooting Lab 01: Connectivity and DNS

## 1. Project Overview

**Lab:** 01 – Connectivity and DNS Troubleshooting  
**Environment:** Windows / PowerShell  
**Scenario:** Help Desk Ticket #1042  
**Tools:** PowerShell, ping, nslookup, Resolve-DnsName, Test-NetConnection

### Objective

Investigate a simulated employee connectivity issue where the employee reports being connected to Wi-Fi but experiencing problems accessing websites.

The objective was to determine whether the issue involved general network connectivity, DNS resolution, or another network-related problem.

---

## 2. Help Desk Scenario

**Ticket #1042**

An employee reports:

"My computer is connected to Wi-Fi, but I am having trouble accessing websites. Everything was working yesterday."

As the support technician, I performed a series of network diagnostic tests to identify potential connectivity and DNS issues.

---

## 3. Initial Network Connectivity Test

### Test 1: Ping Google Public DNS

**Command:**
```powershell
ping 8.8.8.8
```

**Results:**
- Packets sent: 4
- Packets received: 4
- Packet loss: 0%
- Average response time: 13 ms

**Analysis:**

The computer successfully communicated with Google's public DNS IP address.

This confirmed IPv4 connectivity to the tested destination at the time of testing.

However, successful IP connectivity does not guarantee that DNS resolution is working.

---

## 4. DNS Resolution Testing

### Test 2: Default DNS Lookup

**Command:**
```powershell
nslookup google.com
```

**Observed results:**
- DNS request timed out after 2 seconds.
- Configured DNS server: 192.168.132.40
- Google.com eventually resolved to IPv4 and IPv6 addresses.

**Analysis:**

The DNS lookup produced a timeout warning before returning a successful answer.

This suggested a possible DNS response delay or retry behavior.

The server name displayed as "Unknown" was not considered proof of DNS server failure.

### Test 3: Compare Configured DNS with Google Public DNS

**Primary DNS:**
```powershell
nslookup google.com 192.168.132.40
```

**Secondary DNS:**
```powershell
nslookup google.com 192.168.132.41
```

**Google Public DNS:**
```powershell
nslookup google.com 8.8.8.8
```

**Results:**

- Both configured DNS servers produced timeout warnings followed by successful answers.
- Google Public DNS returned DNS records without a reported timeout.

**Analysis:**

The timeout behavior was observed with both configured DNS servers.

Google Public DNS provided a useful comparison and returned results without the same reported warning.

This did not establish that the configured DNS servers were failing.

---

## 5. HTTPS Connectivity Validation

### Test 4: Test TCP Port 443

**Command:**
```powershell
Test-NetConnection google.com -Port 443
```

**Result:**
```text
ComputerName     : google.com
RemotePort       : 443
InterfaceAlias   : Wi-Fi
TcpTestSucceeded : True
```

**Analysis:**

The hostname successfully resolved, and the computer established a TCP connection to Google's HTTPS service on port 443.

This demonstrated that basic HTTPS connectivity to the tested destination was working at that time.

---

## 6. Network Configuration Analysis

### Test 5: Inspect Network Configuration

**Commands:**
```powershell
Get-NetIPConfiguration -InterfaceAlias "Wi-Fi" | Format-List *
```

```powershell
(Get-NetIPConfiguration -InterfaceAlias "Wi-Fi").IPv4DefaultGateway.NextHop
```

```powershell
(Get-DnsClientServerAddress -InterfaceAlias "Wi-Fi" -AddressFamily IPv4).ServerAddresses
```

**Original configuration observed:**

| Network setting | Value |
|---|---|
| IPv4 address | 192.168.142.55 |
| Default gateway | 192.168.142.1 |
| Primary DNS | 192.168.132.40 |
| Secondary DNS | 192.168.132.41 |

**Analysis:**

The default gateway and DNS servers used different IP addresses.

The computer was configured to use two separate DNS server addresses.

---

## 7. DNS Record Type Analysis

### Test 6: A and AAAA Records

**A record – IPv4:**
```powershell
nslookup -type=A google.com 192.168.132.40
```

**AAAA record – IPv6:**
```powershell
nslookup -type=AAAA google.com 192.168.132.40
```

The same tests were performed against the secondary DNS server.

**Results:**

- A record queries produced IPv4 addresses.
- AAAA record queries produced IPv6 addresses.
- Both query types showed timeout warnings followed by successful answers.
- Similar behavior was observed against both configured DNS servers.

**Analysis:**

The observed timeout behavior was not limited to one DNS record type.

---

## 8. DNS Response Time Comparison

### Test 7: Measure DNS Response Times

**Command:**
```powershell
$servers = @("192.168.132.40", "192.168.132.41", "8.8.8.8")

foreach ($server in $servers) {
    Write-Host "`nTesting DNS Server: $server"

    1..10 | ForEach-Object {
        $time = Measure-Command {
            Resolve-DnsName google.com -Server $server -Type A -DnsOnly -ErrorAction Stop | Out-Null
        }

        [PSCustomObject]@{
            Server = $server
            Test = $_
            ResponseTimeMs = [math]::Round($time.TotalMilliseconds, 2)
            Status = "Success"
        }
    }
}
```

**Results:**

| DNS server | Average response time |
|---|---:|
| Primary DNS (192.168.132.40) | 20.84 ms |
| Secondary DNS (192.168.132.41) | 17.80 ms |
| Google DNS (8.8.8.8) | 21.24 ms |

**Total successful tests:** 30 out of 30.

**Analysis:**

All three DNS servers successfully completed the ten-query tests.

The internal secondary DNS server had the lowest average response time in this test.

These results did not demonstrate a consistent DNS performance failure.

Repeated queries for the same domain may benefit from caching, so these measurements should not be treated as a complete assessment of DNS performance.

---

## 9. Multiple Domain Testing

### Test 8: Test Different Domains

**Commands:**
```powershell
nslookup microsoft.com 192.168.132.40
```

```powershell
nslookup cloudflare.com 192.168.132.40
```

```powershell
nslookup github.com 192.168.132.40
```

**Results:**

All three domains produced timeout warnings followed by successful DNS answers.

**Analysis:**

The observed behavior was reproducible across multiple unrelated domains.

This suggested the behavior was not isolated to Google's domain.

---

## 10. Findings and Preliminary Diagnosis

### Confirmed Findings

1. The computer successfully communicated with Google's public IP address.
2. The ping test reported zero packet loss.
3. HTTPS connectivity to Google on TCP port 443 succeeded.
4. Both originally configured DNS servers eventually returned DNS records.
5. A and AAAA queries both produced timeout warnings followed by successful answers.
6. Multiple unrelated domains exhibited similar behavior.
7. All 30 Resolve-DnsName performance tests completed successfully.
8. Average DNS response times ranged from approximately 17.80 ms to 21.24 ms.

### Preliminary Diagnosis

The investigation identified a repeatable discrepancy between nslookup timeout warnings and successful DNS resolution using Resolve-DnsName.

The available evidence does not establish that either configured DNS server was failing.

Further investigation would be necessary to determine whether the behavior relates to DNS query handling, response retries, network infrastructure, or another factor.

---

## 11. Network Configuration Change Observed

During a later check, the network configuration was different from the original configuration.

**Later observed values:**

| Network setting | Value |
|---|---|
| IPv4 address | 10.130.245.34 |
| Primary DNS | 9.9.9.9 |
| Secondary DNS | 1.1.1.2 |

The later output did not include the actual default gateway value.

The reason for this configuration change was not established.

The original DNS investigation and the later network configuration were documented separately to preserve the accuracy of the test results.

---

## 12. Recommended Next Steps

If this were a real help desk ticket, I would:

1. Confirm whether the employee still experiences website access problems.
2. Investigate why nslookup reports repeated timeout warnings.
3. Review DNS server logs and response behavior if server access is available.
4. Check for DNS-related firewall, filtering, or network path issues.
5. Escalate the findings to the network administrator if the behavior continues.
6. Perform additional tests using different domains and uncached queries.

No DNS configuration changes were made as part of the documented initial investigation.

---

## 13. Skills Demonstrated

- Windows PowerShell troubleshooting
- IPv4 connectivity testing
- DNS resolution troubleshooting
- A and AAAA record analysis
- Primary and secondary DNS comparison
- TCP port connectivity testing
- DNS response time measurement
- Network configuration inspection
- Technical documentation
- Evidence-based troubleshooting

## 14. Conclusion

This lab demonstrated a structured approach to investigating a simulated network connectivity issue.

Rather than immediately changing DNS settings, I used multiple diagnostic commands to distinguish successful network connectivity from unusual DNS timeout behavior.

The investigation demonstrated the importance of collecting evidence, comparing results, and avoiding unsupported conclusions when troubleshooting network infrastructure.

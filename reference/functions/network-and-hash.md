---
description: "Test and transform IP addresses and compute hashes and entropy in StrikeQL expressions."
tags: [StrikeQL, Functions, Network, Security]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Network and hash functions

These functions work on IP addresses given as text or typed `ip` values, and on the UTF-8 bytes of any value.

## Reference

| Signature | Returns | Description | Example |
| --- | --- | --- | --- |
| `cidrmatch(cidr: string, ip: ip\|string)` | bool | True when the address is inside the IPv4 or IPv6 block. Mismatched families and invalid input give false. | `cidrmatch("10.0.0.0/8", src_endpoint.ip)` |
| `is_internal_ip(ip: ip\|string)` | bool | True for IPv4 private (RFC 1918), loopback and link-local addresses, and IPv6 loopback, unique-local (`fc00::/7`) and link-local (`fe80::/10`) addresses | `is_internal_ip(dst_endpoint.ip)` |
| `isvalidip(ip: ip\|string)` | bool | True for a valid IPv4 or IPv6 address | `isvalidip(src_endpoint.ip)` |
| `isipv6(ip: ip\|string)` | bool | True for a valid IPv6 address | `isipv6(src_endpoint.ip)` |
| `ipv4_to_int(ip: ip\|string)` | int | The IPv4 address as an unsigned 32-bit integer; other input gives null | `ipv4_to_int(src_endpoint.ip)` |
| `mask_ip(ip: ip\|string, bits: int)` | string | The network address of `ip/bits`, for IPv4 (0 to 32) or IPv6 (0 to 128) | `mask_ip(src_endpoint.ip, 24)` |
| `sha256(value: any)` | string | SHA-256 hex digest of the text | `sha256(process.cmd_line)` |
| `sha1(value: any)` | string | SHA-1 hex digest | `sha1(process.cmd_line)` |
| `sha512(value: any)` | string | SHA-512 hex digest | `sha512(process.cmd_line)` |
| `md5(value: any)` | string | MD5 hex digest, for matching legacy indicator feeds only | `md5(process.cmd_line)` |
| `entropy(value: any)` | float | Shannon entropy of the bytes, in bits per byte (0 to 8) | `entropy(dns.question.name)` |

{% hint style="danger" %}
MD5 and SHA-1 are broken as security controls. Use them only to match indicators that a feed publishes in those formats.
{% endhint %}

## Examples

{% code title="Cisco ASA firewall Data View | outbound connections per internal /24" %}
```strikeql
asa.message_id IN (302013, 302015)
| where is_internal_ip(src_endpoint.ip) AND NOT is_internal_ip(dst_endpoint.ip)
| eval source_subnet = mask_ip(src_endpoint.ip, 24)
| stats dc(dst_endpoint.ip) AS destinations, count AS connections by source_subnet
| sort -destinations
```
{% endcode %}

{% code title="Windows Data View | high-entropy DNS names" %}
```strikeql
winlog.channel = "Microsoft-Windows-DNS-Client/Operational"
| eval name_entropy = entropy(dns.question.name)
| where name_entropy > 4
| stats count, dc(device.hostname) AS hosts by dns.question.name, name_entropy
| sort -name_entropy
```
{% endcode %}

{% code title="Linux SSH authentication Data View | SSH logins from outside 10.0.0.0/8" %}
```strikeql
ssh.event = "accepted"
| where NOT cidrmatch("10.0.0.0/8", src_endpoint.ip)
| stats count by actor.user.name, src_endpoint.ip
```
{% endcode %}

## Related

* [iplocation](../commands/iplocation.md)
* [Operators](../syntax/operators.md)
* [String functions](string.md)

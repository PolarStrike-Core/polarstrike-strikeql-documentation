---
description: "Test and shape IP addresses, and hash and measure values, in StrikeQL with cidrmatch, is_internal_ip, mask_ip, sha256, entropy and more."
tags: [StrikeQL, Functions, Network, Hash]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Network and hash functions

The network functions work on IP addresses, given as text or as `ip` values. The hash functions and `entropy` work on the UTF-8 bytes of any value.

## Reference

| Signature | Returns | What it does | Example |
| --- | --- | --- | --- |
| `cidrmatch(cidr: string, ip: ip\|string)` | bool | True when the address is inside the IPv4 or IPv6 range. An IPv4 address and an IPv6 range, or the other way round, give false. Invalid input gives false. | `cidrmatch("10.0.0.0/8", address)` |
| `is_internal_ip(ip: ip\|string)` | bool | True for private IPv4 addresses (RFC 1918), loopback and link-local addresses, and for IPv6 loopback, unique local (`fc00::/7`) and link-local (`fe80::/10`) addresses | `is_internal_ip(address)` |
| `isvalidip(ip: ip\|string)` | bool | True for a valid IPv4 or IPv6 address | `isvalidip(address)` |
| `isipv6(ip: ip\|string)` | bool | True for a valid IPv6 address | `isipv6(address)` |
| `ipv4_to_int(ip: ip\|string)` | int | The IPv4 address as a whole number from 0 to 4,294,967,295. Other input gives null. | `ipv4_to_int(address)` |
| `mask_ip(ip: ip\|string, bits: int)` | string | The network address of `ip/bits`: 0 to 32 bits for IPv4, 0 to 128 for IPv6 | `mask_ip(address, 24)` |
| `sha256(value: any)` | string | The SHA-256 hash of the text, in hexadecimal | `sha256(winlog.event_data.ScriptBlockText)` |
| `sha1(value: any)` | string | The SHA-1 hash, in hexadecimal | `sha1(winlog.event_data.ScriptBlockText)` |
| `sha512(value: any)` | string | The SHA-512 hash, in hexadecimal | `sha512(winlog.event_data.ScriptBlockText)` |
| `md5(value: any)` | string | The MD5 hash, in hexadecimal. Use it only to match old indicator lists. | `md5(winlog.event_data.ScriptBlockText)` |
| `entropy(value: any)` | float | How random the bytes are (Shannon entropy), from 0 to 8 bits per byte | `entropy(winlog.event_data.ScriptBlockText)` |

{% hint style="danger" %}
MD5 and SHA-1 are broken as security controls. Use them only to match indicators that a list gives in those formats.
{% endhint %}

## Examples

{% code title="Any Data View | test addresses against ranges" %}
```strikeql
*
| makeresults
| eval address = mvappend("10.20.30.40", "192.0.2.15", "fe80::1")
| mvexpand address
| eval internal = is_internal_ip(address), in_ten = cidrmatch("10.0.0.0/8", address), ipv6 = isipv6(address), network = mask_ip(address, 24)
| fields address, internal, in_ten, ipv6, network
```
{% endcode %}

{% code title="Windows Data View | the same script block run on several hosts" %}
```strikeql
winlog.channel = "Microsoft-Windows-PowerShell/Operational" AND winlog.event_id = 4104
| eval block_hash = sha256(winlog.event_data.ScriptBlockText)
| stats count, dc(device.hostname) AS hosts, first(winlog.event_data.ScriptBlockText) AS script by block_hash
| sort -count
| head 10
```
{% endcode %}

{% code title="Windows Data View | the script blocks that look most random" %}
```strikeql
winlog.channel = "Microsoft-Windows-PowerShell/Operational" AND winlog.event_id = 4104
| eval block_entropy = round(entropy(winlog.event_data.ScriptBlockText), 2)
| sort -block_entropy
| fields @timestamp, device.hostname, block_entropy, winlog.event_data.ScriptBlockText
| head 10
```
{% endcode %}

## Next steps

* [iplocation](../commands/iplocation.md)
* [Operators](../syntax/operators.md)
* [String functions](string.md)

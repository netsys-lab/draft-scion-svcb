---
title: "Publishing SCION Addresses in DNS Service Binding (SVCB) and HTTPS Records"
abbrev: "SCION SvcParamKey"
category: info
docname: draft-john-scion-svcb-latest
submissiontype: independent
number:
date:
v: 3
keyword:
  - SVCB
  - HTTPS RR
  - SCION
  - path-aware networking
venue:
  github: "netsys-lab/draft-scion-svcb"
author:
  - fullname: Tony John
    initials: T.
    surname: John
    organization: OVGU Magdeburg
    email: tony.john@ovgu.de
  - fullname: Jelte van Bommel
    initials: J.
    surname: van Bommel
    organization: ETH Zurich
    email: jelte.vanbommel@inf.ethz.ch
  - fullname: Tilmann Zäschke
    asciiFullname: Tilmann Zaeschke
    initials: T.
    surname: Zäschke
    asciiSurname: Zaeschke
    organization: ETH Zurich
    email: tilmann.zaeschke@inf.ethz.ch
  - fullname: Lars-Christian Schulz
    initials: L.
    surname: Schulz
    organization: OVGU Magdeburg
    email: lschulz@ovgu.de
  - fullname: Nicola Rustignoli
    initials: N.
    surname: Rustignoli
    organization: SCION Association
    email: nic@scion.org

normative:
  RFC3986:
  RFC4291:
  RFC5234:
  RFC5952:
  RFC9460:
  I-D.dekater-scion-dataplane:
  I-D.dekater-scion-controlplane:

informative:
  RFC7942:
  RFC9217:
  RFC9364:
  RFC9848:
  RFC5398:
  I-D.meynell-panrg-scion-research-questions:
  DNS-SCION-SVCB:
    title: "dns-scion-svcb: miekg/dns with the scion SvcParamKey"
    target: https://github.com/netsys-lab/dns-scion-svcb/tree/895dcd2c7544b8bcb112617d44c530b744abad25
    author:
      - org: netsys-lab
    date: 2026
  SCION-REGISTRY:
    title: "SCION Registry: ISD and SCION AS assignments"
    target: https://www.scion.org/registry/
    author:
      - org: SCION Association
    date: false

--- abstract

This document defines "scion", a Service Parameter Key (SvcParamKey) for DNS Service Binding (SVCB) and HTTPS records. The key lists the addresses at which clients can reach a service endpoint over SCION (Scalability, Control, and Isolation On Next-generation networks), a path-aware inter-domain network architecture.

--- middle

# Introduction

SCION (Scalability, Control, and Isolation On Next-generation networks) {{I-D.dekater-scion-controlplane}} {{I-D.dekater-scion-dataplane}} is a path-aware inter-domain network architecture {{RFC9217}}. A SCION host is identified by a SCION address, which consists of an Isolation Domain (ISD) number, a SCION Autonomous System (AS) number, and a host address.

No interoperable way exists to publish SCION addresses in the DNS. Some deployments use TXT records of the form `scion=ISD-AS,host` (Section 3.3 of {{I-D.meynell-panrg-scion-research-questions}}). A TXT record does not identify which service binding the address belongs to.

The "scion" key lets operators publish SCION addresses in an SVCB or HTTPS ServiceMode record {{RFC9460}}. This binds the addresses to the endpoint's priority, protocols, port, and Encrypted ClientHello configuration {{RFC9848}}. A client fetching that record needs no separate TXT query.

A new address resource record (RR) type for SCION would need an extra query per TargetName and support in DNS software before deployment. A SvcParamKey needs only registration. DNS software that does not implement it still carries it, in the generic "keyNNNNN" form in zone files (Section 2.1 of {{RFC9460}}).

In this example, `web.example.com` offers HTTPS over both IP and SCION.

~~~ dns-rr
$ORIGIN example.com.
web  3600 IN A      192.0.2.80
web  3600 IN AAAA   2001:db8::80
web  3600 IN HTTPS  1 . alpn=h3,h2 scion=1-ff00:0:110_192.0.2.81
~~~

For IP connections, the client uses the A or AAAA record. For SCION, it uses the full address `1-ff00:0:110_192.0.2.81` directly. Here `192.0.2.81` identifies a host within AS `ff00:0:110` in ISD `1`.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

A SCION address has three parts (Section 1.5 of {{I-D.dekater-scion-controlplane}}):

* A 16-bit ISD number.
* A 48-bit SCION AS number. Throughout this document, "AS" refers to a SCION AS. SCION and BGP have separate AS number spaces.
* A host address local to that AS. This key supports only IPv4 and IPv6 host addresses (Section 2.1.2 of {{I-D.dekater-scion-dataplane}}).

# The "scion" SvcParamKey {#key}

## Wire Format {#wire}

The SvcParamValue contains one or more consecutive 24-octet blocks, one per SCION address.

~~~ ascii-art
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|              ISD              |                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+                               +
|                              AS                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
+                                                               +
|                             Host                              |
+                                                               +
|                                                               |
+                                                               +
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
~~~
{: title="One SCION address in the SvcParamValue"}

ISD:
: The 16-bit ISD number, in network byte order.

AS:
: The 48-bit SCION AS number, in network byte order.

Host:
: The 128-bit host address. IPv4 addresses use the IPv4-mapped IPv6 format (Section 2.5.5.2 of {{RFC4291}}).

The fixed width costs 12 extra octets per IPv4 address and allows bytewise comparison.

If the SvcParamValue is empty or its length is not a multiple of 24 octets, the RR is malformed, and Section 2.2 of {{RFC9460}} applies: a client that implements "scion" rejects the entire RRset.

## Presentation Format {#presentation}

The presentation value is a comma-separated list of one or more addresses (Appendix A.1 of {{RFC9460}}). SCION tools write `ISD-AS,host`. This key uses `ISD-AS_host`, which leaves the comma free to separate addresses. The presentation value MUST NOT contain escape sequences.

The following ABNF {{RFC5234}} uses `DIGIT` and `HEXDIG` from Appendix B.1 of {{RFC5234}} and `IPv4address` and `IPv6address` from Section 3.2.2 of {{RFC3986}}.

~~~ abnf
scion-address = isd "-" as "_" host
isd           = 1*5DIGIT              ; decimal, 0-65535
as            = as-dec / as-hex
as-dec        = 1*10DIGIT             ; decimal, 0-4294967295
as-hex        = 1*4HEXDIG ":" 1*4HEXDIG ":" 1*4HEXDIG
host          = IPv4address / IPv6address
~~~

A presentation-format parser MUST reject the presentation value if it is empty, if any item fails to match `scion-address`, if an ISD number exceeds 65535, or if a decimal AS number exceeds 4294967295.

Leading zeros in `isd` and `as-dec` do not affect their decimal values. The three 16-bit groups in `as-hex` appear most significant first (Section 1.5.3 of {{I-D.dekater-scion-controlplane}}). Both `192.0.2.1` and `::ffff:192.0.2.1` encode the same IPv4 host address.

### Canonical Rendering {#rendering}

When converting from wire to presentation format, an implementation MUST render each address according to these rules.

* Write the ISD number in decimal without leading zeros. Do the same for AS numbers below 2^32.
* Write AS numbers of 2^32 or more in lowercase `as-hex` form. Omit leading zeros in each group and write a zero group as `0` (Section 1.5.3 of {{I-D.dekater-scion-controlplane}}).
* Write IPv4-mapped addresses in dotted-decimal IPv4 form. For all other addresses, use Section 4 of {{RFC5952}} without the mixed notation of Section 5.

Addresses are equal if their wire encodings are identical, even when their input text differs ({{rendering-vectors}}).

## Semantics {#semantics}

The "scion" key applies to HTTPS records. Other SVCB protocol mappings specify whether it applies to them (Section 7 of {{RFC9460}}).

Each listed address advertises SCION reachability for the record's effective TargetName. Unlike "ipv4hint" and "ipv6hint", "scion" supplies addresses that clients use directly.

A client MUST NOT use the host part of a SCION address as the endpoint's IP address.

The list expresses no preference. Duplicates have no effect. Clients SHOULD select SCION addresses in random order. This document leaves the order of SCION and IP connection attempts to the client.

The record's other SvcParams apply as they do over IP. For example, "port" specifies the port at the SCION host. For protocols in the SVCB ALPN set (Section 7.1 of {{RFC9460}}), TCP maps to TCP/SCION and UDP to UDP/SCION (protocol numbers 6 and 17, respectively, in Appendix A of {{I-D.dekater-scion-dataplane}}). If a client lacks the required SCION transport, it skips the SCION addresses for that protocol.

A client MUST authenticate the server as it would over IP, using the same server name and certificate validation rules.

For an IPv4-mapped host address, the client MUST put the four IPv4 octets in the SCION header (DT 0, DL 0). All other host addresses occupy 16 octets (DT 0, DL 3, Section 2.1.2 of {{I-D.dekater-scion-dataplane}}). A 16-octet host address in `::ffff:0:0/96` therefore cannot be expressed.

### Unusable Addresses {#unusable}

A SCION address is unusable if any of the following conditions holds.

* The ISD or AS number is zero (wildcards, Sections 1.5.1 and 1.5.2.1 of {{I-D.dekater-scion-controlplane}}).
* The AS number is `ffff:ffff:ffff` (reserved, Section 1.5.2.2 of {{I-D.dekater-scion-controlplane}}).
* The host address is unspecified (`0.0.0.0` or `::`) or multicast (`224.0.0.0/4` or `ff00::/8`).

For an IPv4-mapped address, these checks apply to the embedded IPv4 address. Operators MUST NOT publish unusable addresses, and a presentation-format parser SHOULD reject a presentation value that contains one. A client MUST ignore each unusable address. The other addresses in the SvcParamValue are unaffected, and the RR is not malformed ({{wire}}).

### The "mandatory" Key {#mandatory}

If "mandatory" lists "scion", the record is compatible only if the client implements "scion", has SCION connectivity (it can send and receive SCION packets), can use the transport of at least one protocol in the record's SVCB ALPN set over SCION ({{semantics}}), and finds at least one usable address ({{unusable}}). A client ignores an incompatible record (Section 8 of {{RFC9460}}). If the client then finds no path or no connection succeeds, it falls back to lower-priority endpoints as for any other failure (Section 3 of {{RFC9460}}).

# Operational Considerations {#ops}

## When to Require SCION {#scion-only}

* For a SCION-only endpoint, operators SHOULD list "scion" in "mandatory" and publish no A or AAAA records for its TargetName.
* For an endpoint reachable over both SCION and IP, operators SHOULD NOT list "scion" in "mandatory". This lets clients without SCION use the record over IP.

Here the priority 1 record describes a SCION-only endpoint. Clients that cannot use that record can still use the priority 2 endpoint over IP.

~~~ dns-rr
example.com.  3600 IN HTTPS 1 sc.example.com. (
                       mandatory=scion alpn=h3 no-default-alpn
                       scion=1-ff00:0:110_192.0.2.10 )
example.com.  3600 IN HTTPS 2 . alpn=h3,h2
example.com.  3600 IN A     198.51.100.1
example.com.  3600 IN AAAA  2001:db8::1
~~~

## Reserved and Unallocated Numbers

In public DNS zones, operators SHOULD publish only ISD and AS numbers allocated for public use (Sections 1.5.1 and 1.5.2.2 of {{I-D.dekater-scion-controlplane}}). The SCION Registry {{SCION-REGISTRY}} lists the allocations. Apart from the cases in {{unusable}}, a client MUST NOT ignore an address because of its ISD or AS number, so that newly allocated numbers work without client updates.

## Malformed Values

A malformed "scion" value makes the RRset unusable for every client whose DNS software implements this key, including clients that do not use SCION ({{wire}}).

## Private Use Codepoint

Prototypes use the Private Use value 65280. Clients SHOULD NOT interpret 65280 as "scion" unless configured to do so.

# Security Considerations {#security}

The security considerations of {{RFC9460}}, {{I-D.dekater-scion-controlplane}}, and {{I-D.dekater-scion-dataplane}} apply.

## Endpoint Authentication

A forged "scion" value can redirect a client to another ISD or AS and change the available paths. SCION path authorization cannot establish that the destination serves the requested name. Clients still need server authentication ({{semantics}}).

A and AAAA records cannot confirm a SCION address. The DNSSEC validation policy for the enclosing record applies to "scion" (Section 3.1 of {{RFC9460}} and {{RFC9364}}).

## Internal Targets

A "scion" value can direct clients to hosts in their own AS (see Section 12 of {{RFC9460}}). Clients that restrict connections to local-network IP addresses SHOULD apply that policy to the host address of a SCION address in their own AS, where it is an address on the client's network. They SHOULD treat SCION addresses in private-use ISDs and ASes as local-network addresses.

## Resource Consumption

Each distinct destination AS can trigger a path lookup. Cache misses can also load core ASes in both ISDs. Clients SHOULD limit the number of distinct destination ASes for which they request paths per RRset.

# Privacy Considerations

A path lookup reveals the destination ISD and AS to the Control Service of the client's AS. On a cache miss, the service may query core ASes (Section 4.1 of {{I-D.dekater-scion-controlplane}}).

* Core ASes queried in the client's ISD learn the querying AS and destination ISD.
* Core ASes queried in the destination ISD learn the querying AS and destination AS.

These parties may differ from the client's IP access provider.

# IANA Considerations {#iana}

IANA is requested to add the following entry to the "DNS SVCB Service Parameter Keys (SvcParamKeys)" registry in the "DNS Service Bindings (SVCB)" registry group {{RFC9460}}:

Number:
: TBD (13 suggested)

Name:
: scion

Meaning:
: SCION addresses

Change Controller:
: Tony John (tony.john@ovgu.de)

Reference:
: This document ({{key}})

(RFC Editor: replace TBD with the assigned value throughout and remove this note.)

{{wire}} and {{presentation}} specify the conversion between presentation and wire format that Section 14.3.1 of {{RFC9460}} requires. {{test-vectors}} gives test vectors.


--- back

# Test Vectors {#test-vectors}

The examples use documentation ISDs 1-15 and AS numbers `ff00:0:0` through `ff00:0:ffff` (Sections 1.5.1 and 1.5.2.2 of {{I-D.dekater-scion-controlplane}}). SCION reserves no documentation AS numbers below 2^32. To test decimal rendering, the vectors also use BGP documentation AS 64496 {{RFC5398}} and values around 2^32.

## Wire Format {#wire-vectors}

Each input is followed by its hexadecimal SvcParamValue, one block per line. Spaces separate the ISD, AS, and host fields for readability.

~~~
1. 1-ff00:0:110_192.0.2.1
   0001 ff0000000110 00000000000000000000ffffc0000201

2. 1-ff00:0:110_2001:db8::1
   0001 ff0000000110 20010db8000000000000000000000001

3. 15-64496_198.51.100.7
   000f 00000000fbf0 00000000000000000000ffffc6336407

4. 1-ff00:0:110_192.0.2.1,2-ff00:0:220_2001:db8:220::7
   0001 ff0000000110 00000000000000000000ffffc0000201
   0002 ff0000000220 20010db8022000000000000000000007
~~~

## Canonical Rendering {#rendering-vectors}

Each input maps to the canonical text shown on the right ({{rendering}}).

~~~
1-FF00:0000:0110_2001:DB8:0:0::1  ->  1-ff00:0:110_2001:db8::1
01-0:0:fbf0_::ffff:192.0.2.1      ->  1-64496_192.0.2.1
1-0:ffff:ffff_192.0.2.1           ->  1-4294967295_192.0.2.1
1-1:0:0_192.0.2.1                 ->  1-1:0:0_192.0.2.1
1-ff00:0:110_::c000:201           ->  1-ff00:0:110_::c000:201
~~~

## Invalid and Unusable Values {#invalid-vectors}

Invalid input fails presentation parsing ({{presentation}}). A client ignores individual unusable addresses ({{unusable}}) but rejects the entire RRset for malformed wire data ({{wire}}).

~~~
Presentation: 1-ff00:0:110,192.0.2.1
Result:       invalid: "," separates list items

Presentation: 1-ff00:0:110\_192.0.2.1
Result:       invalid: escape sequence

Presentation: 1-4294967296_192.0.2.1
Result:       invalid: decimal AS number not below 2^32

Presentation: 70000-ff00:0:110_192.0.2.1
Result:       invalid: ISD number above 65535

Presentation: 1-ff00:0:01100_192.0.2.1
Result:       invalid: hexadecimal group longer than 4 digits

Presentation: scion (no value)
Result:       invalid: empty value

Presentation: 0-ff00:0:110_192.0.2.1
Result:       unusable: wildcard ISD number

Presentation: 1-0_192.0.2.1
Result:       unusable: wildcard AS number

Presentation: 1-ffff:ffff:ffff_192.0.2.1
Result:       unusable: reserved AS number

Presentation: 1-ff00:0:110_::
Result:       unusable: unspecified host address

Wire:         Two blocks, shown here in presentation format
              0-ff00:0:110_192.0.2.1,1-ff00:0:110_192.0.2.2
Client:       ignore the first address and retain the second

Wire:         SvcParamValue of 0, 23, or 25 octets
Result:       malformed: the RRset is rejected
~~~

# Implementation Status {#implementation-status}

(RFC Editor: please remove this section, and the references cited only in it, before publication.)

This section describes the implementation as of December 2026 {{RFC7942}}.

dns-scion-svcb {{DNS-SCION-SVCB}}:
: This fork of the miekg/dns Go library parses, serializes, and displays "scion" using codepoint 65280. License: BSD-3-Clause. Contact Tony John.

# Acknowledgments
{:numbered="false"}

The idea of a SCION SvcParamKey was first raised in {{I-D.meynell-panrg-scion-research-questions}}. The authors thank the participants of the SCION research meetings and of the SCION Association Technical Committee for their feedback.

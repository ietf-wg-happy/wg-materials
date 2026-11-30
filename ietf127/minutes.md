# HAPPY Working Group Agenda - IETF 127

## Time and Date

* Monday, November 16, 16:30 - 18:30 PST ([See this time in your local timezone](https://www.timeanddate.com/worldclock/fixedtime.html?msg=HAPPY+at+IETF+127&iso=20261116T1630&p1=224&ah=2))
* Location: [Golden Gate 7-8](https://datatracker.ietf.org/meeting/127/floor-plan?room=golden-gate-7-8)
* [IETF Agenda Link](https://datatracker.ietf.org/meeting/127/agenda/?show=happy)

## Links

* [Onsite Tool](https://meetings.conf.meetecho.com/onsite127/?group=happy&short=happy&item=1)
* [Meetecho Room](https://meetings.conf.meetecho.com/ietf127/?group=happy&short=happy&item=1)
* [Meeting chat](https://zulip.ietf.org/#narrow/stream/happy)
* [Notes](https://notes.ietf.org/notes-ietf-127-happy)
* [Minutes](https://datatracker.ietf.org/doc/minutes-127-happy/)

## Administrivia

* Blue sheets / scribe selection / [NOTE WELL](https://www.ietf.org/about/note-well.html) / [Code of Conduct](https://www.rfc-editor.org/rfc/rfc7154.html)
* Agenda revision
* Scribes: David Plonka, Keely Podosin

## Topics

### **Introduction and Agenda Bashing**, _Chairs_, 5 minutes

### **[draft-ietf-happy-happyeyeballs-v3](https://datatracker.ietf.org/doc/draft-ietf-happy-happyeyeballs-v3/)**, _Tommy Pauly, Nidhi Jaju_, 30 minutes

Tommy and Nidhi reviewed updates to the draft (see [slides](https://datatracker.ietf.org/meeting/127/materials/slides-127-happy-happy-eyeballs-v3-01)).

From Tim via chat, what changed from -04 to -05 is here: https://author-tools.ietf.org/iddiff?url2=draft-ietf-happy-happyeyeballs-v3-05

Updates in -05 include:
- Merged the IPv6-only design team output (#137)
- Exponential connection attempt delay, contributed by Max (#143); e.g., a 50 ms base with a ×2 multiplier starts attempts at 0, 50, 150, 350, and 750 ms
- New section on multiple networks / PvDs (#144): no use of historical information across network changes; discussion of split-DNS VPNs
- Explanation of connection establishment timing (#145)
- QUIC/TLS attempts are independent connections (#146): MUST NOT reuse TLS key shares, QUIC Initial packets, or Connection IDs across attempts
- RECOMMENDED Resolution Delay lowered from 50 ms to 25 ms (#148), aligned with implementation data (Firefox default 25 ms; Apple A/AAAA delta P90 = 17 ms; Chromium/Android: 92% of AAAA within 25 ms)
- Discussion of pacing across connections (#149)
- Keeping connections instead of cancelling (#150): losing attempts SHOULD still be cancelled, but an implementation MAY let attempts for more-preferred protocols continue and keep them in a connection pool

The PvD concept is from RFC 7556 (not the different IPv6-specific PvD from RFC 8801).

There was a lot of discussion in the queue that how to use a pool of connections is out of scope, so the draft should keep the details about canceling/abandoning connections that "lose" to a minimum.
Concerns raised about keeping unused (e.g., QUIC) connections open included short NAT timeouts, battery cost of keepalives, and server load. Ben Schwartz noted that keeping a QUIC connection after TCP wins works fine in practice for recurring requests, with idle timeouts cleaning up.
Erik Nygren (chat): thumbs up to keep-rather-than-cancel, with a recommendation to only do so if planning to use the connection within a reasonable timeframe (e.g., a minute); could also apply to IPv6 stragglers when IPv4 wins (+1 from Eric Kinnear). Connection establishment performance is not necessarily indicative of ongoing connection performance.

Poll: "I have read a recent version of the HEv3 draft": Yes 11, No 16, No opinion 1 (44 present when the poll closed).

The issues list is clean; Tommy asked if we can go to WGLC.

Ben Schwartz asked that reviewers read it as if they were a new reader, to see if the structure makes sense or should be improved with a major editorial pass.

Eric suggested readers identify what is confusing and drive changes from that. He suggested an extended last call (before the next meeting) collecting last call issues.

Eric said he took the discussion to mean the group will start last call(s).

Erik Nygren (chat): had done a fresh read of an earlier version with a similar take-away to Ben's; will read -05.

### **Firefox Partial Rollout Report**, _Max Inden (remote)_, 20 minutes

Max said Firefox has started a rollout and A/B experimentation.
(See details in [slides](https://datatracker.ietf.org/meeting/127/materials/slides-127-happy-firefox-partial-rollout-report-01), e.g., reported that about 23% of page loads involved new connections, thus HEv3 is relevant. HEv3 benefits all users in time to "first contentful paint.")
- On by default in Nightly; rolled out to 50% of Release; Firefox 160 Release experiment with 5% HEv3 vs. 5% control (~1.17M clients per branch).
- Resolution Delay 25 ms and Connection Attempt Delay 50 ms base with ×2 multiplier, both now in the draft. About 92% of runs get all DNS answers within 25 ms of the first (53.7% all at once, 98.6% within 100 ms). Next step: a dynamic Resolution Delay derived from recent DNS answers.
- HTTP/3 share of page loads on a new connection went from 19.6% to 24.6%, mostly taken from HTTP/2.
- First contentful paint is faster at every percentile (-0.6% at P5 to -3.6% / -407 ms at P99; median 661 ms to 643 ms).
- An HTTPS record with an IP hint for the preferred family counts as that family's answer. Optimistic DNS implemented; stale negative answers are revalidated too, with the same 600 s grace period as positive ones.

Questions from Philipp Tiesel (see recording, hard to hear in room), Esteban Carisimo.
On whether the FCP gains were causal or due to HTTP/3-capable sites (also asked by Erik Nygren in chat), Max clarified that the A/B experiment randomizes clients across the same set of sites.

Chris Box (chat): is there statistically valid data for P99.9? Max (chat, later): sample size is too small, but the benefit is significantly greater than 1 s.

Lorenzo Colitti: Interesting that DNS answers come at the same time; there is a lot of uniformity.

Max: HTTPS responses are usually faster than A and AAAA.

Lorenzo: What is the 600 second timer?

Max: Previously we would only do optimistic DNS for positive responses; now we do it for negative as well. That is treated as stale after 600 sec. I am optimistic to increase that.

Ben: on optimistic DNS (based on dnsop WG): it causes more problems than you might be able to see on the client side. For example, (1) trying to turn off a server cluster... the traffic doesn't leave; (2) with automatic DNS load-balancing, slow-moving clients can result in overloaded servers in the cluster. Don't jump in too hard on optimistic DNS.

Ben: optimistic HTTP/3 makes it hard to test it with a small load.

Stuart Cheshire: q (to Ben): why not just take the server down after the TTL? The clients must be using optimistic DNS and HE, so they will fail over to another.

Ben: it would be good if the DNS query indicated it was optimistic DNS.

Tim Chown: Are there significant deviations in your implementation from the draft?

Max: all of mine are resolved in the draft.

### **Update on Chromium Implementation**, _Kenichi Ishibashi_, 20 minutes

See [slides](https://datatracker.ietf.org/meeting/127/materials/slides-127-happy-update-on-chromium-implementation-00) of HEv3 implementation in stages.
- Stage 1, Happy Eyeballs for TCP: enabled by default. Stage 2, QUIC racing (partial DNS results, IPv6/IPv4 racing, max two attempts in parallel): in field testing. Stage 3, one algorithm across TCP and QUIC: next.
- Android field experiment: ~6.5% of successful QUIC connections started before all DNS queries finished; in ~2%, the attempt started by the fallback timer won.
- Following draft Section 6, DNS queries still in flight when a fast (e.g., 0-RTT) connection completes are now kept alive briefly so the cache gets populated (previously ~3% of successful QUIC connections left the cache empty).
- Optimistic DNS (restricted to TLS and QUIC) and RTT-based connection fallback timers are in field testing; ~14% of successful TCP handshakes on Android take longer than 250 ms, so a fixed timer often fires too early on slow mobile networks.
- HTTPS RR ipv4hint/ipv6hint support implemented; field experiment planned.

Noted that it's important to evaluate connection latency overall (with HEv3), not per-protocol alone: HTTP/3-only tail latency looks worse (+3% at P99) because slow connections that used to fall back to HTTP/2 now succeed on HTTP/3, while combined HTTP/2 + HTTP/3 tail latency does not regress (~-1% at P99).

Alessandro Ghedini: is there a timeline for the field testing?

Kenichi: no.

Mirja Kuehlewind: Do you know anything about these slow mobile networks?

Kenichi: not yet.

Mirja: We should be sure not to conceal the problem, but try to fix those slow networks.

### **Happy Eyeballs v3 Implementation in Swift**, _Gautam Akiwate_, 10 minutes

Open source: https://github.com/apple/swift-network-evolution (see [slides](https://datatracker.ietf.org/meeting/127/materials/slides-127-happy-happy-eyeballs-v3-in-swift-00))

The implementation is structured as `orderEndpointGroups` (draft Section 5.1) and `orderEndpoints` (Sections 5.2+), with caller-supplied configuration such as an endpoint comparator (historical RTT + RFC 6724), preferred family address count, service priority semantics, and "established use" (whether an endpoint already has a connection).

Q from Gautam (to group): preferring endpoints with established use; perhaps [we should] consider including endpoints with existing connections.
Currently this is a place where they slightly diverged from the existing draft.

Ben Schwartz: help me understand the difference between prioritizing endpoints with an existing connection vs. including it — is it having a "fresh" RTT estimate?

Gautam: either use HEv3 only after considering the existing pool, or something else... (see recording for details)

Ben: suggest being conceptually clear by looking at the existing pool, and only using HEv3 if a new connection is required. HE can be informed by the fact that there is an existing connection in the pool. "The clearest thing is for HE to be a new connection creation machine."

Ben: this might defeat some DNS-based load balancing.

Stuart Cheshire: The fastest connection setup does not predict the fastest connection for what you're trying to do. The original motivation [for HE] was when IPv6 was broken; it was about getting a connection that works *at all*. (This idea is not going to do that; we can't predict that the connection will perform well in the future; only multipath protocols can do that.)

Tommy and Mirja agreed that HE is for establishing new connections; pool management and reuse happen before HE is invoked.

### **[Considerations for Happy Eyeballs Error Reporting](https://datatracker.ietf.org/doc/html/draft-palet-happy-reporting-considerations)**, _Philipp Tiesel_, 15 minutes

See [slides](https://datatracker.ietf.org/meeting/127/materials/slides-127-happy-considerations-for-happy-eyeballs-error-reporting-00).
Changes in -02 add the "Internet Community" persona (telemetry-based Internet-wide measurements) and concrete proposals for what/when/how to report. Motivation: HE by design hides network errors, so operators approaching IPv6-only can't tell whether dual-stack endpoints use IPv6, or whether IPv4 fallback is a performance or reachability issue. Use cases cover (managed) clients, content providers, and service providers / transit operators. Asked about adoption and which use cases to work on.

Lars Eggert: [see recording/transcript] Raised privacy concerns. In chat: Mozilla publishes aggregate telemetry (https://glam.telemetry.mozilla.org/), but that is very different from sending request-specific data about HEv3 decisions somewhere in the network.

Stephen Farrell (chat): how might the efficacy of any such reporting be established before taking on the privacy leak? Tends to agree with Lars that this is maybe better not done. Daniel Gillmor (chat): the telemetry suggestions make me very nervous. Jen Linkova (chat): does not want her laptop to report things to her ISP.

Mirja Kuehlewind: You want a better experience for users, and you want to find problems and fix them. [implication that otherwise HEv3 might hide them]

Altanai Bisht: [see recording/transcript]

Erik Nygren: IETF is interested in making v4 perform well in deployment, and it's hard to track down the corner cases... [implication that it can't be easily measured/debugged outside the application]

Tommy: we've talked several times about this; perhaps a new thought: can we get more progress, for the network case, from just passive observation? HE changes the behavior; this is visible to the network and the operator.

Erik Nygren (chat): not sure enough of the brokenness will be visible deep enough in the network (e.g., broken CPE), and for a CDN any set of IPs serves a mix of dual-stack and IPv4-only clients. Dave Plonka (chat): subtle variations in HE implementations make this hard to understand from an external analyzer; it seems attractive for the HE implementation to expose what it chose to do.

Ben Schwartz: advocating for application "qlogs" that could be shared. (Erik Nygren in chat: +1 to Ben's "you can't reasonably do this passively". Being able to send data to participating servers, e.g., using something like HTTP error reporting, seems reasonable and could help.)

Tim Chown: suggested narrowing down the use cases.

Mirja: happy to keep working on the qlog stuff.

### **Wrap-up and Next Steps**, _Chairs_, 10 minutes

The chairs indicated they would move to last call(s), as discussed above.

Action items:
- Chairs: start an extended WGLC for draft-ietf-happy-happyeyeballs-v3 on the list, collecting last call issues before the next meeting.
- Reviewers (including Ben Schwartz and Erik Nygren): read the draft as a new reader and send structural/editorial feedback during WGLC.
- Error reporting: continue on the list, narrowing the use cases; local logging (e.g., qlog for HE) was seen as the most promising, privacy-preserving direction.

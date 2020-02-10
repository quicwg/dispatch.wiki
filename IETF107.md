_This page collects proposals for discussion at the QUIC DISPATCH session at IETF107. Proposals must be submitted as Internet-Drafts._

## Example Proposal Name

Short paragraph describing the proposal; typically the abstract of the draft.

_Link to Internet-Draft_

## Packet Loss Signaling for QUIC

This document defines an extension to the QUIC transport protocol to allow endpoints to signal packet loss in a way that can be used by network devices to measure and locate the source of the loss.

Discussion of this work is encouraged to happen on the QUIC IETF mailing list [quic@ietf.org](mailto:quic@ietf.org) or on the [GitHub repository](https://github.com/igorlord/draft-ferrieuxhamchaoui-lossbits) which contains the draft.

[draft-ferrieuxhamchaoui-quic-lossbits-03](https://tools.ietf.org/html/draft-ferrieuxhamchaoui-quic-lossbits-03)


## Sender Control of Acknowledgement Delays in QUIC

A receiver acknowledges received packets, but it can delay sending these acknowledgements. The delaying of acknowledgements can impact connection throughput, loss detection and congestion controller performance at a data sender, and CPU utilization at both a data sender and a data receiver. Reducing the frequency of acknowledgement packets can improve connection and endpoint performance in a number of ways. This document describes a QUIC extension for an endpoint to control its peer's delaying of acknowledgements.

Draft: [draft-iyengar-quic-delayed-ack](https://datatracker.ietf.org/doc/draft-iyengar-quic-delayed-ack/)

Discussion: [GitHub repo](https://github.com/janaiyengar/ack-frequency) or [quic@ietf.org](mailto:quic@ietf.org)
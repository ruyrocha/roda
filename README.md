# roda

Everybody in the circle :)

## What?

`roda` is a video conferencing server in Elixir, using only OTP. It is a
selective forwarding unit: each participant sends their video once, and
`roda` forwards the right stream to everyone else without re-encoding it. It
includes a small web page for joining a call from any browser, with no
plugins.

## Why?

Video calls are one of the hardest real-time systems people use every day,
and browsers set the rules. `roda` has to satisfy Chrome and Firefox exactly,
and the BEAM gives each participant its own lightweight process, so one bad
connection can't take down the call.

## Hardcore feature

The whole WebRTC transport, written from scratch:

- ICE with STUN and TURN, and SDP offer/answer negotiation
- Its own DTLS 1.2 handshake for SRTP key export (crypto primitives from
  OTP's `:crypto`), and SRTP/SRTCP encryption
- RTP and RTCP: NACK retransmissions, picture loss indications, and
  transport-wide congestion control feedback
- Simulcast: each sender publishes several qualities, and `roda` picks a
  layer per receiver from its estimated bandwidth, switching only at key
  frames

## Verifiable

- Calls work between Chrome and Firefox through `roda`, with every
  participant seeing and hearing every other.
- Under 5% packet loss and 150 ms of added delay (applied with `netem`), a
  20-person call keeps every receiver above 15 fps, with freezes under 1% of
  call time and bitrate adapting within 5 seconds, all read from the
  browsers' own WebRTC stats.
- Killing one participant's process never affects the others.
- STUN and SRTP pass their RFC test vectors, and fuzzing the RTP, RTCP, STUN
  and DTLS parsers produces no crashes.

## Scope

About 12 weeks: STUN, TURN and ICE; SDP; DTLS and SRTP; RTP and RTCP;
congestion feedback and bandwidth estimation; simulcast layer selection; web
client; browser stats harness under loss.

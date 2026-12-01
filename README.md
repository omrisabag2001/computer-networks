# Computer Networks

Three projects from the Computer Networks course at Ariel University (2024-25, grade 91), all in Python.

| Folder | Topic |
|---|---|
| [`traffic-analysis`](traffic-analysis) | Analysis of a captured HTTPS session (Wireshark export) with pandas and matplotlib |
| [`caching-proxy`](caching-proxy) | Client / caching proxy / server over TCP with a custom binary protocol |
| [`sliding-window`](sliding-window) | Reliable message transfer over TCP with a sliding window, ACKs and retransmission |

## Traffic analysis

`traffic_analysis.py` loads a Wireshark capture exported to CSV (`github_capture.csv`, a TLS session
to github.com) and plots the results below. This was a team project (3 students).

- source vs. destination IP distribution
- TCP flag distribution (SYN, ACK, PSH, FIN...)
- TLS record types
- packet size distribution and inter-packet timing
- flows: packets and bytes per flow

```bash
pip install pandas matplotlib
cd traffic-analysis && python traffic_analysis.py
```

## Caching proxy

A calculator service: the client sends an expression in a custom binary header, the server computes
it (optionally with the steps), and a proxy in between caches responses. The cache honors a
cache-control field on both sides: max age set by the server, freshness required by the client,
`0` meaning "do not use / do not store". The proxy reports whether a response was a hit, stale,
or newly cached. The proxy and server handle each connection in its own thread.

The expression and protocol framework (`api.py`, `calculator.py`) was provided with the assignment.

```bash
cd caching-proxy
python server.py              # port 9999
python proxy.py               # port 9998, forwards to the server
python client.py -p 9998      # send requests through the proxy
```

## Sliding window

A client splits a message into segments of a maximum size negotiated with the server and sends them
with a sliding window. The server acknowledges in order; the client retransmits after a timeout.
Parameters come from the keyboard or from a file (see `message.txt`). `captures/` holds Wireshark
captures of valid and invalid runs. This was a team assignment.

```bash
cd sliding-window
python server.py
python client.py    # choose file input (message.txt) or keyboard input
```

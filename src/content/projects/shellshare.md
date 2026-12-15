---
title: Shellshare
seoTitle: Shellshare, peer-to-peer file sharing in Rust
description: A terminal app that finds files through a tracker, transfers them directly over TCP, and verifies each download with BLAKE3.
technologies: [Rust, Tokio, TCP, Ratatui]
order: 20
featured: true
status: Trusted-network file sharing
repository: https://github.com/sofaspawn/shellshare
demo: https://github.com/sofaspawn/shellshare#try-a-transfer
demoLabel: Try a local transfer
---

## What goes through the tracker?

Peers advertise filenames, sizes, and addresses to a short-lived catalog. Once a downloader has an address, it opens a TCP connection directly to the peer hosting the file. The tracker never handles the file contents.

## When is a download finished?

The receiver streams the declared number of bytes into a temporary file while computing a BLAKE3 digest. It then reads the sender’s 32-byte digest and compares the two. Only a match lets the receiver save the file under its final name, and it won’t overwrite an existing file.

That check catches corruption. Anyone who can reach the peer can still request files from the shared directory, so I use a dedicated folder on a trusted network. The default listeners bind to loopback.

## Earlier collaborative work

In the original GDGVIT project, I contributed the [tracker and peer CLI entry points](https://github.com/GDGVIT/p2p-share-backend/pull/3), worked through [end-to-end functionality fixes](https://github.com/GDGVIT/p2p-share-backend/pull/5), and added the repository demo. The project made me pay attention to both sides of a connection and the assumptions each side makes about the other.

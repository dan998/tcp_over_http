# TCP over HTTP

A small Node.js utility that forwards a TCP connection through an HTTP protocol upgrade. The repository contains a client and server implementation.

## Files

- server.js — HTTP server that accepts the custom TCPoverHTTP upgrade and forwards the upgraded socket to a configured TCP host/port.
- client.js — companion client.
- README.md — project notes.

## Requirements

- Node.js
- Network access between the client, forwarding server, and target service

## Security and network-use warning

This utility creates a network tunnel and can expose internal services if configured carelessly. Use it only on networks and systems you own or administer, protect the listening port with appropriate firewall rules, and never expose private services to the public internet without authentication and encryption.

## Status

This is a low-level legacy networking example. It has no built-in authentication or access-control layer in the inspected server source. Do not deploy it as a secure tunnel without adding and testing those protections.

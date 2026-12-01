# What If I Break the Cloud?

Welcome to this project, its my learning journey and implementation of the Raft consensus algorithm in Go.
I plan to build a single RPC-listening node, extend that to multi-node leader election. This will then include log replication and purposeful fault injection.
This allows me to see how "breaking" things, in this case, nodes, affect the raft consensus algorithm. 

> **Status:** `Node` / `LogEntry` / `RequestVote` RPC definitions, HTTP/RPC server setup, and `-id` / `-port` CLI flags.

---

## Goals
I value project-based learning. This repository is me learning in small-increments, and attempting to understand every piece that goes into this:

The resources I am using to learn and base my architecture from:
https://www.cl.cam.ac.uk/teaching/2122/ConcDisSys/dist-sys-notes.pdf
https://notes.eatonphil.com/2023-05-25-raft.html

## Current Architecture
Right now, the project establishes the basic node model and RPC entry point:

- `Node` & `LogEntry`: Holds persistent-style fields (`CurrentTerm`, `VotedFor`, `Log`, `CommitLength`) and volatile runtime state (`CurrentRole`, `CurrentLeader`, `VotesReceived`, `SentLength`, `AckedLength`).
- RPC: Defines `VoteRequestArgs` / `VoteResponseReply` and a stub `RequestVote` RPC method exposed over HTTP/RPC.
- CLI Flags (`-id`, `-port`): Lets you start multiple node instances locally on different ports.

### Running a Node (Current State)
Start a node with custom ID and port (defaults to `-id 1 -port 8001`):

```bash
go run . -id 1 -port 8001

```
Run multiple nodes:

```bash
go run . -id 1 -port 8001
go run . -id 2 -port 8002
go run . -id 3 -port 8003

```

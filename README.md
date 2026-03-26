# IM System

A simple instant messaging system built with Go using TCP sockets.

## Features

- Public chat: broadcast messages to all online users
- Private chat: send messages to specific users
- User management: rename username, view online users
- Auto-disconnect: users are kicked after 5 minutes of inactivity

## Architecture

- **Server**: handles multiple client connections, manages user list, broadcasts messages
- **Client**: connects to server, provides menu-driven interface for chat operations
- **User**: represents connected client with message channel and metadata

## Build & Run

Build:
```bash
go build -o server main.go server.go user.go
go build -o client client.go
```

Run server:
```bash
./server
```

Run client (in another terminal):
```bash
./client -ip 127.0.0.1 -port 8888
```

## Usage

After connecting, choose from menu:
1. Public chat - send message to all users
2. Private chat - send message to specific user
3. Update username
0. Exit

## Protocol

Messages use simple text format:
- Public: `message\n`
- Private: `to|username|message\n`
- Rename: `rename|newname\n`
- List users: `who\n`

# Multi-threaded Chat Application

A desktop messenger built with Java socket programming and Swing (university network programming project, 2020).
A multi-threaded server handles each client on its own thread. Users can sign up, log in, add friends, see who is online, and open one-to-one chats.

📺 **Demo video:** https://youtu.be/IB9acNua6ZE

## Features

- **Sign up / Log in**: account registration with duplicate-ID check. Passwords are hashed with SHA-256 on the client.
- **My info**: view and edit your profile (nickname, name, email, birthday, and so on).
- **Search and add friends**: find users by ID and send friend requests that the other person can accept or deny.
- **Online status**: the friend list updates live when friends log in or out.
- **1:1 chat**: request a chat with a friend. If they are offline, the request is delivered when they next log in.
- **Today's weather**: shown after login, fetched from the Korea Meteorological Administration open API ([data.go.kr](https://www.data.go.kr)).

## Screenshots

| Log in & Sign up | My info |
|---|---|
| ![Login](https://user-images.githubusercontent.com/75998991/161690330-5a4fbeae-ed3a-45e5-b04d-0e91ec273d3f.png) | ![My info](https://user-images.githubusercontent.com/75998991/161690825-8bd229b0-b524-4afc-b374-1b3c76125ac7.png) |

| Search & Add friends | Friend info & Start a chat |
|---|---|
| ![Search](https://user-images.githubusercontent.com/75998991/161691084-bdda0c2f-2bb6-453a-b9d0-7d2f2b7a781b.png) | ![Friend info](https://user-images.githubusercontent.com/75998991/161690214-92c0eb26-564d-452a-9f63-fcf78063b6c2.png) |

![Chat](https://user-images.githubusercontent.com/75998991/161690716-c1ff53bc-93bf-4dfd-939e-034cd5642668.png)

## How it works

```
 ChatClient (Swing)  ──TCP──┐
 ChatClient (Swing)  ──TCP──┼──▶  ChatServer
 ChatClient (Swing)  ──TCP──┘     └─ thread pool (ExecutorService), one Handler per client
                                  └─ users.txt (serialized User objects)
```

- **Server** (`ChatServer`): accepts connections on the port in `serverinfo.txt` and runs a `Handler` per client in a fixed thread pool. It keeps the member list, online users and each client's `PrintWriter` to route messages. User data is saved to `users.txt` with Java object serialization.
- **Client** (`ChatClient`): Swing GUI for login, sign-up, the friend list and chat windows. A listener loop reads server messages and updates the UI.
- **Protocol**: a simple text protocol in which each line starts with a tag, for example:

| Tag | Direction | Meaning |
|---|---|---|
| `[CHK]`, `[NEW]`, `[IDPW]` | client → server | ID duplicate check, sign up, log in |
| `[search]`, `[ADDF]`, `[ACCEPT]`, `[DENY]` | client → server | search users, friend request, respond to request |
| `[REQUIRE]`, `[MSG]`, `[BYE]` | client → server | open a chat, send a message, leave a chat |
| `[ON]`, `[OFF]`, `[FNEW]`, `[WEATHER]` | server → client | friend online/offline, new friend, weather |

### Source files

| File | Role |
|---|---|
| `ChatServer.java` | Server, client handler threads, persistence |
| `ChatClient.java` | Client entry point, login/sign-up UI, server message loop |
| `Chat.java`, `PersonalChat.java` | Chat windows |
| `MyInfo.java`, `UserInfo.java`, `Search.java` | Profile, friend info and search windows |
| `User.java` | Serializable user model (profile, friends, pending requests) |
| `ServerInfo.java` | Reads server IP and port from `serverinfo.txt` |
| `Weather.java` | Weather API client |

## Running

**Requirements:** JDK 8 (the client imports some `com.sun.*` internal classes that were removed in later JDKs) and [json-simple](https://code.google.com/archive/p/json-simple/) on the classpath.

```bash
# Compile (the source files are encoded in MS949/EUC-KR)
javac -encoding MS949 -cp json-simple-1.1.1.jar -d out *.java

# Start the server
java -cp "out;json-simple-1.1.1.jar" network_teamproject.ChatServer

# Start one or more clients (in other terminals)
java -cp "out;json-simple-1.1.1.jar" network_teamproject.ChatClient
```

On macOS or Linux, use `:` instead of `;` in the classpath.

The weather feature needs a [data.go.kr](https://www.data.go.kr) service key (단기예보 API) in the `WEATHER_API_KEY` environment variable on the server, for example `set WEATHER_API_KEY=your-key` (Windows) or `export WEATHER_API_KEY=your-key` (macOS/Linux).

`serverinfo.txt` holds the server IP on the first line and the port on the second (default `127.0.0.1` / `59001`). If the file is missing, the program falls back to `localhost:1234`.

## Tech stack

Java · Socket / ServerSocket · ExecutorService (multi-threading) · Swing / AWT · Java Serialization · json-simple · SHA-256

# netty_demo

A collection of demonstration projects showcasing the use of the Netty framework for building asynchronous event-driven network applications in Java. This repository provides multiple examples of client-server communication using different data formats (Strings and Java Objects).

## Features

The project is divided into three main implementation styles:

### 1. Standard String Communication (`net.lbtech.server` & `net.lbtech.client`)
- Basic TCP server and client.
- Uses `StringEncoder` and `StringDecoder` for simple text messaging.
- Implements `IdleStateHandler` for heartbeat/timeout detection (Reader, Writer, and All idle states).
- Includes a `GatewayService` to manage active client connections via a `ConcurrentHashMap`.

### 2. Object Serialization (`net.lbtech.obj`)
- Demonstrates how to send complex Java objects (POJOs) over the network.
- Uses `ObjectEncoder` and `ObjectDecoder` for serialization.
- Example uses a `Person` class to exchange structured data between client and server.

### 3. Line-Based Text Communication (`net.lbtech.json`)
- Implements a server using `LineBasedFrameDecoder` to handle TCP fragmentation by splitting messages by line breaks.
- Includes a multi-threaded client test runner using a `FixedThreadPool`.

## Requirements

- **Java JDK 8** (or higher)
- **Apache Maven**

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/734839030/netty_demo.git
   cd netty-demo
   ```

2. Build the project using Maven:
   ```bash
   mvn clean install
   ```

## Usage

To run the demonstrations, execute the `main` method in the following classes:

### Example 1: String Messaging
1. Start the server: `net.lbtech.server.NioServer`
2. Start the client: `net.lbtech.client.NioClient`

### Example 2: Object Messaging
1. Start the server: `net.lbtech.obj.NioServer`
2. Start the client: `net.lbtech.obj.NioClient`

### Example 3: Line-Based Messaging
1. Start the server: `net.lbtech.json.TestServer`
2. Start the client: `net.lbtech.json.NioClient`

## Project Structure

- `src/main/java/net/lbtech/server`: Core server logic and gateway management.
- `src/main/java/net/lbtech/client`: Basic string-based client.
- `src/main/java/net/lbtech/obj`: Object serialization implementation.
- `src/main/java/net/lbtech/json`: Line-based frame decoding implementation.
- `pom.xml`: Project dependencies (Netty 4.1.4.Final, SLF4J, JUnit).

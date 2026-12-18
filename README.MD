# Sonder

Sonder is an asynchronous TCP client and server library for Java. It handles message framing and socket I/O with Java NIO. Use the built-in RPC protocol to call a remote method or subscribe to a stream of updates, or register a custom protocol on each side.

## Installation

Use **Java 26 or later**. Add the dependency from [Maven Central](https://repo.maven.apache.org/maven2/com/github/tix320/sonder/4.0.0/) with either Gradle or Maven.

**Gradle** (Groovy DSL)

```groovy
repositories {
    mavenCentral()
}

dependencies {
    implementation 'com.github.tix320:sonder:4.0.0'
}
```

**Maven**

```xml
<dependency>
    <groupId>com.github.tix320</groupId>
    <artifactId>sonder</artifactId>
    <version>4.0.0</version>
</dependency>
```

## Make a local RPC call

Save this as `src/main/java/example/SonderDemo.java`. Run `example.SonderDemo` with the dependency above. It starts both sides in one process, calls the server over the loopback interface and prints `6`. If port 8888 is in use, change it in `address`.

```java
package example;

import com.github.tix320.kiwi.observable.MonoObservable;
import com.github.tix320.sonder.api.client.SonderClient;
import com.github.tix320.sonder.api.client.rpc.ClientRPCProtocol;
import com.github.tix320.sonder.api.common.rpc.Endpoint;
import com.github.tix320.sonder.api.common.rpc.Origin;
import com.github.tix320.sonder.api.server.SonderServer;
import com.github.tix320.sonder.api.server.rpc.ServerRPCProtocol;

import java.io.IOException;
import java.net.InetSocketAddress;
import java.time.Duration;

public class SonderDemo {
    @Endpoint("text")
    public static class TextService {
        @Endpoint("length")
        public Integer length(String text) {
            return text.length();
        }
    }

    @Origin("text")
    public interface TextClient {
        @Origin("length")
        MonoObservable<Integer> length(String text);
    }

    public static void main(String[] args) throws IOException {
        var address = new InetSocketAddress("127.0.0.1", 8888);
        var serverRpc = ServerRPCProtocol.builder()
                .registerEndpointClasses(TextService.class)
                .build();
        var clientRpc = ClientRPCProtocol.builder()
                .registerOriginInterfaces(TextClient.class)
                .build();

        var server = SonderServer.forAddress(address).registerProtocol(serverRpc).build();
        var client = SonderClient.forAddress(address).registerProtocol(clientRpc).build();

        try {
            server.start();
            client.start();
            TextClient text = clientRpc.getOrigin(TextClient.class);
            System.out.println(text.length("Sonder").get(Duration.ofSeconds(5)));
        } finally {
            client.stop();
            server.stop();
        }
    }
}
```

The `@Origin` names on the client match the `@Endpoint` names on the server. The server returns an `Integer`. The client receives a Kiwi `MonoObservable<Integer>` for the asynchronous reply. Here `get(Duration)` waits up to five seconds for the result. In an event-driven application, use `subscribe(...)` and keep the connection open until the response arrives.

## Connections and protocols

- Subscribe to `server.events().newConnections()` and `server.events().deadConnections()` to track clients.
- Observe `client.events().connectionState()` for `IDLE`, `CONNECTED` and `CLOSED`. To opt into reconnection, configure `autoReconnect(interval)` on the client builder.
- For a custom protocol, implement [ClientSideProtocol](src/main/java/com/github/tix320/sonder/api/client/ClientSideProtocol.java) and [ServerSideProtocol](src/main/java/com/github/tix320/sonder/api/server/ServerSideProtocol.java). Register both under the same protocol name with `registerProtocol(...)`. Each handler must read or close the incoming content channel so the connection can process the next transfer.

## Java modules

If your application uses JPMS, put this in `src/main/java/module-info.java` for the example. The `opens` directive lets Sonder access the RPC endpoint through reflection. Replace `example` with your endpoint package in your own application.

```java
module demo.sonder {
    requires com.github.tix.sonder;
    opens example to com.github.tix.sonder;
}
```

## Credits

Tigran Sargsyan ([tix320](https://github.com/tix320))

## License

Sonder is released under the [Apache License, Version 2.0](LICENSE).

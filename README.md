# Distributed Systems in Java: RMI & Sockets

[![tests](https://github.com/ZIADAYMAN81/java-rmi-distributed-systems/actions/workflows/tests.yml/badge.svg)](https://github.com/ZIADAYMAN81/java-rmi-distributed-systems/actions/workflows/tests.yml)

> Distributed Systems coursework, The British University in Egypt. Two small distributed applications built with core Java, with no frameworks. Both compile with JDK 19.

| Project | Communication | What it shows |
|---|---|---|
| [`pubsub-event-notification`](pubsub-event-notification) | Java RMI with remote callbacks | Publish–subscribe pattern, topic subscriptions, server-to-client push |
| [`multi-server-product-search`](multi-server-product-search) | TCP sockets | A coordinator (middleware) routing client queries to one of two product servers |

---

## 1. Publish–Subscribe Event Notification (RMI)
![The publisher sends three messages, and each subscriber receives only the topics they ticked](docs/notifications.png)

```
PublisherGUI ──publish(topic,msg)──► NotificationServer ──notify()──► SubscriberImpl ──► SubscriberGUI
                                      (RMI registry :1099,            (exported as a remote
                                       "NotificationService")          callback object)
```
- **Topics:** Sports, Technology, Business, Entertainment.
- Subscribers register a **remote callback** (`SubscriberInterface`), so the server can push messages without polling.
- `subscribe` and `unsubscribe` are `synchronized`, and subscriber sets are concurrent, so changes during publishing are safe.
- **Fault tolerance:** if a subscriber becomes unreachable (e.g. its window was closed), the server removes it after the failed delivery, instead of retrying a dead connection on every publish.
- Swing GUIs for both the publisher and the subscribers.

**Run** (from `pubsub-event-notification/`):
```bash
javac -d out shared/*.java server/*.java client/*.java
java -cp out server.NotificationServer   # the registry and the server: start this first and keep it running
java -cp out server.PublisherApp         # the publisher window
java -cp out client.SubscriberApp        # one or more subscriber windows
```

**Test** the unreachable-subscriber handling (headless, no GUI):
```bash
javac -d out shared/*.java server/*.java client/*.java test/*.java
java -cp out test.DeadSubscriberTest   # expected: alive=2 dead=1  PASS
```

## 2. Multi-Server Product Search (Sockets)
![The search window with answers from both servers, and how the coordinator passes requests on](docs/product-search.png)

- `Server1` and `Server2` each hold a product catalogue and listen on their own ports.
- `CorMiddle` is a coordinator that knows both servers' ports and forwards each request.
- `ClientGUI`: the user picks a server and searches by product ID.

**Run** (from `multi-server-product-search/src/`):
```bash
javac -d out */*.java
java -cp out Server1      # each in its own terminal, in this order
java -cp out Server2
java -cp out CorMiddle    # the coordinator
java -cp out ClientGUI
```

## Concepts practised
Remote interfaces and stubs, `UnicastRemoteObject`, RMI registry, callbacks, client–server sockets, coordinator/middleware patterns, Swing event handling, thread-safe shared state.

## Requirements
JDK 8 or later. No external libraries.

## License
MIT, see [LICENSE](LICENSE).

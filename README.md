# Plant MQTT Gateway: SCADA / PLC → Node-RED → RabbitMQ

Edge data-collection layer for a steel processing plant. Node-RED reads live process data from several production lines, each speaking a different industrial protocol, and turns it into **one uniform MQTT/JSON format**. A local **RabbitMQ** broker queues the messages on the edge device, so **no data is lost** when the link to the central systems goes down.

> Only the README and flow screenshots are published here. Flow exports, tag lists, IP addresses and credentials stay private under company policy.

---

## Lines and protocols

| Source | Protocol | Lines | Node-RED pattern |
|---|---|---|---|
| **WinCC 7.5** | **OPC UA** | SLL04, CGL03, HNX03 | Subscription ("multiple reading") with session watchdog |
| **WinCC 7.5** | **OPC DA** (classic DCOM) | CRL01, CRL02, HNX02 | Self-paced read loop: one read at a time |
| **InTouch SCADA** | **DDE** | CRL04 | Tag batch → rate-limited DDE requests → join |
| **Siemens S7-400 PLC** | **S7 (ISO-on-TCP)** | PKL02 | Direct PLC read, no SCADA in between |

---

## Architecture

```mermaid
flowchart LR
    subgraph Sources
        UA[WinCC 7.5<br/>OPC UA]
        DA[WinCC 7.5<br/>OPC DA]
        DDE[InTouch<br/>DDE]
        S7[S7-400 PLC]
    end

    subgraph Edge["Edge device / VM (Docker)"]
        NR[Node-RED<br/>read · map · health]
        MQ[(RabbitMQ<br/>MQTT plugin<br/>durable queues)]
    end

    subgraph Consumers
        KEP[KEPServerEX<br/>MQTT client → live frontend]
        DB[(Central database<br/>via shovel)]
    end

    UA --> NR
    DA --> NR
    DDE --> NR
    S7 --> NR
    NR -- "MQTT QoS 1<br/>topic = line" --> MQ
    MQ --> KEP
    MQ -- "store & forward" --> DB
```

1. **Acquisition:** each line has its own Node-RED tab that reads its source on a fixed cycle (about 1 s).
2. **Mapping:** a function node turns the raw protocol output into a flat JSON object with clean tag names.
3. **Publishing:** the message goes to the topic named after the line (`CRL02`, `SLL04` …) with **QoS 1, retain off**.
4. **Buffering:** RabbitMQ (`amq.topic`) fans each topic out to **durable queues**. A **shovel** forwards them to the central database host. If the network or the database is down, messages wait in the queue and are delivered when it comes back.
5. **Live view:** KEPServerEX subscribes as an MQTT client and maps `LINE+data/<Tag>` to its own tags for the operator frontend.

### Message format (the same for every line)

```json
{
  "timestamp": 1765539600000,
  "line": "CRL02",
  "data": {
    "Speed_Act": 412.5,
    "Tension_Entry": 18.2,
    "CoilId_In": "A123456",
    "DA_COMM": true,
    "MQTT_COMM": true,
    "PLC_COMM": true
  }
}
```

---

## Reliability patterns

Plant data sources drop connections often: SCADA restarts, DCOM time-outs, PLC network blips. Every flow is built to **recover by itself, without anyone redeploying**.

| Pattern | Purpose |
|---|---|
| **Start once + feedback loop** | The next read starts only after the previous one returns, so requests never pile up on a slow server. |
| **Pace / Max 1 per 15 s limiter** | Caps the read rate so the SCADA server isn't overloaded. |
| **Watchdog (15 s trigger)** | If no read result comes back within 15 s, it restarts the loop. |
| **Catch → restart** | A read error restarts the loop instead of stopping it. |
| **Status → "Connected / Session active?"** | Restarts polling as soon as the client node reports green again. |
| **Drop-dupes poll (OPC UA)** | Re-triggers the subscription every 1 s and discards duplicate messages. |
| **Rate limit + join (DDE)** | Spreads around 80 DDE requests at 40 msg/s and joins them back into one message. |

### Health monitoring

Every line has a **Health Monitor** function that checks three things over a **3-minute window**:

| Flag | Proven by |
|---|---|
| `PLC_COMM` | A **ping** to the PLC every 60 s succeeds |
| `DA_COMM` | The read node returned a valid result (OPC / DDE / S7) |
| `MQTT_COMM` | An **echo subscription** to the line's own topic receives its own message back through the broker |

The flags are published on a health tick (15–60 s) and added to the data message. Each broker connection also sets an **MQTT Last Will** with all flags `false`, so consumers learn immediately when the edge device itself goes offline.

---

## Flow screenshots

### WinCC 7.5 over OPC DA (CRL02)
![OPC DA flow](opcda-wincc-flow.png)

### WinCC 7.5 over OPC UA (SLL04)
![OPC UA flow](opcua-wincc-flow.png)

### WinCC 7.5 over OPC UA, two lines on one device (CGL03 & HNX03)
![OPC UA two lines](opcua-wincc-two-lines-flow.png)

### InTouch over DDE (CRL04)
![DDE flow](dde-intouch-flow.png)

### Siemens S7-400 direct (PKL02)
![S7 flow](s7-plc-flow.png)

---

## Tech stack

- **Node-RED** in Docker on edge PCs and Debian VMs (VirtualBox, bridged NICs into the PLC networks)
- **RabbitMQ** with the MQTT plugin, durable queues and a shovel to the central servers
- **OPC UA client**, **OPC DA client** (pure-JS DCOM), **DDE** (Windows), **S7** node packages
- **KEPServerEX** MQTT client driver for the live frontend
- NTP time sync to the plant time server, so timestamps are consistent across lines

## Author

**Ashraf Osama**, Automation Engineer

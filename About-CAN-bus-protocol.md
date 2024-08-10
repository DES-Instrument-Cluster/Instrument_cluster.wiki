# CAN
The Controller Area Network (CAN) bus protocol is a robust vehicle bus standard **designed to enable microcontrollers and devices to communicate with each other without needing a host computer**.

<img src="https://m.media-amazon.com/images/I/71Od8TOG8rL._SX522_.jpg">

_MCP2515 CAN Bus shield_

### Bus
A bus, in computing and digital technology, is an electronic pathway through which data can be transferred.

## Key Features of CAN Bus Protocol
1. **Robustness**: CAN bus is designed to operate reliably in harsh environments and can handle high levels of electromagnetic interference.
2. **Speed**: It supports high-speed communication (up to 1 Mbps) and real-time data transfer.
3. **Reliability**: It includes built-in error detection and fault confinement mechanisms to ensure data integrity.
4. **Multi-Master Capability**: Any device (node) can initiate communication with other nodes on the network, allowing for a decentralized network structure.
5. **Prioritization**: Messages are prioritized via an identifier, allowing high-priority messages to gain bus access quickly.

<img src="https://global.discourse-cdn.com/digikey/optimized/3X/c/5/c5c2eca9e7158ffe411affb698e988c6099384d6_2_690x479.png">
<img width=500 src="https://www.csselectronics.com/cdn/shop/files/twisted-can-bus-wiring-harness-high-low-green-yellow.svg?v=1633690039">
<img src="https://global.discourse-cdn.com/digikey/optimized/3X/d/a/da223f7d56cfa8b3de142334531dcf363a3226ae_2_690x298.png">

## Components of CAN Bus System:
1. **Nodes**: Each device connected to the CAN bus (e.g., sensors, actuators, microcontrollers).
2. **Bus**: The physical medium (typically twisted-pair cables) that carries the signals between nodes.
3. **Controllers**: The CAN controller interface, which manages the sending and receiving of messages.
4. **Transceivers**: Convert the digital signals from the CAN controller to the differential signals used on the CAN bus.

## CAN Bus Communication:
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/54/CAN-bus-frame-with-stuff-bit-and-correct-CRC.png/880px-CAN-bus-frame-with-stuff-bit-and-correct-CRC.png">

1. **Frames**: Communication is carried out in frames (or messages), and there are four types:
    - **Data Frame**: Contains the actual data to be transmitted.
    - **Remote Frame**: A request for data from another node.
    - **Error Frame**: Signals an error in the communication.
    - **Overload Frame**: Used to inject a delay between data or remote frames.
2. **Message Structure**:
    - **SOF (Start of Frame)**: Marks the beginning of the message.
    - **Identifier**: Indicates the priority of the message.
    - **Control Field**: Contains the DLC (Data Length Code) which specifies the number of data bytes.
    - **Data Field**: Contains up to 8 bytes of data.
    - **CRC (Cyclic Redundancy Check)**: Used for error detection.
    - **ACK (Acknowledgement)**: Confirms receipt of the message.
    - **EOF (End of Frame)**: Marks the end of the message.
3. **Arbitration**: When multiple nodes attempt to send messages simultaneously, the node with the highest priority message (lowest identifier value) wins arbitration and gets to transmit.

## Error Handling in CAN Bus:
1. **Error Detection**: Several error detection mechanisms are used:
    - **Bit Monitoring**: Each transmitter compares the transmitted bit with the received bit.
    - **Bit Stuffing**: A bit of opposite polarity is inserted after five consecutive bits of the same polarity to avoid synchronization errors.
    - **Frame Check**: Ensures the correct format and structure of the frame.
    - **ACK Errors**: Occur if the transmitter does not receive an acknowledgment.
    - **CRC Check**: Ensures data integrity.
2. **Error Signaling**: When an error is detected, an error frame is transmitted to alert all nodes.
3. **Fault Confinement**: Nodes have error counters that track errors; nodes can become error-passive or bus-off if they encounter too many errors, preventing a faulty node from disrupting communication.

## CAN Protocol Versions:
1. **Classical CAN**: The original CAN protocol, supporting data rates up to 1 Mbps with a maximum of 8 bytes of data per frame.
2. **CAN FD (Flexible Data-Rate)**: An enhanced version that allows for data rates higher than 1 Mbps and supports a data payload of up to 64 bytes per frame.

## Applications of CAN Bus:
1. **Automotive**: Widely used in modern vehicles for communication between electronic control units (ECUs) such as engine control, transmission, airbags, antilock braking systems, and infotainment.
2. **Industrial Automation**: Used for connecting various control devices and sensors in industrial environments.
3. **Medical Equipment**: Provides reliable communication between different modules in medical devices.
4. **Marine and Aerospace**: Ensures reliable and robust communication in harsh environments.

## Advantages of CAN Bus:
1. **Reduced Wiring**: Minimizes the amount of wiring needed, reducing weight and cost.
2. **Fault Tolerance**: Handles errors gracefully and maintains communication integrity.
3. **Flexibility and Scalability**: Easily add or remove nodes without significant changes to the system.
4. **Real-Time Capabilities**: Supports real-time data transmission with prioritization.

## CAN Controller Error States
![image](https://github.com/user-attachments/assets/7d7524b0-0106-4590-8deb-ccab84f0bf96)
1. ERROR-ACTIVE:
- The CAN controller has detected some errors but is still able to send and receive messages normally. In this state, when an error is detected, the controller sends an active error flag to the network.
- The error counters (Transmit Error Counter or Receive Error Counter) are below 128. The controller remains fully active on the bus, participating in network communication and trying to correct any detected errors.
2. ERROR-PASSIVE:
- The CAN controller has detected a higher number of errors, indicating potential problems on the network. In this state, the controller behaves more cautiously, sending passive error flags when errors are detected.
- The error counters are between 128 and 255. The controller is still on the bus but participates less actively in communication to avoid causing further issues.
3. BUS-OFF:
- The CAN controller has detected a critical level of errors and has effectively disconnected itself from the CAN bus. In this state, the controller no longer participates in bus communication.
- The error counters have exceeded 255. Once in this state, the controller requires a reset or reinitialization to rejoin the network.

# References
https://en.wikipedia.org/wiki/CAN_bus

https://www.csselectronics.com/pages/can-bus-simple-intro-tutorial

https://forum.digikey.com/t/overview-of-the-can-bus-protocol/21170

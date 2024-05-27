A WebSocket frame is the basic unit of communication in the WebSocket protocol, encapsulating the data being transmitted between the client and the server. The frame structure is designed to be lightweight and efficient, making it suitable for real-time applications. Here’s a detailed breakdown of a WebSocket frame:

### WebSocket Frame Structure
**A WebSocket frame consists of the following components:**

* **FIN (1 bit)**: Indicates if this is the final fragment in a message. If 1, this frame is the final fragment. If 0, more frames will follow.
* **RSV1, RSV2, RSV3 (1 bit each)**: Reserved bits for future extensions. Normally, they should be set to 0 unless an extension defines otherwise.
* **Opcode (4 bits)**: Defines the type of frame and its purpose. Common opcodes include:
  * **`0x0`**: Continuation frame
  * **`0x1`**: Text frame
  * **`0x2`**: Binary frame
  * **`0x8`**: Connection close frame
  * **`0x9`**: Ping frame
  * **`0xA`**: Pong frame
* **Mask (1 bit)**: Indicates if the payload data is masked. Clients must mask payload data (set to 1), and servers should respond with unmasked data 
                    (set to 0).
* **Payload Length (7 bits, 7+16 bits, or 7+64 bits):** Indicates the length of the payload data. If the length is:
  * 0-125: The payload length is the value itself.
  * 126: The following 2 bytes represent the payload length.
  * 127: The following 8 bytes represent the payload length.
* **Masking Key (32 bits):** Present only if the Mask bit is set to 1. Used to unmask the payload data.
* **Payload Data:** The actual data being transmitted. It may be masked or unmasked depending on the Mask bit.

## Detailed Frame Layout

Here is a more detailed look at the frame layout, broken down into individual components:

![image](https://github.com/Siam777/basic-websocket/assets/48563560/83c6b815-8c10-49ba-a025-42657acc34ea)

**Example**
Here’s an example of a WebSocket frame in hexadecimal format:

![image](https://github.com/Siam777/basic-websocket/assets/48563560/a85cc064-5075-4162-b63e-49fcbe871bb4)

* Binary of 81: **10000001**
* Binary of 85: **10000101**

![image](https://github.com/Siam777/basic-websocket/assets/48563560/23334ed6-fbef-4349-ab91-4ec9705d9d8a)

To unmask the payload, XOR each byte of the masked data with the corresponding byte of the masking key, repeating the key as necessary.

## WebSocket Frame Operations
* **Fragmentation**: Large messages can be broken into smaller frames, with the first frame indicating the start, intermediate frames indicating 
    continuation, and the final frame indicating the end of the message.
* **Control Frames**: Used for control purposes (e.g., connection close, ping, pong). These frames can be interjected between data frames.
* **Masking**: Payload data sent from the client to the server must be masked to prevent certain types of attacks. The server un-masks the data using the masking key.

## Key Points

  * **Efficiency**: Small frame headers make WebSocket frames more efficient compared to HTTP headers.
  * **Flexibility**: Supports both text and binary data, making it versatile for various applications.
  * **Real-Time Communication**: Suitable for applications requiring real-time data exchange due to its full-duplex nature and low latency.


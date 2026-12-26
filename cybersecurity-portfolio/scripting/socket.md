# Python Socket Scripting — Following Server Instructions

| Item | Details |
| --- | --- |
| Lab | Python socket client that follows instructions from a server |
| Tools | Python (`socket` module) |
| Skills demonstrated | Creating a TCP socket, sending an HTTP request by hand, receiving data in chunks, parsing server instructions, handling connection errors |

## Objective

Connect to a server with a Python socket, send an HTTP request, and follow the instructions the server sends back. Each instruction gives an operation, a number, and the next port to connect to. The script keeps a running value until the server says to stop.

## Tools Used

- Python with the built-in `socket` module

## What I Did

1. Learned the basic socket steps: create a socket, connect to the server IP and port, send data, and receive the response.

![Python code creating a socket and connecting to a server on port 80](../../cyber-security-101/assets/Pasted%20image%2020260817165502.png)

*Figure: The basic connection code — `import socket`, `s = socket.socket()`, and `s.connect(("10.48.x.x", 80))`. The notes explain that `socket.socket()` creates a socket, `10.48.x.x` is the server IP, `80` is the HTTP port, and `connect()` establishes a TCP connection.*

![Python code sending an HTTP GET request over the socket](../../cyber-security-101/assets/Pasted%20image%2020260817165513.png)

*Figure: Sending data with `s.send(b"GET / HTTP/1.1\r\nHost: 10.48.x.x\r\n\r\n")` — a hand-written HTTP GET request.*

![Python code receiving and printing the server response](../../cyber-security-101/assets/Pasted%20image%2020260817165542.png)

*Figure: Receiving data with `response = s.recv(4096)` and printing it with `print(response.decode())`.*

2. Checked what the socket options mean. `AF_INET` means IPv4, and `SOCK_STREAM` means TCP.

![Explanation that AF_INET means IPv4](../../cyber-security-101/assets/Pasted%20image%2020260817165556.png)

*Figure: `s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)` tells Python what kind of network connection you want. `AF_INET` means IPv4.*

![Explanation that SOCK_STREAM means TCP](../../cyber-security-101/assets/Pasted%20image%2020260817165608.png)

*Figure: `SOCK_STREAM` means TCP. TCP gives a reliable connection where data is delivered in order, so `socket.SOCK_STREAM` means "use TCP".*

3. Wrote the full script. It starts at port 1337 on `10.48.144.244` with `value = 0`, then loops:
   - Connect to the current port and send an HTTP GET request.
   - Receive the response in 4096-byte chunks until no more data arrives.
   - Take the last line of the response and print it.
   - If the last line is `STOP`, print the final value and break.
   - Otherwise, split the line into `operation`, `num`, and `port`. If the port is `9765`, print the value and break.
   - Apply the operation (`add`, `subtract`, `multiply`, or `divide`) to the running value, then connect to the new port and repeat.
   - If the connection is refused, retry. Other errors are printed and raised.

```python
import socket

port = 1337
targetip = "10.48.144.244"
value = 0

while True:
    try:
        s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        s.connect((targetip, port))
        s.send(b"GET / HTTP/1.1\r\nHost: 10.48.144.244\r\n\r\n")
        data = b""

        while True:
            chunk = s.recv(4096)

            if not chunk:
                break

            data += chunk

        lastline = data.decode().split("\n")[-1]
        print(lastline)

        if lastline == "STOP":
            print(value)
            s.close()
            break

        operation, num, port = lastline.split()

        if port == "9765":
            print(value)
            s.close()
            break

        num = int(num)
        port = int(port)

        if operation == "add":
            value = value + num

        elif operation == "subtract":
            value = value - num

        elif operation == "multiply":
            value = value * num

        elif operation == "divide":
            value = value / num

    except ConnectionRefusedError:
        pass

    except Exception as e:
        print(e)
        raise
```

## Findings

- The server controls the flow. Each response ends with an instruction line containing an operation, a number, and the next port.
- The script stops in two cases: the last line is `STOP`, or the next port given is `9765`. In both cases it prints the final value.
- The response may arrive in pieces, so the script keeps receiving 4096-byte chunks until the server sends nothing more.
- A refused connection does not crash the script. It retries, which handles the next port not being ready yet.
- The notes contain the script only. The final printed value is not shown in the screenshots, so it is not recorded here.

## Skills Demonstrated

- Creating an IPv4 TCP socket with `AF_INET` and `SOCK_STREAM`.
- Sending a hand-written HTTP request over a raw socket.
- Receiving a full response in chunks.
- Parsing text instructions and updating state in a loop.
- Handling `ConnectionRefusedError` so the script can retry.

## What I Learned

- `AF_INET` means IPv4 and `SOCK_STREAM` means TCP, which delivers data reliably and in order.
- An HTTP request can be sent as plain text over a socket — no browser or library is needed.
- When a server gives step-by-step instructions, a loop that reads, parses, and acts on each instruction can follow them automatically.

## Conclusion

The script connects to the server, reads each instruction, updates the running value, and moves to the next port until the server says `STOP` or gives port `9765`. The final value was not captured in the notes.

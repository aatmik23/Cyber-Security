# Tcpdump Displaying Packets

## Objective

To change how Tcpdump displays packets: quick output, link-level headers, ASCII data, and hex data.

## Tools Used

- Tcpdump
- Capture file: `traffic.pcap`

## What I Did

1. Noted the display options:
   - `-q`: Quick output; print brief packet information.
   - `-e`: Print the link-level header.
   - `-A`: Show packet data in ASCII.
   - `-xx`: Show packet data in hexadecimal format, referred to as hex.
   - `-X`: Show packet headers and data in hex and ASCII.
2. Ran Tcpdump with `-e` on the capture to include the MAC addresses in the output:

![Terminal showing tcpdump with the -e option on ARP traffic](../../assets/Pasted%20image%2020260805004018.png)

*Figure: `tcpdump -r traffic.pcap -e arp` showing the link-level header with a broadcast destination.*

## Findings

- To include the MAC addresses in Tcpdump output, add `-e`. The output showed the source MAC `52:54:00:7c:d3:5b` sending to Broadcast.
- For shorter output lines, use quick output with `-q`. It shows the timestamp, along with the source and destination IP addresses and source and destination port numbers.
- ASCII codes represent text. With `-A`, all the bytes are mapped to English letters, numbers, and symbols.
- The display options are used on their own. Do not combine them with `and` in the filter expression.

## What I Learned

- `-e` adds MAC addresses, `-q` shortens each line, and `-A`, `-xx`, and `-X` show the packet data itself.

## Conclusion

Display options control how much of each packet Tcpdump prints, from a one-line summary to the full data in ASCII or hex.

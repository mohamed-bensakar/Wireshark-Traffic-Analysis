# Reproduce the Captures

Capture only on networks and devices you own or are allowed to test.

## DNS and TCP

1. Open Wireshark and start capturing on your active interface.
2. In a Windows terminal, clear the DNS cache:
   ```text
   ipconfig /flushdns
   ```
3. Open a website in the browser, then stop the capture.
4. Apply the `dns` filter and note an address from a response.
5. Filter on that address to find its handshake, for example `ip.addr == 172.64.148.235`.

## SSH

1. Start a virtual machine that runs an SSH server.
2. Capture on the virtual adapter, such as VMware VMnet8.
3. Connect:
   ```text
   ssh <user>@<vm-address>
   ```
4. Run a command, exit, stop the capture and apply the `ssh` filter.

## Useful display filters

| Filter | Shows |
|---|---|
| `dns` | All DNS traffic |
| `dns.flags.response == 1` | DNS responses only |
| `tcp.flags.syn == 1` | The first two handshake packets |
| `tcp.stream eq 0` | One whole TCP conversation (change the number) |
| `tls.handshake.type == 1` | TLS Client Hello packets |
| `ssh` | Packets decoded as SSH |
| `tcp.port == 22` | The full SSH connection, including its handshake |

## Before publishing a screenshot

Check the packet list, the details pane **and the hex view** for MAC addresses, public IPv6 addresses, names and sites you prefer to keep private.

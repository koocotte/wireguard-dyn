# wireguard-dyn
Update peer IP of a running wireguard connection when DNS is updated 

## Abstract

When starting a [Wireguard](https://www.wireguard.com/) link to a peer
server under Linux, peer address is resolved once at startup.  If you do not
have a fixed IP address for the peer, the link will stop working when the
address change.

This script check if the IP used by the link is the same as the DNS return.

## Requirement 

This script is written with minimum dependancies.  You must have both
/usr/bin/perl and /usr/bin/wg installed (packages named perl-base and
wireguard-tools under Debian).

You also need to have a working dynamic DNS that update a DNS record when
the IP address is updated.

## Usage

Add the following command in a crontab (must be lanched by root):

`/path/to/wgupdate PEER1 [PEER2 [PEER3 [...]]]`

where each peer is a string with 4 values separated with a colon:

`if:host:port:peerkey`

 - **if**: Interface name (get it using ̀ ip link`, usually wg0)
 - **host**: The FQDN of the remote peer, this is the dynamic address that
   is sometime updated
 - **port**: The remote peer port to connect
 - **peerkey**: The publickey of the remote peer (a big base64 string)

You can get `if`, `port` and `peerkey` in the output of the `wg show`
command.

Add as many parameter as you have dynamic-peers.

## Debug

Run with DEBUG defined to have verbose output:

```sh
root@myserver:~# DEBUG=1 ./wgupdate wg0:my.dynhost.org:1234:fJ6xxxnAg=
=== start parameters ===
interface wg0 peer fJ6xxxnAg= endpoint my.dynhost.org:1234
=== end parameters ===
        1: interface: wg0
Reading peer wg0
        2:   public key: fJ6xxxnAg=
        3:   private key: (hidden)
        4:   listening port: 13357
        5:
        6: peer: fJ6xxxnAg=
Reading peer fJ6xxxnAg=
        7:   preshared key: (hidden)
        8:   endpoint: 10.1.2.3:1234
Reading endpoint 10.1.2.3:1234
Checking IP address for my.dynhost.org
        my.dynhost.org = 10.1.2.3
Peer is OK
        9:   allowed ips: ::/0, 0.0.0.0/0
        10:   latest handshake: 2 minutes, 56 seconds ago
        11:   transfer: 9.31 MiB received, 58.04 MiB sent
        12:   persistent keepalive: every 59 seconds
```

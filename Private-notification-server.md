# Private Notification Server

Right now, sparkleshare uses a public IRC server to co-ordinate changes between separate instances. There are two main objections to this; first that information is being ‘leaked’ (client IP addresses, activity information, etc.) and also that IRC is a slightly questionable protocol for this (not everyone’s firewall will let it though, it has a large security surface, etc.) – in particular, running a private IRC server is not for the faint of heart.

IRC systems also have “linked servers” which can split, and Sparkleshare itself has a fallback “polling” mode. Both of these error conditions can create a scenario where users are partitioned from each other. The polling fallback is a session-permanent partition, which is bad, and although the IRC partition would self-heal once the link comes back, the intervening notifications would be lost.

It’s not massively crucial that any system be highly reliable – missing the occasional notification is not fatal – and there is certainly no need to receive every notification (e.g., if there are three updates in a few seconds, realistically you only care about receiving the last one).

## Requirements

There are a number of different ways of doing this, but what we want to optimise for are:

* ease of use. Should be easy to set up and administer, ideally on some forms of shared hosting.
* low overhead. The system should be event-driven and not burdensome in terms of memory/cpu time.

Ideally, we'd also like a one-size-fits-all solution: although it would be possible to back-end to several different mechanisms, we don’t want to go down some rabbit hole of configuration possibilities.

## Options

* XMPP. Essentially a perfect solution, running XMPP servers is quite complex. Bit over-engineered for this. [T]
* RabbitMQ. More low-level than XMPP, would be more complex to write. Complex to admin. [T]
* 0MQ. Again low-level, but small and sexy. Not broadly deployed yet. [T]
* COMET. Could write something in PHP, uses standard HTTP ports. Pretty massive overhead though.
* Websockets. Ideal. No-one supports it though.
* IRC. Complex to admin security-wise. [T]
* UDP punching. Firewall issues well-known, STUN method widely reliable. Would need custom server, but would be nice and simple.
* WebDAV Maybe not ideal (pull), but querying information about modification date should suffice and HTTP on port 80 should not pose a problem for firewalls.

Options marked with [T] rely on TCP sockets on ports that may not be open, particularly in a corporate context.

## Protocol

It should be clear that this wouldn’t be an information backchannel of any sort: it’s just essentially a semaphore to indicate that the git repo should be pulled. Only one “variable” might be needed on the send side (the name of the repo – some opaque string unique per-private instance), and no variables are needed on the client side, only the presence of the message. Potentially, a monotonically increasing integer (going up with each commit) being sent could be useful – where needed this could also be sent in keep-alive packets which would mitigate any problems with lost messages as well as keeping firewalls happy.

Clients could be simply receive-only. Servers could generate events with post-commit (or similar) hooks, which would be a nice reliable way of ensuring the data is really there before the signal goes out. This would mean that there would need to be some simple way of plugging the system into the server-side, though.

A tweak on the protocol might be to think about how a client would function connected to a server with multiple shares. Ideally you want to be able to receive events from any of those shares on a single channel; this would require a couple more “variables” in order to differentiate events about different shares, and would be easier to implement with some systems than others.

###git server based protocol
The git server could have a post commit hook that pushes a notification to the clients. Something similar to [[https://git.wiki.kernel.org/index.php/Interfaces,_frontends,_and_tools#git-notify]]
This would be really nice because it would allow all sparkleshare clients to respond to repo changes caused by a push from anywhere. This seems to be a good solution for a self hosted git-server. Does gitorius or github support anything like this? (Question: How do you solve the main issue: contacting clients behind a NAT or firewall?)

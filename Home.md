h1 Protocol description

Farcall sends and receives data structures, which we will format in `{json: 'notation'}`. The format of the data package that conveys our structures, which we will call _packets_, does not matter. This gem, for example, supports
JSON and [BOSS](https://github.com/sergeych/boss_protocol), and you can easily implement it with XML, YAML and whatever else.

The protocol is symmetric: each party can issue commands and answer on them with some return data or error report.

Each packet hash a serial number that starts from 0 and counts up on each side: `{serial: 0,...}`. Each side counts own sent packets. If a party receives a packet with serial that is not exactly equal to last received serial or 0, the connection is considered lost.

There are only two types of packets: one to issue remote call request, and another to provide result of the remote command invocation. Fairly simple.

h2 Command packet

Is used to request execution of a named command on the remote party

```
{ serial: number, cmd: 'command_name', args: [], kwargs: {} }
```

Command name could be any string.

Args is the the array of arguments, the only type that languages like C, Java and like supports. Kwargs are keyword arguments, which are happily used in Ruby, Python and other human languages. Farcall let grow both. It is recommended that in the machine languages which have no kwargs, pass it as the only or the last argument to method call.

To be continued...







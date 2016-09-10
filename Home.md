Welcome to the NTRDMA-PingPong wiki!

This program made a few changes to the ibv_rc_pingpong code to make testing of ibv more flexible.

1. It supports a switch to use a global buffer/mr or multiple buffers/mrs for each QP.
2. It does not make assumption about the last argument being the server name.
3. It can turn random PSN on or off.
4. The server is multi-threaded. It does not quit and continues to accept new clients' connections.
5. It calls query_device and query_port, and checks port states before allocating pd.

The updated usage message is as follows:

Usage:
  NTRDMA-PingPong/pp               start a server and wait for connection
  NTRDMA-PingPong/pp -b <host>     connect to server at <host>

Options:
  -o, --sbuffer              use a single buffer on each connection
  -b, --server=<server>      connect to the server <server>
  -p, --port=<port>          listen on/connect to port <port> (default 18515)
  -d, --ib-dev=<dev>         use IB device <dev> (default first device found)
  -i, --ib-port=<port>       use port <port> of IB device (default 1)
  -s, --size=<size>          size of message to exchange (default 4096)
  -m, --mtu=<size>           path MTU (default 1024)
  -r, --rx-depth=<dep>       number of receives to post at a time (default 500)
  -n, --iters=<iters>        number of exchanges (default 1000)
  -l, --sl=<sl>              service level value
  -e, --events               sleep on CQ events (default poll)
  -a, --random               use random value for PSN when connecting (default 0)
  -g, --gid-idx=<gid index>  local port gid index


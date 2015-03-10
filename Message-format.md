The chat protocol is done by sending over JSON encoded variable length messages.

# Message types
## Login
Client

    {
       type  : 'login',
       user  : '<user>',
       auth  : '<auth-code>',
    }

Server

    {
       type  : 'login',
       reply : 'approved/declined',
    }

## Status messages
Client

    {
       type  : 'presence',
       status: 'hidden/busy/free/online',
    }

Server

    {
       type  : 'presence',
       user  : '<user>',
       status: 'hidden/busy/free/online',
    }

## 
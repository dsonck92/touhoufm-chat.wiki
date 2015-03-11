The chat protocol is done by sending over JSON encoded variable length messages.

# Message types
## Login
Client

    {
       type  : 'login',
       user  : '<user>',
       auth  : '<auth-code>',
    }

The general login procedure. A user needs to present it's authentication code which is retrieved from the site from /wp-content/plugins/touhou.fm-plugin/authtoken.php

Server

    {
       type  : 'login',
       reply : 'approved/declined',
    }

The server reply upon success (`approved`) or failure (`declined`)

## Status messages
Client

    {
       type  : 'presence',
       status: 'hidden/busy/free/online',
    }

Sent to the server to indicate the users presence, whether he/she is `online`, `free`, `busy` or `hidden`

Server

    {
       type  : 'presence',
       user  : '<user>',
       status: 'hidden/busy/free/online',
    }

Sent to the client to inform changes for a "friend" or the person him/herself.

## Set meta-information
! Warning, some meta fields are associated with the site and will overwrite the settings set online

Client

    {
       type  : 'meta',
       meta  : [
          {
            field: '<field>',
            value: '<value>',
          },
          ...,
               ],
    }

Server

    {
       type  : 'meta',
       user  : '<user>',
       meta  : [
          {
            field: '<field>',
            value: '<value>',
          },
          ...,
               ],
    }

## Request information

Client

    {
       type  : 'query',
       what  : [
          <query-requests>,
          ...,
               ],
    }

### Presence

    {
       request: 'presence',
       who    : '<user>,@<group>',
    }

### Meta information

    {
       request: 'meta',
       who    : '<user>',
       what   : ['<field-name>',...],
    }

## Message sending

Client

    {
       type  : 'message',
       destination: '<user>/@<group>',
       body: [
          <message-parts>
       ],
    }

Server

    {
       type  : 'message',
       source: '<user>/@<group>',
       body: [
          <message-parts>
       ],
    }

### Message parts
Simple chat messages

    {
       format: 'chat',
       text  : '<message body>',
    }

Used for sending simple, not marked up text

    Hi, how are you today? Care for some RP?

RP: story

    {
       format: 'story',
       text  : '<paragraph>',
    }

Indicates that this piece is a story describing various events.

    As the sun set, Sakuya cleaned the main room in the SDM

RP: self

    {
       format   : 'self',
       text     : '<action text>',
       character: ['<self>',...],
    }

Indicates an action on a person

    *Sakuya* felt it was rather quiet tonight

RP: dialogue

    {
       format   : 'dialogue',
       text     : '<speech>',
       character: ['<self>',...],
    }

Indicates a line of speech said by a person

    Sakuya: I wonder where Remi and Flan are tonight.

RP: thought

    {
       format   : 'thought',
       text     : '<thought>,
       character: ['<self>',...],
    }

Indicates a thought of a person

    Sakuya ~ I guess they are still outside, it is lovely weather after all

RP: mood

    {
       format   : 'mood',
       text     : '<mood>',
       character: ['<self>',...],
    }

Describes a feeling of a person

    Sakuya felt a bit lonely

RP: Onomatopoeia

    {
       format   : 'Onomatopoeia'
       text     : '<onomatopoeia>'
    }

Used to indicate sounds

    * Knock knock *

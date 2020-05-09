# MSN Chat Channel Modes

## IRC5

The following channel modes were found in MSNChat30.ocx

```javascript
enumChannelMode = {
  cmNone =       0;
  cmPublic =     0;
  cmPrivate =    1<<0; // +p
  cmHidden =     1<<1; // +h
  cmSecret =     1<<2; // +s
  cmModerated =  1<<3; // +m
  cmNoExtern =   1<<4; // +n
  cmTopicOp =    1<<5; // +t
  cmInvite =     1<<6; // +i
  cmKnock =      1<<7; // +u
  cmNoWhisper =  1<<8; // +w
  cmRegistered = 1<<9; // +r
  cmService =    1<<10;
  cmAuthOnly =   1<<11; // +a
  cmCloneable =  1<<12; // +d
  cmClone =      1<<13; // +e
  cmAuditorium = 1<<14; // +x
  cmNoFormat =   1<<16;

  cmCreateOnly = 1<<28;
}
```

## IRC6 or IRC7

The channel modes +g (filter) and +g (guest mode) was added in IRC6 or IRC7.

The filter mode was able to be read by any user, but could only be set by hosts and above.
When the filter was enabled, a user trying to send a message to the channel containing profanity (as pre-determined by MSN) would receive a numeric reply indicating the message had not been sent.

The guest mode, also known as OnStage mode due to it's extensive usage in the OnStage channels, was able to be read by any user, but could only be set by Sysops and above.
When guest mode was enabled, the client would show a second window where users could submit a message using the ESUBMIT command and receive messages using the EPRIVMSG command.

## IRC8

The channel mode +S (Subscriber) was added in IRC8

When the subscriber mode was set, the chat server would allow only paid subscribers to send messages to the channel. This was part of MSN's attempt to make MSN Chat subscription only.
The Subscriber mode could be read by users and set by >= Sysops
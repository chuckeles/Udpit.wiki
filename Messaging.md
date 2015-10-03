# Messaging

This is the process which makes the message get from the source to the destination.

## Input

It all starts with the user entering a message and pressing the send button. The `MainForm` receives the request and lets the `Udper` know. It gives the `Udper` the message string and tells it to send the message.

## Fragmentation

The `Udper` receives the message string. It then tells the `Fragmenter` to fragment the message according to the maximum fragment size.

The `Fragmenter` receives the message string
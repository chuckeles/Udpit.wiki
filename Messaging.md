# Messaging

This is the process which makes the message get from the source to the destination.

## Input

It all starts with the user entering a message and pressing the send button. The `MainForm` receives the request and lets the `Udper` know. It gives the `Udper` the message string and tells it to send the message.

## Fragmentation

The `Udper` receives the message string. It then tells the `Fragmenter` to fragment the message according to the maximum fragment size.

The `Fragmenter` receives the message string.

Firstly, it converts this string to a byte array. It then generates a message ID (as per the [specification](https://github.com/chuckeles/Udpit/wiki/Protocol)). After that, it computes the number of fragments it will be required to send the whole message. Lastly, it creates all the fragments (the first fragment [is different](https://github.com/chuckeles/Udpit/wiki/Protocol)) and returns the list of them back to the `Udper`.

## Sending

The `Udper` takes the fragment list and sends every fragment to the destination.
# Protocol

Here's how the messages Udpit sends and receives look.

## Rules

The messages are separated into fragments. Each message has a unique ID and the number of fragments. Each fragment has a number. The first fragment of the message also has the user's name. Every fragment has a part of the message.

## Fragment

Using these rules, here's how each fragment should look like:

- **6 bytes** for the message ID
 - the ID is made of the date and time the message was sent
 - 1 byte for each number (the year is just the last 2 numbers, e. g. 2015 = 15)
 - year-month-day-hour-minute-second
 - this allows no more than one message to be sent in a second

- **2 bytes** for the number of fragments

- **2 bytes** for the fragment number

- if this is the first fragment, **32 bytes** for the name
 - this allows the name to be 16 characters at maximum

Therefore, fragment header has a size of **10 bytes**. The first fragment also has the user's name, so it's header's size is **42 bytes**.

The rest of the fragment is a part of the message.
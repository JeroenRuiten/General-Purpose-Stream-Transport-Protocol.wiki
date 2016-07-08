Welcome to the General-Purpose-Stream-Transport-Protocol wiki!

This protocol is build to support other protocols. It handles framing, error detection and handler callbacks.

This system is for people who wants scalable and failure proof communication between 2 microcontrollers or a computer and a microcontroller.

You can add new data sets for communication without having to change your whole protocol. You can do this by adding a handler to another unused channel and send the new data over that channel. This channel is also called a handler port.

A handler is nothing more then a function which accept a fixed amount of augments in your main program.

It also doesn't hang your main program if it sends or receives anything. This is done by doing just a little bit of work every time it loops.

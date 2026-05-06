Taken from the [article](https://javarevisited.substack.com/p/designing-message-queues-from-first) on MessageQueue design and implementation by Sahil Sarwar

### L0 - Starting out by designing a toy message queue

#### Requirements
1. The message must exist, regardless of it's meaning
2. A place to store the message
3. A way to retreive the message

#### Actors

1. Producers – put messages in
2. Consumers – take messages out
3. Queue – holds the messages

#### DataStructure

Queue - [msg1, msg2, msg3] : FIFO

#### Assumptions

Once a consumer takes a messages out, it's done. No tracking/retries.

#### Operations

1. enqueue (publish) - add a message to the queue - producer.append(msg)
2. dequeue (consume) - read the message from the queue - consumer.pop_front()

TBC

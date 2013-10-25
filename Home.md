The Excitement Open Platform (EOP) is an open source software platform containing state-of-the-art algorithms for recognizing entailment relations between two portions of text: _given two text fragments, one named text and the other named hypothesis, the task consists in recognizing whether the hypothesis can be inferred from the text._  EOP is written in Java and is a main product of the EXCITEMENT project (http://www.excitement-project.eu/).


##### Architecture

EOP's architecture is designed to be efficient and extendable. Highlights include:

    Java API with source code
    multi-lingual models (i.e. English, German, Italian)
    trainable with new sample data
    n-best output with statistical confidence estimates;
    online training (learn-a-little, tag-a-little);
    thread-safe models and decoders for concurrent-read exclusive-write (CREW) synchronization; and
    character encoding-sensitive I/O.



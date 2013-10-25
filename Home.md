The Excitement Open Platform (EOP) is an open source software platform containing state-of-the-art algorithms for recognizing entailment relations between two portions of text: _given two text fragments, one named text and the other named hypothesis, the task consists in recognizing whether the hypothesis can be inferred from the text._  EOP is written in Java and is a main product of the EXCITEMENT project (http://www.excitement-project.eu/).

#### Architecture

EOP's architecture is designed to be efficient, scalable and reusable. Highlights include:

    Java API with source code and unit tests;
    multi-lingual, multi-domain, multi-genre models;
    training with new data for new tasks;
    n-best output with statistical confidence estimates;
    online training (learn-a-little, tag-a-little);
    thread-safe models and decoders for concurrent-read exclusive-write (CREW) synchronization; and
    character encoding-sensitive I/O.



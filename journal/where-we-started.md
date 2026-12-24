# Where we started and where we’re going

By Ruifei Yu

We could describe a change in a few sentences. AI could generate more code than we could reasonably read. How could we tell whether the software did what we meant?

There was an obvious temptation. Ask the AI to explain what it had written. Ask it to write the tests, too.

Suppose it had misunderstood one word in our request. The same misunderstanding could appear in the code, the explanation and every test. They could all agree.

We wanted a way to say what we would accept while the question was still small enough for everyone involved to understand.

## What should a person be able to read?

Imagine a device with two connections open. It receives a message closing one of them. A moment later, a message arrives on the other asking, in effect, “Are you still there?” Does the device owe a reply?

Someone who knows how the device should behave can answer that question without reading the code that manages its connections. We wanted that person to have a say in the rule the software would be checked against.

Here is one sentence from our reading of the [WebSocket standard](https://www.rfc-editor.org/rfc/rfc6455.html#section-5.5.2). A Ping asks the question. A Pong answers it.

> When an endpoint receives a ping, it must reply with a pong on that connection unless it has already received a close on that connection.

The words “on that connection” appear twice. Try crossing them out the second time. Could closing one connection now excuse silence on the other?

That is a design review you can take part in with a pencil.

## What should a compiler preserve?

We call this language Tramelume. It uses a limited set of English sentence patterns with precise meanings. Readability matters most to us at the moment someone needs to disagree.

An AI can help turn a discussion into a draft. The people who know the problem decide what they want to establish, read the draft and try to find a case where it says the wrong thing.

Once they agree on a reading, we compile it. The compiler turns the sentences into a structure that other software can use. In our example, the structure ties the Ping, the required reply and the exception to the same connection. A Close on the first connection cannot excuse silence on the second.

The distinction a reader can challenge on the page survives in the check. Given the same rules and evidence, the check can run again without asking an AI to interpret the words afresh.

## Where we want to go

We want that one readable account of the intended behaviour to remain useful throughout the life of a system.

Validation starts with the people who asked for the change. If the rule allowed silence on the second connection, would they accept it? A single example can reveal that we wrote down the wrong requirement.

Verification asks whether the implementation honours the agreed rule. A test could open two connections, close one and send a Ping on the other. We could check the reply against a decision we made before seeing the generated code.

Continuous monitoring asks whether the behaviour still holds after release. A monitoring tool would need to know which connection each event belongs to. If a log omits that detail, we want the tool to tell us what it cannot establish.

Today you can try one part of this in Studio with a prepared exchange. The reply matches. Did it also come as soon as was practical? Select “Try ‘sooner was practical’” and watch the second answer change from Unknown to No. The first answer stays Yes.

Connecting such checks to a running system is work for the tools that use the compiled structure. Studio lets you examine the reasoning behind a check.

The next time a small request produces a very large change, we want to be able to put two things side by side. Here is what we agreed the system should do. Here is the evidence of what it did.

[Change the evidence in Studio →](https://encrelume.org/write#liveCase) · [Read the reply rule · G52](https://encrelume.org/spec#G52)

---

[Entry 07 on Encrelume](https://encrelume.org/post-where-we-started) · [Journal index](README.md)

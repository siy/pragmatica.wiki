 # Introduction To Pragmatic Functional Java

The Pragmatic Functional Java (PFJ) is an attempt to define new idiomatic Java coding style. Coding style, which will completely utilise all features of current and upcoming Java versions. While this style can be used even with Java 8, with Java 11 it looks much more cleaner and concise. It gets even more expressive with Java 17 and benefits from every new Java language feature.

## Elements Of Pragmatic Functional Java

PFJ uses several concepts from Functional Programming and ideas from other languages. Each concept is considered as a useful tool, not an unbreakable dogma. Below each concept is reviewed in more details.

### Immutable Data
Just like any approach based on FP concepts, PFJ strongly encourages use of immutable data structures. Nevertheless, it always worth keep in mind, that local mutable state (for example, local variables inside function body) is 




Pragmatic Functional Java utilizes some well known functional programming concepts and few conventions. Together they form a base framework, which completely changes look and feel of Java code.

Base elements of the PFJ:
- Use of FP concepts for handling of special states such as missing values, error propagation and asynchronous processing
- Eliminate as much as possible `null` in the code


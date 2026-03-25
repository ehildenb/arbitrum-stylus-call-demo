Details
Skribe is a security fuzzing tool for Arbitrum Stylus smart contracts. This proposal focuses on significantly improving Skribe’s performance by incorporating a high-throughput, Rust-native greybox fuzzing engine, enabling faster vulnerability discovery and safer Stylus contract development.

Telegram

ehildenb

Twitter

https://x.com/rv_inc

What innovation or value will your project bring to Arbitrum? What previously unaddressed problems is it solving? Is the project introducing genuinely new mechanisms

Stylus enables developers to write high-performance smart contract components in Rust, but the surrounding security tooling ecosystem remains immature:

    Most existing fuzzers are Solidity-centric or EVM-focused
    Rust-native, coverage-guided fuzzing for Stylus is largely unavailable
    Slow fuzzing feedback loops increase audit costs and deployment risk
    Access to high-powered fuzzers (rather than just Foundry-style property-testing tools) remains limited, with users having to build their own greybox harnesses directly if that’s desired

This creates a clear gap in the Arbitrum ecosystem: limited access to high-powered fuzzing tools that go beyond Foundry-style property-tests.

What is the current stage of your project

    Current stage: Active development, and testing by us and users (functional MVP funded by Stylus sprint ARB tokens:

    https://github.com/runtimeverification/skribe)
    Status: Skribe currently supports fuzzing Stylus smart contracts from both Solidity and Rust, but performance and coverage efficiency are bottlenecks
    Why now: To aid Stylus adoption we need high-powered Stylus-native development tooling that’s comfortable to users. That means combining the ease-of-use of Foundry-like tooling with the power of greybox fuzzers and a seamless experience across both Rust and Solidity contracts.
    What: This grant seeks to cover one of two missing pieces/future work identified in the prior Stylus Sprint Grant, which is the access to faster coverage-guided greybox fuzzing.

Do you have a target audience? If so, which one

This is for application developers and security researchers looking to write secure code targeting Stylus (and Arbitrum One). The target is any experience level of developer, as we're wrapping up high-powered fuzzers into the intuitive Foundry-like interface. That means inexperienced developers can use it (simple Foundry-like interface), and more advanced security researchers can access the higher-powered features of libAFL directly too.

Do you know about any comparable protocol, event, game, tool or project within the Arbitrum ecosystem

    Kontrol is a verification tool we develop for Solidity contract formal verification.
    Medusa (a tool by ToB) submitted an application in the prior Stylus Sprint to build out support for Stylus.
    arbos-foundry (developed by iosiro) is a Foundry-clone that enables property-testing style fuzzing for Stylus smart contracts (with tests written in Solidity). It provides entry-level fuzzing this way, but not greybox coverage-guided fuzzing like we're proposing or the ability to write tests in Rust (as far as we can tell).

Have you received a grant from the DAO, Foundation, or any Arbitrum ecosystem related program or conducted any IRL like a hackathon or workshop

Yes, we received a grant in the prior Stylus Sprint about a year ago (wrapping up Feb 2026). Despite the grant being denominated in ARB, we continued to deliver the milestones of the prior grant, though we had to stretch them out as we needed to take engineers off of it because of the reduced price of ARB. We'd like to continue this work!

Have you received a grant from any other entity in other blockchains that are not Arbitrum

Yes, but not for this project. We have gotten funding for other open-source tools we build, and will be able to build on that expertise and code here.

What is the idea/project for which you are applying for a grant

There are two main performan

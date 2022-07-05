Welcome to the fieldfare wiki!

Fieldfare is a backend framework created to solve the data ownership problem. This is done using Distributed Hash Tables (DHTs) and re-creating the basic data structures (Lists, Sets and Maps) to use DHTs as their engine. This way, data can be stored anywhere, and since the Hash Tables use a cryptographic secure hashing algorithm (SHA), the data source does not need to be verified.

Instead of a central authority as the one used in classical systems, fieldfare uses the concept of "environment". An environment is a consensus network where all its participants can perform changes and verify each other's changes in a blockchain fashion. This is done using a Distributed Version Control scheme much like the one used in github to solve problems of sincronization os actions performed simutaneously, and pottentially concurrently, by all the hosts pertaining to the environment.

To dive deeper into these conecepts, please browse the source and do not hesitate to contact me. Fieldfare is a very young work in progress, the complete docs will be coming soon!
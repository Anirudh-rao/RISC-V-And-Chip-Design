# Exploring RISC V


## 1. About RISC-V
RISC processors – short for Reduced Instruction Set Computer - were first designed in the 1980s as an evolution of earlier designs.

In practice, the term RISC-V can refer to several different things depending on context:

1. The Instruction Set Architecture (ISA)
2. The community of users and developers of the ISA
3. RISC-V International, the organization that owns and maintains the ISA intellectual property
4. The hardware and IP products that are built on the ISA

As you can see, each of these things revolves around the ISA as the central component, but all of these things are RISC-V. In general, we use RISC-V in conversation to refer to the technology components – the ISA and its various specifications – while the other contexts are the RISC-V community, RISC-V International, and RISC-V hardware, respectively.

## 2. The RISC-V ISA and Community
ISA refers to the Instruction Set Architecture, an abstract model of a computer — in this case, a Reduced Instruction Set Computer (or RISC). The specification for this set of instructions is the 5th generation of RISC processors, which have been in development since the 1980s, thus we call it RISC-V.

Unlike technology developed by a privately owned company or consortium, RISC-V is developed by a community, a group of individuals and organizations who all contribute to the development of these specifications. Members of the community come from all walks of life — industry professionals, students, trainers, and anyone else with an interest in open technology and a willingness to learn more about it.

While all members have their own reason for participating, they all share a common interest in developing an openly available instruction set architecture specification and the ecosystem around it. This ecosystem is composed of a wide variety of elements:

1. Physical hardware: Processors, development boards, System-on-Chips (SoCs), System-on-Modules (SoMs), and other physical systems.
2. “Soft” IP processor cores that can be loaded into emulators, field-programmable gate arrays (FPGAs), or implemented in silicon.
3. The entire software stack, from bootloaders and firmware, up to full operating systems and applications.
4. Educational material including courseware, curricula, lesson plans, online courses like this one, tutorials, podcasts, lab assignments, and even books.
5. Services including verification, custom board design, and many more.

All of this community output is recognized on the RISC-V Exchange, an organized section on the RISC-V website that describes the ecosystem in terms of available hardware and software, services, learning materials, and discussion points.

## 3. The Importance of Open Source & Open Standards
RISC-V’s story begins at the UC Berkeley Parallel Computing Lab. To set the stage, we first discuss the importance of open source and open standards, as these directly apply to the development process and open licensing of the RISC-V ISA.

Technology does not persist in isolation, unless we are talking about exceptionally simple unconnected devices like a flashlight — and even there, we rely on international standards to connect the battery to the bulb. As our technical world has become more complex and more connected, global standards ensure that society may realize the profound benefits of interoperability from the inventor to the consumer.

Standards drive innovation at a base platform level from the standard threads on a machine screw to threads connecting silicon on a microprocessor. The setting of voluntary standards in engineering dates back more than a century. In the late 1980s through the 1990s, Tim Berners-Lee led a revolution to standardize the protocols we use on the internet (URL, HTML, HTTP, W3C), easily the biggest advance of technology utility in modern history. There are numerous examples that underpin the technology we rely on every day.

Advances in software and hardware standardization through global collaboration and consensus, as well as open source development and delivery of software and hardware design, has accelerated technical progress at an unprecedented global scale. The release of RISC-V to the open community, both for standardization and for ongoing improvement through open collaboration is at the core of RISC-V International. Without collaboration and open access to the RISC-V ISA and open extensions, the community risks fragmentation, forking, and the establishment of multiple standards.

As an Instruction Set Architecture, RISC-V itself is not “open source” in the same way that software is open, as an ISA is not made of source code. It is, however, an open specification, and it is released under a Creative Commons license. Other artifacts within RISC-V, such as software and compliance tests, use appropriate licenses (e.g. BSD and MIT) that retain the permissive original intent for RISC-V to be available to everyone.

## 4. History of RISC and Open ISAs
RISC stands for Reduced Instruction Set Computer, a computer architecture proposed in the early 1980s based on simplicity, as opposed to current microprocessors at the time, dubbed Complex Instruction Set Computers, or CISC. The RISC architecture was born in an academic environment, so the design strives for simplicity and efficiency, proposing a series of features that dramatically opposed the CISC philosophy, which was motivated by commercial interests at the time. RISC is the opposite of CISC in many ways. Usually, CISC CPUs have a few registers and lots of instructions, most of which have access to memory, whereas RISC CPUs have lots of registers and a very modest instruction set, with memory access restricted to a few Load and Store instructions.

Now, the distinction between a complex and a reduced instruction set is in the numbers: CISC instruction sets usually support lots of instructions, many performing complicated calculations for specific tasks, whereas RISC instruction sets have a modest number of simple, general-purpose instructions. As an example: Intel’s 80386 (the first 32-bit microprocessor) was launched in 1985 and supported over 150 instructions, whereas the RISC-V Base Integer ISA was released in 2010 and has only 40 instructions!

The RISC acronym was coined around 1980 by Prof. David Patterson at the University of California, Berkeley, whose work with Prof. John Hennessy at Stanford University yielded their celebrated books “Computer Organization and Design” and “Computer Architecture: A Quantitative Approach." Thanks to their work on the RISC architecture, they received the ACM A. M. Turing Award in 2017.

In many ways, the history of RISC is bound up with the history of MIPS processors. Both processor architectures have had great commercial success in different ways, although RISC architectures are arguably more likely to be recognized through some very popular designs, including Sun Microsystems’ SPARC line, DEC’s Alpha line, Intel’s i860 and i960 processors, and the ubiquitous ARM processors that inhabit billions of devices today from many silicon manufacturers. RISC-V is the latest iteration of this instruction set architecture.

Many RISC, MIPS, and other designs have been “open” to varying degrees. In 2005, Sun Microsystems opened the SPARC architecture, creating the OpenSPARC project under the GNU Public License (GPL). The OpenRISC project provides 32-bit and 64-bit cores through the OpenCores community under the Lesser GNU Public License (LGPL), which is somewhat less restrictive than the GPL. The MIPS architecture, owned by Wave Computing, was provided under an “open use” license in a pilot program that closed down in 2019. Even ARM, which previously showed its architecture only to paying licensees, has now partly opened its architecture to changes by its partners. All of these efforts work to balance the needs and aspirations of partners and stakeholders with the realities of the marketplace, international laws around intellectual property, and the historic momentum in the industry that keeps leading toward open source, open specifications, and open standards.

The takeaway is that opening up an Instruction Set Architecture is both a highly valuable effort and a very difficult task. It requires collaboration among many stakeholders, protection from patent trolls and other lawsuits, and a clear path toward ownership for anyone basing their livelihood on the outcome. RISC-V is succeeding wildly because of its dedication to a fully open architecture, the protection provided and agreed to by all members, and its full commitment to community.

## 5. RISC-V Origins: UC Berkeley Architecture Research
Prof. Krste Asanović and graduate students Yunsup Lee and Andrew Waterman started the RISC-V instruction set in May 2010 as part of the Parallel Computing Laboratory (Par Lab) at UC Berkeley, of which Prof. David Patterson was Director. The Par Lab was a five-year project to advance parallel computing funded by Intel and Microsoft for $10M over 5 years, from 2008 to 2013. It also received funding from several other companies and the State of California. The Chisel hardware construction language that was used to design many RISC-V processors was also developed in the Par Lab.

All the projects in the Par Lab were open source using the Berkeley Software Distribution (BSD) license, including RISC-V and Chisel.

The ISA specification itself, i.e., the encoding of the instruction set, was released with a permissive license (similar to the language of the BSD license) when the ISA tech reports were published., though the The actual tech report text (an expression of the specification) was later put under a Creative Commons license to allow it to be improved by external contributors, including the RISC-V Foundation.

No patents were filed related to RISC-V in any of these projects, as the RISC-V ISA itself does not represent any new technology. The RISC-V ISA is based on computer architecture ideas that date back at least 40 years. RISC processor implementations – including some based on other open ISA standards – are widely available from various vendors worldwide.

The worldwide interest in RISC-V is not because it is a great new chip technology. The interest is because it is a common free and open standard to which software can be ported, and which allows anyone to freely develop their own hardware to run the software. RISC-V International does not manage or make available any open source RISC-V implementations, only the standard specifications. RISC-V software is managed by the respective open source software projects.

Suggested reading: The original history article titled "RISC-V Genealogy".

## 6. DARPA Influence
After the invention of RISC-V, it was used by numerous companies, in many places. Countless projects used it, including research programs funded by the Defense Advanced Research Projects Agency (DARPA).

The UC Berkeley ASPIRE Lab succeeded the Par Lab, and was led by Krste Asanović. It lasted from 2013 to 2018 and led to the building of several RISC-V compatible microprocessors. It had funding from DARPA as well as from many companies.

Basic research funding to universities is largely for unrestricted research with permission to publicly disseminate the results. This contract is the standard model for U.S. federal grants to universities, and allows for results from the funded work to be published in the open literature and made accessible worldwide to the public at large. The government retains rights to use any technology developed in the research, but unless explicitly stated, does not restrict the technology.

A related DARPA photonics program predates RISC-V, and funded research at MIT in 2006. The research supported the development of integrated silicon photonics. Later stages of funding at MIT and Berkeley were used to build prototype chips, which included RISC-V cores as infrastructure to demonstrate the photonic links.

The ASPIRE Lab was funded by the DARPA Power Efficiency Revolution for Embedded Computing Technologies (PERFECT) program. The goal of the program was to develop revolutionary approaches as well as the technologies and techniques to provide the power efficiency required to enable embedded computing systems. Researchers used RISC-V based systems to demonstrate the ideas in that program.

In all of these funded projects, the RISC-V ISA specification and RISC-V open source cores were not contract deliverables. RISC-V was just the infrastructure separately developed to support the funded research.

While DARPA did not fund the original RISC-V ISA definition, DARPA funding played a significant role in its later development. The linked articles on the SSITH Voting Machine and DOD presentation by Linton Salmon detail some of the areas where DARPA research continues to support RISC-V.

DARPA funds a large set of programs around open-source hardware technology. However, RISC-V International (the current owner of RISC-V) has never had DARPA funding, nor pursued or received funding from any government.
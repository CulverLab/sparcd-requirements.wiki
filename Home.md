Welcome to the sparcd-requirements wiki!

## Overview
We are formalizing the [monolithic software](https://en.wikipedia.org/wiki/Monolithic_application)
referred to as SPARCd in an effort to document what it is, what it does, who uses it, as well as
who has an interest (aka: [stakeholders](https://en.wikipedia.org/wiki/Project_stakeholder)).

The original SPARCd software was written in [Fortran](https://en.wikipedia.org/wiki/Fortran) and
subsequently migrated to, with enhancements, to [Java](https://en.wikipedia.org/wiki/Java_(programming_language)).
A start was made to migrate the Java app to the Browser which had the effect of showing how
monolithic and complex the application was. Moving off Java has led to this current effort, working
to break apart the application into focused, meaningful components while being mindful of keeping and/or changing
features to address identified needs.

A series of documents are being written to define and clarify the various needs of the SPARCd users and
stakeholders. These documents are living documents and are subject to additions and changes as the
formalization process moves along.

### Documentation
Refer to the pages section below for links to the actual documents described here.

The following documents are in the proposed order of reading. 
Refer to the individual documents for a more comprehensive description:

- User Stories: features of the system as told from a users perspective
- Use Cases: a structured set of descriptions of the system based upon external user's actions
- [Software Requirements Specification](https://en.wikipedia.org/wiki/Software_requirements_specification) (SRS):
  `PROPOSED DOCUMENT` Description of the software to be developed
- [Verification & Validation](https://en.wikipedia.org/wiki/Verification_and_validation) (V&V):
  `PROPOSED DOCUMENT` Independent procedures that that confirm the requirements and specifications fulfill their
  intended purpose (conform to User Stories and Use Cases).

## Contributing

We welcome anyone that is authorized to make changes to the documents listed as long as any changes and additions
are brought before the group for consensus. Making a change does not mean it will survive group consensus. We
want new ideas to be brought forward and discussed so that we can make the best decisions possible.

We expect contributors to be respectful and polite. We encourage positive exchanges.
This does not mean that disagreements are forbidden, in fact we want people to speak out.
We have a tolerance for different peoples methods and modes of communication since
we know one size does not fit all. The first sentence of this paragraph can be intimidating, but be assured that
we recognize talking loudly, lots of gesturing, and flat out disagreements are part of a negotiation and are
tolerated as long as they are respectful. For example, don't call someone a bad name. We know this is all
vague and fuzzy, but we have good intentions and want to be called out when we make mistakes and, mostly, want
people to feel that they can contribute.

## Something about the approach we're taking to making products and adding features

## Pages

- **[User Stories](User-Stories)** — personas, user stories, and acceptance
  criteria that drive SPARCd development. Includes draft candidate personas
  (flagged `DRAFT`) and misuse cases / security requirements.

- **[Use Cases](Use-Cases)** - Functional units that describe steps to take to
  accomplish a task
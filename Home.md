Welcome to the SPARCd requirements wiki!

## Overview and Background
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

## Documentation
Refer to the [Pages](#pages) section below for links to the actual documents described here.

The following documents are in the proposed order of reading. 
Refer to the individual documents for a more comprehensive description:

- User Stories: features of the system as told from a users perspective
- Use Cases: a structured set of descriptions of the system based upon external user's actions
- [Software Requirements Specification](https://en.wikipedia.org/wiki/Software_requirements_specification):link: (SRS):
  `PROPOSED DOCUMENT` Description of the software to be developed
- [Verification & Validation](https://en.wikipedia.org/wiki/Verification_and_validation):link: (V&V):
  `PROPOSED DOCUMENT` Independent procedures that that confirm the requirements and specifications fulfill their
  intended purpose (conform to User Stories and Use Cases).

## How we are doing this

One of the aspects of a monolithic piece of software is that there's quite a lot going on.
This translates into needing lots of documentation and discussions.
To mitigate the impact of this, we're taking an iterative approach to writing the requirements documents
and developing and testing the software.

We are starting out with the largest pain point of the project, which is uploading images and other needed
files to the back-end S3 server. Fortunately, this starting point is a small, well understood start from which we can
further develop additional features.

Using this starting point, we are focusing on writing User Stories, Use Cases, SRS, and V&V
[documents](#documentation) to support the effort. As we progress, we will also focus on updating the
documents to support additional features.

As we move along focusing on the feature-of-the-moment, we also want the other portions of these
documents to be updated. Don't feel that you can only contribute to what's hot at the moment! Feel free to
contribute anywhere you have an interest. 

## Contributing

We welcome anyone that is authorized to make changes to the documents as long as any changes and additions
are brought before the group for consensus. Making a change does not mean it will survive group consensus. We
want new ideas to be brought forward and discussed so that we can make the best decisions possible.

We expect contributors to be respectful and polite. We encourage positive exchanges.
This does not mean that disagreements are forbidden, in fact we want people to speak out.
We have a tolerance for different peoples methods and modes of communication since
we know one size does not fit all. The first sentence of this paragraph can be intimidating, but be assured that
we recognize talking loudly, lots of gesturing, and flat out disagreements may be a part of negotiation and are
tolerated as long as they are respectful and not a mode of operating. For example, don't call someone a bad name.
We know this is all vague and fuzzy, but we have good intentions and want to be called out when we make mistakes
and really want people to feel that they can contribute.

Most of the changes that need to be made are small and important:
1. providing feedback on what was written
2. filling in information where there is a 'TODO' or 'DRAFT' marker
3. bringing up additional information that could be included

When making smaller changes, be sure to identify your changes as [TBD - still need to define what this is].
If you have a question to raise or feel clarification is needed, put you name and the question in bold in
the document. They will get addressed eventually.
[**Chris: how do we want to be notified of changes? Who is notified?**]

Be sure to check in with the team if you are making large changes.
If large changes you made are not already agreed upon, a document may be reverted to a prior version and all your
work skipped over. Large changes can be, and are not limited to: writing a new Use Case, writing an SRS for a use case,
or reformatting a document.

## Pages

- **[User Stories](User-Stories)** — personas, user stories, and acceptance
  criteria that drive SPARCd development. Includes draft candidate personas
  (flagged `DRAFT`) and misuse cases / security requirements.

- **[Use Cases](Use-Cases)** - Functional units that describe steps to take to
  accomplish a task

- **[Start Here](Start-Here)** `DRAFT` — a review comparing the current tools
  against the agreed user stories; read this page first.

- **[Where We Stand](Where-We-Stand)** `DRAFT` — story-by-story status: what
  works today and what is missing.

- **[Questions To Decide](Questions-To-Decide)** `DRAFT` — open decisions
  (Q1–Q24) where stories conflict or a term was never defined.
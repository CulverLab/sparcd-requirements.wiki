# SPARCd - Use Cases

## Overview

This document presents Use Cases that reflect the personas defined in the associated [User Stories](https://github.com/CulverLab/sparcd-requirements/wiki/User-Stories) document. Use cases in this document can reflect the needs of more than one User Story persona.

Within the broader scope of a overall functional needs, multiple use cases can be found. An example of this is the need to upload images. This larger Use Case for uploading images in the context of SPARCd could be broken down into: selecting images and uploading those images, recovery of failed uploads, removing failed uploads, and specifying species before upload Use Cases - for example.

The term "Image" and "image" are used in singular and plural forms. This term indicates a SPARCd supported file type and should be taken literally and figuratively as the context makes clear. eg: using "image" to indicate single frame images and movies.

## Terminologies

**Actor** - the hypothetical "user" that want to get something done. Can represent a human, a system, or something else. It should be clear what the actor is by being either explicitly stated, or through easy inference. For example. "insert the SD card" indicates the actor is a human (since, for SPARCd, machines aren't used to do this task).

**Stakeholders** - any actors that have an interest in the specific use case.

**System** - the processes, machines, etc that are used to act on an actor's behalf.

## How to read this document

**Use Case** - describes the interaction between the actor's request and the system that handles the request, along with the goals of the request. When a use case actor is acting on behalf of someone else, the actor description should include this. For example, "Upload images on behalf of someone with a slow internet connection", or, "tagging species in images for users that are not able to".

**Stakeholders** - list any actors that have an interest in the specific use case and provide a brief explanation on their interest. For example: Team Leads want to know when an upload has completed or had failed X number of times.

**Steps** - describes each of the interactions between the Actor and the System including any decisions that need to be made, and the effects of those decisions.

**Story** - optional: contains one or two paragraphs informally describing what happens or information that doesn't fit elsewhere.

In SPARCd there are several broad categories of Use Cases: upload images, tagging images with species, etc. When these are broken up into several Use Cases they will be clearly identified by "Case 1", ..., "Case n", with later cases having a higher number. If the current case is an extension of a previous case, that case will be stated and an link to the in-document case made available.

For document maintainers: New types of use cases get added to the end of the document. Cases that are parts of a larger case get added after the current last case for that part. This keeps all relevant cases near each other for easy reference.

# Use Cases

### Upload Images - Case 1: New upload only

A volunteer want to upload the images available in a folder to their collection on their project's storage. They want ongoing status of the upload as it progresses and notification when it's completed (successful or not). The upload should be as fast as possible and the images are placed in an new and correctly named folder.

Stakeholders:
- Volunteers that maintain cameras
- Team leaders


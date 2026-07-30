# SPARCd - Use Cases

## Overview

This document presents Use Cases that reflect the personas defined in the associated [User Stories](https://github.com/CulverLab/sparcd-requirements/wiki/User-Stories) document. Use cases in this document can reflect the needs of more than one User Story persona.

Within the broader scope of a overall functional needs, multiple use cases can be found.
An example of this is the need to upload images.
This larger Use Case in the context of SPARCd could be broken down into: selecting images and
uploading those images, recovery of failed uploads, removing failed uploads, and specifying
species before upload. Each one of these could be a separate use case.

The term "image" is used in singular and plural forms.
This term indicates a SPARCd supported file type and should be taken literally and figuratively
as the context makes clear.
eg: using "image" to indicate single frame images and movies.

## Terminologies

**Actor** - the hypothetical "user" that want to get something done.
Can represent a human, a system, or something else.
It should be clear what the actor is by being either explicitly stated, or through easy inference.
For example. "insert the SD card" indicates the actor is a human
(since, for SPARCd, machines aren't used to do this task).

**Stakeholders** - any actors that have an interest in the specific use case.

**System** - the processes, machines, etc that are used to act on an actor's behalf.

## How to read this document

**Use Case** - describes the interaction between the actor's request and the system that
handles the request, along with the goals of the request. When a use case actor is acting
on behalf of someone else, the actor description should include this. For example,
"Upload images on behalf of someone with a slow internet connection", or, 
"tagging species in images for users that are not able to".

**Stakeholders** - list any actors that have an interest in the specific use case and provide
a brief explanation on their interest. For example: Team Leads want to know when an upload has
completed or had failed X number of times.

**Steps** - describes each of the interactions between the Actor and the System including any
decisions that need to be made, and the effects of those decisions.

**Story** - optional: contains one or two paragraphs informally describing what happens or
information that doesn't fit elsewhere.

**User Story References** - links to relevant sections of User Stories along with a very short
description of what the link represents. eg: 

In SPARCd there are several broad categories of Use Cases: upload images, tagging images with
species, etc. When these are broken up into several Use Cases they will be clearly identified
by "Case 1", ..., "Case n", with later cases having a higher number. If the current case is an
extension of a previous case, that case will be stated and an link to the in-document case made
available.

_For document maintainers:_ New types of use cases get added to the end of the document.
Cases that are parts of a larger case get added after the current last case for that part.
This keeps all relevant cases near each other for easy reference.

# Use Cases

### Upload Images - Case 1: New upload only

A volunteer (user) wants to upload an SD card's images to their collection on the
project's online S3-type storage.
They want ongoing status of the upload as it progresses and notification when it's
completed (successful or not).
The upload should be as fast as possible with the images being placed in the correct
folder, and the folder updated as needed.
If the upload fails, the user should be prompted to retry the upload or to cancel the upload.

Being idle during a long upload should not cause auto-logout. The OS should not enter an idle state
either, if possible (this is browser dependent). If the OS is idled, the upload should resume as
soon as the machine exits idle state. If the machine's idle state causes an attempt to close the app,
the app should make a best attempt to remain running until the upload is completed.

**Stakeholders**
- Volunteers that maintain cameras
- Team leaders
- Data security personnel and policies

**Steps**
1. The volunteer selects the top-level folder of the images to upload
2. The volunteer selects the collection to upload the images to. If there's only one collection,
   it's automatically selected
3. The system checks for a previous upload from the local folder in the collection and:
   1. proceeds to the next step if this is a new upload
   2. displays the existing (folder) name of the upload and prompts the user to decide one of:
      1. remove the current set of images and upload all the images in the selected folder
      2. remove the previous upload folder completely and replace it with a new one
      3. only upload the missing images
4. The system checks that the user had permissions to perform the indicated action(s)
   1. If they don't have the correct permissions, they are notified of the problem and
      prompted to select another collection (returned to step 2)
   2. If they have the correct permissions, they proceed to the next step
5. The user is presented with a list of location names associated with the collection that was
   previously selected (see reference 2 below for restrictions)
   1. the user chooses the correct location and proceeds to the next step
   2. the user cancels and is returned to step 1.
6. The user indicates that the upload should proceed and the system begins uploading all the images
   in the indicated folder and any subfolders while maintaining that structure on the server
   1. a progress count is displayed showing how many images were successfully uploaded
   2. the total number of images to upload is displayed
   3. a percent complete indicator is displayed
   4. the collection name and upload name is displayed
   5. a cancel control is available to stop the image upload
7. The system takes action depending upon the success of the upload
   1. if successful, the system proceeds to the next step
   2. if canceled, the user is presented with a choice to resume the upload or abandon it
      1. if abandoned, the data already uploaded to the server is removed and the user proceeds to step 2.
      2. if resumed, the upload continues as outlined in step 6., picking up where it left off
8. Upon success, the system adds additional SPARCd files: the CAMTRAP files and the UploadMeta.json
   to the correct location in the upload folder
9. Once all the files are uploaded and the extra files created, the user is presented with a successfully
   uploaded message. They are also given the choice to exit the upload feature or to upload another 
   set of images
   1. If they choose to exit the upload feature, they are returned to the initial state (eg: exit app, etc)
   2. If they choose to upload another folder of images, they are returned to step 2
10. If the machine attempts to enter an idle state, the app should make an effort to prevent that until
    all the images and associated files are uploaded
11. If left idle and not pre-processing or uploading images, the app should auto-logout the user after
    a predefined time period.
    1. When pre-processing or uploading images, the auto-logout should be disabled.
    2. When the upload of images has completed, the successful or unsuccessful status of the upload is
       communicated to the user in a way that allows them to see the result.

**User Story References**
1. [Upload a batch of images once back online](https://github.com/CulverLab/sparcd-requirements/wiki/User-Stories#story-f1--upload-a-batch-of-images-once-back-online)
2. [Never expose the location of endangered species](https://github.com/CulverLab/sparcd-requirements/wiki/User-Stories#story-f4--never-expose-the-location-of-endangered-species)
3. [Log out in idle](https://github.com/CulverLab/sparcd-requirements/wiki/User-Stories#story-bru1---automatically-log-out-users-after-a-time-period)

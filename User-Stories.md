# SPARCd — Personas & User Stories

## Overview

This document presents the user types that SPARCd software is developed for.
It pairs each persona with one or more **user stories** and the **acceptance
criteria** that decide when each story is complete.

A real person may fit more than one persona. Real people also do work outside
what the software touches — for example, reviewing images on the SD card in
the field and alerting the person in charge about any jaguars or other
endangered species before hiking back. That surrounding work frames the
personas but is not itself a software requirement.

## How to read this document

- **Persona** — who the user is, in plain language, for empathy and
  prioritization. Persona detail is *not* a requirement.
- **User story** — a single capability, in the form
  *"As a `<role>`, I want `<goal>`, so that `<benefit>`."* Stories say **what**
  and **why**, never **how**. The design is free to satisfy a story any way
  that meets its acceptance criteria.
- **Acceptance criteria** — the conditions the product owner checks to accept
  a story as done. Each criterion is binary (pass/fail), testable, and
  solution-neutral. A story is complete only when **all** of its criteria are
  met. Negative criteria (what must *not* happen) are included deliberately.

Stories describe needs, not mechanisms. We are avoiding using solution-specific terminology such as
("send a SPARCd message," "receives an email with a link," "drag
the species onto the image") and restating them to identify the underlying
need ("communicate," "is given access," "assign a species") so the specific solutions
stay open.

Statuses:

- Stories under **Primary personas** are agreed and drive current work.
- Stories under **Draft candidate personas** are provisional — flagged
  `DRAFT` so they get a second review before they're treated as agreed.
- **Misuse cases & security requirements** describe actors we do *not* build
  features for; their "acceptance criteria" are protections the system must
  guarantee.


`NOTE`: Add criterion parameters to this document. Add criterion values to each story that has been finalized.

---

## Primary personas

### Data Security - Bruno `RETIRED`

Bruno is concerned about data security in apps deployed to the team. He doesn't want apps
to expose confidential or can be used to identify camera locations, species, or other team
members.

#### Story BRU1 - Automatically ~~log out users~~ [**do something**] after a time period

**Retired 2026-09-17.** Automatic logout and re-verifying the user were rejected: see the [Q3 resolution](https://github.com/CulverLab/sparcd-requirements/wiki/Questions-To-Decide) and [Discussion #9](https://github.com/orgs/CulverLab/discussions/9). The text is kept for history.

> As a person responsible for data security, ~~I want apps that are idle for a fixed period of
> time to automatically log users out completely.~~ Processes that are long running don't log
> the user out after the elapsed time period, but require a ~~password confirmation~~ [**user action**] when they
> are completed behind a screen that obfuscates or hides the page regardless of the success
> or failure of that operation

Acceptance criteria:
- ~~After a configured period of idle time the user is automatically logged out unless they are
  running a long-running function~~
- If the user is running a long running function, the page is obfuscated and the user needs perform an action ~~to
  confirm their password~~ before being allowed to continue. Status information and other meaningful
  information can be displayed over the obfuscation.
- The apps should allow the use of credential managers to auto-populate fields. The policy to allow
  the use of credential managers is beyond the scope of the app and is an organizational decision. In other
  words, it shouldn't dis-allow the browser from performing its actions

---

### Field Worker 1 — Frank

Frank loves the outdoors and likes to travel and hike. He may be away from
internet service for days at a time. He hikes to the cameras he is
responsible for, swaps SD cards and batteries, checks that each camera is
working, and makes any fixes needed. Some of his cameras sit in areas with
endangered species, and he is anxious about accidentally exposing their
locations.

`DRAFT` He wants to have the apps he uses automatically log out when he leaves
it idle, but not when a long running task is running.

#### Story F1 — Upload a batch of images once back online

> As a field worker, I want to upload the images from an SD card after I
> regain internet access, so that the captured data enters the system for
> identification.

Acceptance criteria:
- Given a set of images from one SD card, when the upload completes, then all
  images from that batch are stored in and retrievable from the target collection.
- The upload can be started without a continuous connection during capture —
  no network is required until Frank chooses to upload. [**Chris comment: this needs clarification**]
- A batch that only partially transfers is not presented as a completed
  upload.
- Has a clear indicator when offline and unable to upload images
- Is able to restart an incomplete upload starting where it left off
- Uploads only the JPEG and MP4 files on the SD card (Q16)
- An image without a usable timestamp is still uploaded; its capture time is
  estimated, flagged as estimated, and can be corrected later (Q25)

#### Story F2 — Identify the location of each SD card's images

> As a field worker, I want to specify which camera location each SD card came
> from during upload, so that every image is tied to the correct place.

Acceptance criteria:
- Given the upload step, when Frank assigns a location, then he can choose
  only from locations valid for the collection he is uploading to.
- The upload cannot be finalized until every batch has a location assigned.
- After upload, each image's stored location matches the one Frank assigned.

#### Story F3 — Announce that new data is ready to be tagged

> As a field worker, I want to let the identification team know that new
> images have been uploaded, so that the species in them get identified
> promptly.

Acceptance criteria:
- Given a completed upload, when it finishes, then the people responsible for
  identifying that collection can see that new, untagged data is available.
- The announcement identifies at least the collection, location(s), image
  count, and upload date and name.
- The announcement doesn't include any sensitive data such as location
- The announcement can optionally include notes from the field worker
- An upload that fails, is abandoned, or is otherwise incomplete does not announce
  new data.

#### Story F4 — Never expose the location of endangered species

> As a field worker, I want confidence that uploading images of endangered
> species will not reveal where those species are, so that I don't put the
> animals — or myself — at risk of unwanted attention.

Acceptance criteria:
- Given images of a species designated as sensitive, when they are uploaded,
  then their precise location is not visible to anyone outside the authorized
  members of that collection. [**Chris comment: we also may not want to show the location to**
  **members of the collection that are just tagging images (and others?)**]
- Precise sensitive-species locations do not appear in any export, report, or
  view accessible to unauthorized users.
- If Frank is unsure whether a location will be protected, the system makes
  the protection state of his upload clear to him before he commits to it.
- Any change that would expose a previously protected location cannot happen
  silently.

*(Story F4 is the legitimate-user counterpart to the poacher and malicious-actor
misuse cases below; the protections are specified there in adversarial terms.)*

---

### Field Worker 2 - Clementine
~~Checking camera: have an easy way to review images for environmental concerns, night photos, too many pictures,
move cameras. Have a reference sheet to review steps~~

Clementine is a former researcher and has a interest in following the best practices
as a trail camera maintainer. She additionally like to look at the images to get
a preview of the species captures as well as to see if anything is preventing the
camera from getting the best images possible.

#### Story F1 — Check images at camera site

> As a former researcher I want to be able to easily review images using a standard
> criteria to determine what I've captured is within operational parameters.

Acceptance criteria:
- Able to easily glance at images to catch issues
- Have a standard operational parameters document to reference
- The document has parameters for environmental concerns to be aware of and how to remedy. eg: grass in front of camera
- The document has parameters for image counts that indicate issues with the camera's configuration. eg: no night images
- The document has parameters for image frame that indicate camera position should change. eg: not all of a jaguar is captured
- The document has parameters for when a camera position should be moved to improve detections. eg: the camera is mounted too high

---

### Species Identifier 1 — Anita

Anita maintains one or more cameras like Frank, but she is in the field for
only a day and typically visits one camera at a time. She has the same stories as
_Field Worker - Frank_, plus she prefers to identify
the species in her images before she uploads anything.

#### Story A1 — Identify species before uploading

> As a species identifier, I want to tag the species in my images before I
> upload them, so that the images and their identifications enter the system
> together in one pass.

Acceptance criteria:
- Given images that are not yet uploaded, when Anita tags species on them,
  then those tags are retained without requiring a network connection.
- When she uploads, the resulting data includes both the images and the
  species tags she assigned — no separate, later tagging step is required.
- If she uploads without tagging some images, those images are still accepted
  and are simply marked as untagged.
- Able to filter images to target images of interest by tagged status, time, date, name, and species

#### Story A2 — Specify the camera location while uploading

> As a species identifier, I want to state which camera location my images
> came from as I upload them, so that the identifications are tied to the
> right place.

Acceptance criteria:
- Given the upload step, when Anita assigns a location, then she can choose
  only locations valid for her collection.
- The upload cannot be finalized until the batch has a location assigned.
- After upload, the stored location matches what she assigned.

---

### Species Identifier 2 — Alice

Alice lives in a rural area with slow, unreliable internet. She identifies
species first, then wants to upload overnight without babysitting the
connection. If an upload ultimately fails, she wants to retry it to the same
destination as before. She has the same stories as _Field Worker - Frank_ and as
_Species Identifier 1 — Anita_ with the addition of having an unreliable internet
connection.

#### Story AL1 — Uploads survive an unreliable connection

> As a species identifier on unreliable internet, I want an interrupted upload
> to continue on its own when the connection returns, so that overnight
> uploads finish without my attention.

Acceptance criteria:
- Given an upload interrupted by a dropped connection, when connectivity
  returns, then the upload continues without Alice restarting it manually.
- Data already transferred and verified is not sent again on continuation.
- Alice can leave the upload unattended and in the morning finds it is still
  uploading, has completed, or is clearly resumable — never in a silent, stuck state.

#### Story AL2 — Retry a failed upload to the same destination**

> As a species identifier, I want to retry a failed upload to the same
> destination as the previous attempt, so that I don't create duplicate or
> misplaced uploads.

Acceptance criteria:
- Given an upload that ultimately failed, when Alice retries it, then the
  retry targets the same collection and location as the original attempt.
- When the retry completes, the destination contains exactly one upload — no
  duplicates and no leftover partial data from the failed attempt.
- Retrying does not require Alice to re-enter the location or re-identify
  species she already tagged.

---

### Species Identifier 3 — Harold

Harold can't hike to cameras but is happy to review large numbers of images.
He identifies species in new uploads and confirms species already identified
in existing uploads, or through AI. He works on a small screen and needs to zoom and pan to catch
everything. When he finishes, he wants to tell the camera's maintainer what
he did and anything notable he found, and he has ideas for new features and
species that he wants to get to the admins. [**Chris comment - this last part of the sentence**
**can be a separate user**]

#### Story H1 — Examine images closely to catch every species

> As a species identifier, I want to zoom into and out of an image, so that I
> can spot species that are small, distant, or partly hidden.

Acceptance criteria:
- Given an image, when Harold zooms in, then detail becomes clearly legible
  well beyond the fit-to-screen size, and he can move around the enlarged
  image.
- Zooming and panning remain responsive on a small, low-powered laptop.
- Moving to another image does not carry over a confusing zoom state from the
  previous one.

#### Story H2 — Identify species in new uploads

> As a species identifier, I want to assign species to images in a new upload,
> so that the upload's data becomes usable for analysis.

Acceptance criteria:
- Given an untagged image, when Harold assigns one or more species, then those
  identifications are saved and visible to others with access.
- An image can carry more than one species when more than one is present.
- His identifications are attributed to him.
- More than one person can identify species in the same upload at the same
  time, and nobody's saved work is lost. (Q20)

#### Story H3 — Confirm species already identified in existing uploads

> As a species identifier, I want to review and confirm identifications that
> already exist on an upload, so that prior work is validated rather than
> redone.

Acceptance criteria:
- Given an image that already has identifications, when Harold opens it, then
  the existing species and counts are shown to him.
- He can confirm, correct, or remove an existing identification.
- A confirmation or correction records that a review took place and by whom.

#### Story H4 — Tell the maintainer the work is done and share findings

> As a species identifier, I want to communicate to the camera's maintainer
> that I've finished identifying an upload and note anything interesting, so
> that they know the status and learn what was found.

Acceptance criteria:
- Given a completed identification pass, when Harold communicates completion,
  then the relevant maintainer receives the message with the upload
  identified.
- He can include free-text notes about notable findings.
- The maintainer can tell which upload the message refers to.

#### Story H5 — Propose new features and species to the admins

> As a contributor, I want to communicate suggestions for new features and new
> species to the administrators, so that my ideas are considered.

Acceptance criteria:
- Given an idea, when Harold submits it, then it reaches the administrators in
  a form they can review and respond to.
- He can tell whether his suggestion was received.
- A suggestion is not silently discarded.

---

### Species Identifier 4 — Hans

Hans has no time for the field but likes to review images in the evening. He
isn't confident with the species, especially at odd angles or when only part
of an animal is visible. A more expert teammate helps with the hard cases:
Hans flags a difficult image, the expert identifies it, and lets Hans know
what it was.

#### Story HA1 — Ask a specific person for help on a difficult image

> As a less-experienced identifier, I want to ask a designated expert for help
> with a specific image I can't identify, so that difficult images still get
> classified correctly.

Acceptance criteria:
- Given an image Hans can't identify, when he requests help, then the expert
  he asks is directed to that exact image.
- The request conveys which image needs attention without Hans having to
  describe it manually.
- Hans can tell that his request was sent.

#### Story HA2 — Receive the expert's answer

> As a less-experienced identifier, I want to learn what species the expert
> assigned, so that I understand the identification and can continue.

Acceptance criteria:
- Given a resolved help request, when the expert has identified the image,
  then Hans is informed of the result and can see the identification on the
  image.
- The identification is attributed to the expert, not to Hans.
- Hans can tell the difference between a request that is still open and one
  that has been answered.

#### Story HA3 (expert side) — Classify an image sent by a teammate

> As an expert helper, I want to be taken straight to an image a teammate
> flagged and assign the correct species, so that I can resolve hard cases
> quickly.

Acceptance criteria:
- Given a help request, when the expert opens it, then they land on the exact
  image in question, able to examine it closely.
- The expert can assign the correct species to that image.
- When the expert finishes, the requester is notified of the outcome.

---

### Species Identifier 5 - Paula

When I come back from picking up an SD card with many images that have no species
on it, I want to be able to assign all the images to a single species and then review
images individually and change the species as needed. I also want to be able to select
multiple individual images and assign one species to them.

#### Story PA1 - assign single species to selected images

> Paula wants to select images onscreen and assign a single species to those images.

Acceptance criteria:
- Select single, multiple, all images for updating
- Uses typical means to assign a species to all selected images
- Only updates images without species **by default**. Notifications when one or more selected images already has a
  species.
- When the default is overridden, when an image already has Test or Ghost, the new species replaces those.
  Otherwise the species is added to the list of existing species.
- When the default is overridden, unknown species ID can be combined with other not-Ghost, not-Test species
- When the default is overridden, when an image already has a species and Ghost or Test is the species to assign,
  the user is notified and allowed to override the restriction and replace all species with Test or Ghost for that
  image

---

### Species Identifier 6 - Maude `DRAFT`

Maude has an old camera that has begun acting up and changes the timestamp not more than once a month and
the camera is in the field for multiple months.

**NOTE:** trail cameras usually place a timestamp on the actual image image itself (changes pixels).
Changing the pixel data that represents the timestamp is not part of this. Changing EXIF data to correct
the timestamp is within scope.

> Maude wants to be able to select affected images and change the timestamp of the images before they
> are uploaded to storage. She also wants to be able to correct the timestamps of uploads that hadn't
> been caught before upload.

#### Story MAU1 — Change timestamp on images

> I want to change the timestamp for selected images, and sometimes for all images.

Acceptance criteria:
- Able to easily select consecutive groups of images that will have their incorrect timestamp
  adjusted
- Able to adjust the timestamp for all selected images using the earliest selected image's timestamp
  as the reference point
- Apply the adjustment to all the selected images and have not only the image's EXIF data adjusted, but
  also have any derived data adjusted (such as CAMTRAP data)
---

### Species Identifier 7 - Mabel `DRAFT`

Mabel likes tagging images before upload. She tags images within one upload in small groups before saving
the changes and taking a break. Sometimes images are skipped and don't have at least one species identified
when she performs the upload.

She applies the same workflow when asked to tag the upload from another person. She will occasionally
indicate an upload is complete, even though some images are not tagged with species

#### Story MAB1 — Notification of incomplete tagging

> Mabel wants to be notified that there are images which haven't been tagged with species when I reach
> a "done" point.

Acceptance criteria:
- All images in an upload are checked for completeness before they can be uploaded or otherwise marked
  as being completed.
- User is able to filter images to only include untagged images
- Use is able to tag images filtered-in and have another completeness check made upon request

---

### Species Identifier 8 - Gomez `TODO`

Need to clean up data: 
- Need to be able to clean up species names, locations, duplicates

---

### Species Identifier 9 - Hector `DRAFT`

Hector is responsible for tagging images in an area where endangered species have historically been
found. There has been turnover of senior staff and he's not always sure who to contact when an
endangered species is found. When he tags an endangered species he wants an automatic notification to be sent to the
correct authoritative users of the system. To compound the issue, he's on several projects that use the same
image for differing needs: each group wants to know when a species they are interested in gets tagged. Hector
has trouble keeping track of who needs what and wants to go back to just worrying about tagging the images and
not worrying about notifying the correct people.

#### Story HEC1 — Notify the correct people of endangered species images

> I want an automatic notice to be sent out to the correct people whenever I tag an endangered
> species. I want the notice to include all the information needed to access the image(s) without
> having to contact me for that information.

Acceptance criteria:
- When an endangered species is tagged, the correct people are notified
- The tagger doesn't need to worry about which species are considered endangered
- The notified people have all the information they need to access the correct image(s) without
  violating any collections' permissions

---

### Species Identifier 10 - Zoidberg `DRAFT`

Zoidberg loves seeing images of the different owls captured by trail cameras. He wants to get
notifications whenever an image with an owl has been tagged.

#### Story ZOI1 — Get notified when an species is found in an image

> I want to get notifications when any image has an owl identified. I want to be able to
> download that image to add to my collection.

Acceptance criteria:
- Able to specify a species to get notifications on
- Specifies a mandatory geofence for the area of interest
- The geofence is sufficiently large that it can't be used to target a single location
- Able to specify multiple geofences per species
- Receives notification when an image is tagged
- Is able to access the image with all location information stripped. [Perhaps a PNG?]

**NOTES:** What us the minimum sized geofence that can be specified: Larger than a mountain range? Number of square miles?

---

### Species Identifier 11 - Chang `TODO`
[**Chris comment: I think this first one is already covered by [Frank](User-Stories#field-worker-1--frank)**]
Super quick, reliable, way to upload images and get them up onto the backend storage without identifying species.

Have internet speed checks for reference point & have a list of what to do and not to do

---

### Species Identifier 12 - Chad `TODO`

Can start attaching data that's in Survey123 to images

Able to see EXIF data about images (e.g.: the camera manufacturer). Add these EXIF data fields to query parameters

---

### Species Identifier 13 — AI `DRAFT`

As an AI I want to identify species automatically as well as identifying images
that have no species. When, or before, images are uploaded, I want to try and identify what's
in the images with a configurable percentage of confidence. Once an image has its species
identified (or lack thereof) I want to have my findings made available to humans and other
for processes for verification and other purposes

#### Story AI1 - notified of one or more images to process

> As an trained AI I want to know when an image needs to be processed and to queue
> that image to the end of the processing queue

Acceptance criteria:
- Receiving a message identifying the image to be processed. The message contains
  all the information needed to access and process the image
- The image's information is appended to a work queue

#### Story AI2 - process an image

> As a trained AI I want to access an image, process it, and store found species and counts (if any)
> associated with that image in a way that's available to humans. I also want to notify
> humans if there's a problem with the image

Acceptance criteria:  
- The image can be accessed and processed
- If a species passes the threshold of confidence, it is considered found. If no species
  pass the threshold of confidence, that is noted as well
- I will accumulate a count of each found species as well (e.g.: 12 cotamundi)
- I can store my findings, along with image identification, in a way that can be accessed by
  humans and other processes
- I want to also store my identifying information as part of the results so that it's easy to
  identify what AI processed the image

#### Story AI3 - sensitive species

> As part of identifying any species in images, I am aware of sensitive species and will treat
> any found sensitive species in a different manner

Acceptance criteria:  
- Once I have identified a sensitive species I will indicate it as such when saving my findings
- I will notify registered users that I have found at least one sensitive species and include
  information on what image and what species


---

### Lead — Todd

Todd is a project leader. He maintains cameras and identifies species like the
others, but he also supports other volunteers with their cameras, locations,
and SPARCd questions, and he manages the collections his team is responsible
for. [**Chris question: is Todd the owner of collections or can it be others and**
**Todd can assign owners?**]

#### Story T1 — Access the collections his team is responsible for

> As a lead, I want access to all collections my team is responsible for, so
> that I can review and correct their data.

Acceptance criteria:
- Given the collections his team owns, when Todd opens any of them, then he
  can view and correct their data.
- He cannot access or alter collections outside his team's responsibility.
- A correction he makes is attributed to him.

#### Story T2 — Manage who can access his team's collections

> As a lead, I want to add and remove users on my team's collections and
> change their permissions, so that the right people have the right access as
> the team changes.

Acceptance criteria:
- Given a collection he leads, when Todd adds a user, then that user gains the
  access Todd granted, and when he removes a user, that user loses access.
- When Todd changes a user's permission level, the user's abilities change to
  match.
- Todd cannot change users or permissions on collections he does not lead.

#### Story T3 — Help volunteers with their questions and issues

> As a lead, I want to communicate with volunteers about their cameras,
> locations, and SPARCd issues, so that I can help them resolve problems.

Acceptance criteria:
- Given a volunteer's question, when Todd responds, then the volunteer
  receives his reply and can tell it concerns their issue.
- Todd can reference the specific collection, location, or upload in question.
- A conversation's history is available to both parties.

#### Story T4 — Keep track of meaningful changes to collections `DRAFT`

> As a lead, I need to know when there's a new upload in a collection I'm responsible
> for, or when a collection has newly completed species identification, as well as when
> a collection location is changed, or, completed uploads are modified. This will allow
> me to keep track of what my teammates are doing, allowing me to make changes as needed,
> as well as being able to assign new work as necessary.

Acceptance criteria:
- I receive a message when a new upload is completed in one of my collections
- I receive a message when an upload has failed that identifies the user attempting the
  upload as well as other relevant information
- I receive a message when an upload has had all its images species classified
- I receive a message when a formerly completed upload has its location changed or species
  modified for one or more images

#### Story T5 — Moving uploads between collections `DRAFT`

> As a lead I need to be able to move uploads between collections I have access to. I may need
  to move an upload because it was uploaded to the wrong collection, or it no longer applies to
  the collection it was originally uploaded into.

Acceptance criteria:
- I am able to move uploads between collections
- The stored collection-related information is updated in any JSON, CSV, and other files, to 
  match the new collection

#### Story T6 — Able to "remove" failed uploads that are abandoned

NOTE: it's up to the S3 configuration to determine if deleted files are actually permanently
deleted, or are just main unavailable but restorable.

> As a lead I need to be find and remove uploads that were abandoned. An abandoned upload can
  happen when an upload is started but it's the wrong images or for some other reason

Acceptance criteria:
- I am able to detect abandoned uploads
- I am able to "delete" these uploads

---

### Reporter 1 — Francine

Francine reports the work done to a sponsoring organization. She runs PDF reports
on that organization's collections to show the work and its results, spanning
both legacy data and more recent data. Her reports must be clear, concise,
presentable, and include images alongside their location and species data.

#### Story FR1 — Report on a sponsor's collections

> As a reporter, I want to run a report over the collections belonging to a
> sponsoring organization, so that I can show that sponsor the work done and
> the results. Some sensitive data such as exact location coordinates should not be included in the
  report. Other sensitive data, such as sensitive species and their counts needs to be
  included for the report to have meaning.

Acceptance criteria:
- Given an organization and a scope, when Francine runs a report, it
  summarizes the work done (such as effort and volume) and the results (such
  as species observed) for that organization's collections.
- The report can only be run against collections Francine is authorized to
  report on.
- Running a report does not modify any data.
- Francine is able to include sensitive data, that would normally be excluded, on a
  case-by-case basis into the report. Including additional sensitive data is only
  valid for the current report; subsequent reports do not include it unless it's
  explicitly specified for that subsequent report

#### Story FR2 — Combine legacy and recent data in one report

> As a reporter, I want a report to draw on both legacy and recent data, so
> that I can present the organization's current focus across its full history.

Acceptance criteria:
- Given a date range or focus that spans legacy and recent data, when Francine
  runs the report, then results from both eras are included and comparable.
- The report does not silently omit data from either era.
- Where legacy and recent data differ in shape, the report reconciles them so
  the reader isn't misled.

#### Story FR3 — Produce a clear, presentable report with imagery

> As a reporter, I want reports that look good and pair images with their
> location and species data, so that sponsors get a clear, concise, credible
> picture.

Acceptance criteria:
- Given a completed report, when Francine shares it, then it presents cleanly —
  no truncated tables, broken images, or overflowing layout.
- Representative images appear alongside their associated location and species
  data.
- Sensitive-species locations are not exposed in a report unless the report's
  audience is authorized to see them.

---

### Reporter 2 — Boris `DRAFT`

Boris is presenting the status of his project to stake holders. He knows that
he will be asked many questions that dive down into the details of the project.
He needs a report that allows him to dive down into the data in a dynamic way
as questions are asked.

#### Story BO1 - Exported data

> To generate the report, Boris needs to have the raw data collected as well as
> have access to images to include in the report. He can then load the data into a
> database and use a third-party tool to generate the report he wants

Acceptance criteria:
- Boris can run a report that exports the species, counts, locations, and images that
  are of interest as one or more CSV files
- Boris can access the images in the report in an easy to see fashion,
  view images in a larger format, and download the images he selects

---

### Reporter 3 - Jake - Download images `DRAFT`

When Jake downloads from a query he wants them all to live in a single folder.

_HISTORY_: When downloading images using Java, same named images overwrite each other.
When using the current website (at the time of writing), the folder structure avoids the
Java issue but makes it hard to navigate and see all the images.

#### Story JA1 - Download query images

> Jake has refined and run a query that has the exact data he's been requested to provide.
> He needs to check the images to make sure each image contains the species of interest and
> has not been mis-identified.

Acceptance criteria:
- Able to easily and quickly download query-result images
- Able to see the images in a single folder for easy review
- Each image has enough information to make it easy to refer back to the report and its upload
  origin

---

### Administrator — Jorge

Jorge maintains SPARCd. He configures species and locations, adds collections,
assigns and changes collection owners as people come and go, fixes user
configurations, troubleshoots, and sometimes performs actions on a user's
behalf while helping them. He responds to messages as needed and relies on
documentation and a chain of command.

#### Story J1 — Configure species and locations

> As an administrator, I want to configure the species list and the locations,
> so that identifiers and field workers have the correct options to choose
> from.

Acceptance criteria:
- Given the configuration, when Jorge adds, edits, or retires a species or a
  location, then the change is reflected in the choices users see.
- A change does not corrupt or lose existing data that referenced the prior
  configuration.
- The coordinates of every location are hidden from anyone who does not hold
  the coordinates permission. Name, ID, and elevation are always shown. No
  location needs to be marked as sensitive. (Q6, Q10, Q11; supports Frank's F4)
- Jorge can mark a species as sensitive so that identifications of it trigger
  the notices in HEC1 and the stricter handling in AI3.

#### Story J2 — Add collections and manage their owners

> As an administrator, I want to add collections and assign or change their
> owners, so that the system reflects who is responsible as people move in and
> out.

Acceptance criteria:
- Given a new collection, when Jorge creates it and assigns an owner, then
  that owner gains ownership access to it.
- When Jorge reassigns ownership, the previous owner's ownership ends and the
  new owner's begins.
- A collection is never left without a valid owner as a result of a change.

#### Story J3 — Fix user configurations and act on a user's behalf

> As an administrator, I want to correct a user's configuration and, when
> helping them, perform actions on their behalf, so that I can resolve their
> problems directly.

Acceptance criteria:
- Given a misconfigured user, when Jorge corrects their configuration, then
  the user's access and settings reflect the correction.
- When Jorge acts on a user's behalf, the action is recorded as having been
  performed by Jorge for that user.
- Acting on a user's behalf does not require knowing or capturing that user's
  credentials.

#### Story J4 — Respond to incoming messages

> As an administrator, I want to see and respond to messages directed to
> administrators, so that user questions and suggestions get answered.

Acceptance criteria:
- Given messages addressed to admins, when Jorge opens his queue, then he can
  see them and tell which are unanswered.
- When he responds, the sender receives his reply as do other users the email is addressed to.
- A message is not lost or marked handled without a response.
- A message can be forwarded to another user to answer; the original sender receives
  the reply as well as Jorge
- A message can have additional users added on a reply or forwarding

#### Story J5 - Ability to lookup who downloaded an image and what that image is

> As an administrator, I need to be able to find out who has downloaded which images and when so
> that I can perform an audit

Acceptance criteria:
- I am able to find out who has downloaded a particular image and when
- I am able to find out who has downloaded images from a collection and which images
were downloaded and when each one was downloaded

---
### Administrator — Jorge Jr.

Jorge Jr. is responsible for maintaining the official species and location
information used across SPARCd. While many people use the application, only
administrators should be able to change shared records or access restricted
administrative details.

#### Story J1 — Manage species and locations

> As an administrator, I want to add and edit species and location records and
> mark locations as active or retired, so that users have accurate choices while
> protected administrative information remains restricted.

Acceptance criteria:

- An administrator can add a species to the official species list.
- An administrator can edit an existing species record, including its common
  and scientific names.
- An administrator can add a new location and its associated details.
- An administrator can correct or update the details of an existing location.
- An administrator can mark a location as active or retired.
- Active locations are available for assigning new uploads.
- Retired locations are not available for new uploads but remain connected to
  historical images, uploads, and reports.
- Changes to a species or location do not remove, corrupt, or break links to
  existing data.
- Administrator-only details are not visible or editable by common users.
- Common users cannot add, edit, retire, or reactivate official species or
  location records.
- The system records which administrator made each change and when it was made.

---


### Outside Expert — Jane

Jane is an outside expert on the birds of Southern Arizona and is not
affiliated with the project. She wants to lend her expertise but has no time
to learn a new system, and she only wants to identify hard-to-identify birds.
She is contacted with a way to open a page that lets her mark the birds and
give each a Latin name, and she wants a simple confirmation when she's done.

#### Story JN1 — Contribute identifications without joining the system

> As an outside expert, I want to identify flagged images without creating an
> account or learning the full system, so that I can contribute my expertise
> with minimal friction.

Acceptance criteria:
- Given a request for her help, when Jane follows it, then she reaches a
  focused page showing the images that need her expertise, with no account
  creation, install, or training required.
- She can indicate each bird in an image and record its Latin name.
- The page presents only what she needs for this task and nothing more.
- Her submission is added to the species list with the image

#### Story JN2 — Submit and get confirmation

> As an outside expert, I want to submit my identifications and receive a
> clear confirmation, so that I know my contribution was received.

Acceptance criteria:
- Given her completed identifications, when Jane submits them, then they are
  recorded against the correct images and attributed to her as an outside
  expert.
- When she submits, she receives a clear acknowledgement that her work was
  received.
- If her means of access has expired, she is shown a clear way to get a fresh
  one rather than a dead end or an error.

---

## Draft candidate personas

> **DRAFT — needs a second review.** These personas extend SPARCd toward eDNA
> workflows and toward the people and organizations around the project. Their
> goals are inferred from short prompts, so the stories and acceptance
> criteria below are provisional and should be validated with real users
> before they're treated as agreed. Names are placeholders.

### eDNA Collector — Dana `DRAFT`

Dana collects environmental-DNA samples in the field, analogous to a field
worker but producing samples rather than images.

#### Story E1 — Record a sample with where and when it was taken `DRAFT`

> As an eDNA collector, I want to record each sample together with its
> location and collection time, so that later analysis is tied to the right
> place and moment.

Acceptance criteria:
- Given a sample, when Dana records it, then its location and collection time
  are captured with it.
- Sample records can be created without a live connection in the field.
- A sample without a location is flagged rather than silently accepted.

### eDNA Uploader — Elias `DRAFT`

Elias uploads eDNA data or lab results into a collection, analogous to the
image uploader.

#### Story E2 — Upload eDNA data into the right collection `DRAFT`

> As an eDNA uploader, I want to upload eDNA data and results into a specific
> collection, so that they sit alongside the related field and image data.

Acceptance criteria:
- Given eDNA data, when Elias uploads it, then it is stored in the collection
  he selected and is retrievable there.
- Each uploaded result stays associated with the sample it came from.
- A partial or failed upload is not presented as complete.

### eDNA Interpreter — Mara `DRAFT`

Mara interprets eDNA results — turning lab output into statements about what
was present.

#### Story E3 — Interpret eDNA results in context `DRAFT`

> As an eDNA interpreter, I want to review eDNA results alongside their sample
> location and time, so that I can draw sound conclusions about what was
> present.

Acceptance criteria:
- Given a set of eDNA results, when Mara reviews them, then she can see each
  result with its sample's location and time.
- She can record an interpretation that is attributed to her and linked to the
  underlying results.
- Her interpretation does not overwrite the raw results.

### Agency Partner (Evaluator) — Raj `DRAFT`

Raj represents an agency considering SPARCd for their own citizen-science
project and wants to evaluate whether it fits.

#### Story RAJ1 — Evaluate SPARCd for a new project `DRAFT`

> As an agency partner, I want to explore what SPARCd does and how it would
> serve my own project, so that I can decide whether to adopt it.

Acceptance criteria:
- Given an interest in SPARCd, when Raj looks for evaluation information, then
  he can understand its capabilities without needing production access to
  another organization's live data.
- He can tell what adopting SPARCd would involve for his own project.
- Evaluation does not expose any real collection's sensitive data to him.

---

### Trainer 1 - `TODO`

I train people on how to use the software around uploading data, identifying species, and reporting

### Trainer 2 - `TODO`

I train people on how to follow the procedures for collecting and processing data

---

### Source-Code Contributor — Sam `DRAFT`

Sam is a developer who wants to contribute code to the SPARCd software project.

#### Story SAM1 — Contribute code to the project `DRAFT`

> As a prospective contributor, I want to understand how to build, run, and
> contribute to SPARCd, so that I can submit improvements.

Acceptance criteria:
- Given the project's public materials, when Sam follows them, then he can set
  up the software and understand how to propose a change.
- The path for submitting a contribution and how it's reviewed is discoverable.
- Contributing does not require access to sensitive production data.

### Individual Donor — Grace `DRAFT`

Grace is a private individual who wants to contribute money to the project.

#### Story GRA1 — Contribute money as an individual `DRAFT`

> As an individual supporter, I want a clear way to donate to the project, so
> that I can help fund its work.

Acceptance criteria:
- Given an intent to donate, when Grace looks for how, then she finds a clear,
  trustworthy way to contribute.
- She receives confirmation that her contribution was received.
- She can understand, at least in general terms, what the project does with
  support.

### NGO Partner — Nadia `DRAFT`

Nadia represents an NGO that might fund or partner with the project.

#### Story NAD1 - Explore funding or partnership`DRAFT`

> As an NGO representative, I want to understand partnership and funding
> options and the project's impact, so that I can decide whether to engage.

Acceptance criteria:
- Given an interest in partnering, when Nadia seeks information, then she can
  find how to engage and what the project has achieved.
- She can reach the right people to discuss a partnership.
- Impact information she's shown does not expose sensitive-species locations.

---

## Misuse cases & security requirements

> These describe actors the system must defend against or account for — **not**
> users we build features for. Each "story" is a misuse case; its acceptance
> criteria are protections the system must guarantee. Together these back
> Frank's Story F4 and the location-protection criteria elsewhere.
>
> **Flag for review:** the source list groups *law enforcement* and *border
> patrol* with hostile actors. Some of these may in reality be legitimate
> oversight stakeholders rather than threats. They are represented here as
> security considerations per the current instruction; confirm their intended
> treatment before acting on it.

### Poacher / would-be hunter of endangered species

#### Misuse case M1 — Locating endangered species in order to harm them

> As someone who wants to hunt endangered species, I would try to use SPARCd's
> data to discover where those species are.

Security requirements (acceptance criteria):
- Precise locations of species designated as sensitive are never visible to
  unauthorized users — in any view, export, report, or shared artifact.
- Location information cannot be recovered indirectly (for example, from image
  metadata, file paths, or aggregated results) by an unauthorized user.
- Granting someone access to identify or view images does not, by itself, grant
  them precise sensitive-species locations unless they are explicitly
  authorized.
- Removing a sensitive designation, or exposing a protected location, cannot
  happen silently or without appropriate authorization.

### Disgruntled or malicious actor

#### Misuse case M2 — Damaging, corrupting, or exfiltrating data

> As a malicious or disgruntled person, I would try to destroy, alter, or leak
> the project's data, or disrupt its operation.

Security requirements (acceptance criteria):
- A user cannot read, modify, or delete data in collections they are not
  authorized for.
- Original uploaded data cannot be destroyed or silently overwritten; changes
  are traceable to who made them.
- A single compromised or malicious account cannot expose sensitive-species
  locations beyond that account's authorized scope.
- Attempts to act outside granted permissions are refused, not partially
  honored.

### Law-enforcement / oversight actor `REVIEW`

#### Consideration M3 — Protecting endangered species through oversight

> A law-enforcement or oversight actor may seek assurance that endangered
> species are protected, and may in some circumstances seek access to data.

Security requirements / questions to resolve (acceptance criteria):
- Any access granted to an external oversight actor is scoped, authorized, and
  recorded — the same protection rules apply as to any other user.
- The system can demonstrate that sensitive-species locations are protected
  without exposing those locations.
- **Open question:** whether this actor is a supported stakeholder with a
  defined access path, or purely an external party to be treated like any
  other unauthorized user. Resolve before building anything for this role.

### Border patrol `REVIEW`

#### Consideration M4 — External party operating in the same areas

> Border-patrol activity may intersect the areas where cameras and sensitive
> species are located.

Security requirements / questions to resolve (acceptance criteria):
- No special, unauthorized access to collection data or sensitive-species
  locations exists for this actor.
- **Open question:** the source lists this actor without a stated goal.
  Clarify what need, risk, or interaction (if any) is intended before writing
  requirements for it.

### Competing Coworker `REVIEW`

#### Consideration M5 - Bad coworker

> Coworker, with technical know-how, in same or different organization that's trying to get an advantage in a
> competitive environment, or performing a "favor" for another party.

Security requirements / questions to resolve (acceptance criteria):
- Taking advantage of coworker leaving their application/browser open.
- Has used SPARCd for their own and unrelated project and is familiar with the system.
- Uses built-in application or system tools to quickly dump sensitive location and species
  data, that's already loaded in the application, onto an external memory source (or takes a photo
  of the data)

---

## Open items

- **`TODO` candidate personas**: need to be fleshed out
  them.
- **`DRAFT` candidate personas** (eDNA trio, agency partner, contributor,
  donor, NGO, others): validate goals and criteria with real users before agreeing
  them.
- **`REVIEW` actors** (law enforcement, border patrol): confirm whether they
  are threats, stakeholders, or out of scope.
- **Sensitive-location protection** (F4, J1, M1–M2, and the report/partner
  criteria) recurs across personas and likely warrants a single, explicit
  protection policy that all stories reference.
- ** Group these Users***: I think we have different groups of users here. Some are
  camera/SPARCd oriented, some are Grant provider related (of that's the right term), and
  some are project support only (financial, other). With the "bad actors" I think that
  there may be another group or two with those users as well: trying to do harm, trying to
  do their job (and not clear on what's appropriate?), and maybe opportunists?

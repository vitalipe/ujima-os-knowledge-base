---
date: 2026-07-22
site: nkoarisambu
type: field-visit
status: provisional
participants:
  - Vitali
  - Stewart
  - Godson
  - Alex
  - several teachers
last_updated: 2026-07-22
---

# Nkoarisambu Classroom Observation

## Context

Vitali, Stewart, and Godson visited Nkoarisambu Secondary School to observe two pre-UjimaOS computer rooms in use:

- the Reneal LTSP room, for approximately one hour;
- the team's Raspberry Pi/Ubuntu room, for approximately 30 minutes.

The visitors met Alex, the school principal, and several teachers. Students were present in both rooms, but no students are identified in this note.

## Purpose

The visit aimed to:

- observe how the plain Ubuntu installation is being used;
- observe how the Reneal LTSP system is being used;
- identify field-tested workflows, operational problems, and lessons relevant to future UjimaOS design.

## LTSP room direct observations

- The room contained more than 20 older laptops. The exact number was not confirmed.
- A class was already running when the visitors arrived.
- The room was full, with more than 30 students present.
- Approximately two students shared each laptop.
- Students worked on mathematics exercises with PDF documents open and physical notebooks in use.
- Several teachers were present. At least one teacher assisted the class teacher during the mathematics session.
- Students continued working while the teacher interface was demonstrated.
- The Reneal teacher/admin interface was used to:
  - mirror a PDF document to client screens;
  - mirror video playback to client screens;
  - open an application on every client.
- The PDF files appeared to be stored on the LTSP or another local server, but this was not technically verified.
- Video mirroring ran over wired Ethernet.
- Mirrored video showed visible lag and screen tearing.
- The observed performance problem occurred during video mirroring, not during ordinary PDF use.
- VLC initially failed because of a file-path problem. A different media player was then used.

## LTSP room staff reports

School staff reported that:

- two laptops were broken;
- teachers use the LTSP room regularly for lessons;
- the central LTSP server sometimes fails;
- the room previously had internet access;
- website access could be restricted through a whitelist;
- internet does not currently work;
- the school has an unlimited cellular-data plan;
- poor reception is the reason internet is unavailable;
- teachers use Android phones to prepare and download lesson materials;
- teachers want to present material to the entire class.

The reason, frequency, recovery process, and operational impact of the reported LTSP server failures were not established. The internet topology and failure were not diagnosed during this visit.

For video and other shared material, teachers preferred one large front-of-class display, such as a smart board, television, or projector, rather than mirrored video on every laptop. Their described model was:

1. the teacher presents shared material on one large classroom display;
2. students use individual or shared computers for interactive work.

This whole-class display is a different requirement from the 24-inch workstation monitors in the Raspberry Pi room. Staff previously reported that those workstation monitors allow two or three students to share one computer, but that benefit was not directly observed during this classroom session.

### Unclear account arrangement

Staff described a numbered account arrangement, but the explanation remained unclear because of a language barrier.

The current uncertain understanding is that there may be student accounts, or that two or three students sharing a laptop may use numbered shared accounts corresponding roughly to workstations. The account numbers were initially mistaken for machine names. Staff described the arrangement as confusing.

The exact account model is unknown and requires later verification.

## Raspberry Pi/Ubuntu room direct observations

- The room contained 10 Raspberry Pi workstations running Ubuntu.
- No failed Raspberry Pi was identified during this visit.
- Hardware condition was not deeply inspected.
- The workstations used 24-inch monitors and wireless keyboards and mice.
- Three teachers were present.
- At least one teacher appeared to be preparing lesson material.
- Several students were briefly present and then left.
- Applications observed included office software, a browser, and a PDF reader.
- The original local server was not operational.

The server had previously provided local file sharing, Kiwix content, video storage, and internet gateway functions. Its failure mode was not diagnosed during this visit.

## Raspberry Pi/Ubuntu room staff reports

School staff reported that:

- teachers use Android phones to prepare and download teaching materials;
- teachers share documents during lessons;
- PDFs, exams, office documents, and learning materials are important use cases;
- teachers use PDF files containing exam questions while students answer on paper;
- stability is more important than comfort or additional features;
- wireless keyboards and mice are a major improvement;
- peripherals need labels so keyboards and mice remain associated with the correct workstation;
- headphones are acceptable and speakers would also be useful;
- the 24-inch workstation monitors allow two or three students to share one computer;
- the room is used for open-access or library-like activity as well as teacher preparation;
- more structured lessons would be useful, although the desired workflow and current blockers remain unclear.

The reported document-distribution workflow is:

1. a teacher downloads material on an Android phone;
2. the teacher transfers it to a USB drive;
3. the teacher visits each workstation;
4. the teacher copies the files one machine at a time.

Staff described one exam workflow: teachers use PDF files containing exam questions while students answer on paper. The visit did not establish whether this is the only exam workflow or whether computers are also used to prepare, distribute, take, or print exams.

## Storage and reset model

### Technical layout

The inspection clarified the client storage layout:

- The ordinary home-directory state is replaced with a clean copy after reboot.
- `Downloads` and `Documents` are mounted from a separate persistent partition and are not part of the reset area.
- A `share` directory is mounted from a network share when the local server is available.
- The `share` mount is currently inactive because the local server is not operational.
- The persistent partition exposed through `Downloads` and `Documents` appears to be approximately 6 GB.
- Vitali identified the small partition size as a configuration mistake in the team's 2024 installation.

### Teacher understanding

Teachers reported learning through experience that files saved in the ordinary reset area disappear after reboot. They understood that `Downloads` and `Documents` behaved differently, but the reset and persistence model had not been clearly explained or documented for them.

Teachers did not understand that deletion from the ordinary home state was an intentional consequence of the reset design. The distinction between reset and persistent locations was passed between teachers informally. As teachers changed, part of that operational knowledge was lost.

This was not a teacher error. The system depended on undocumented local knowledge about storage behavior.

### Current storage conflict

- Teachers store persistent teaching material in `Downloads` and `Documents`.
- Staff reported that the approximately 6 GB persistent partition is too small for the accumulated material.
- A teacher reported having to delete another subject teacher's material before copying new teaching files.
- The inactive `share` mount means the former network-based shared-content path is unavailable.

## Internet evidence

### Direct observations

- Internet access was unavailable in both rooms during the visit.
- The LTSP client network used wired Ethernet.
- The team's Raspberry Pi/Ubuntu installation used Wi-Fi.

### Reported by school staff

- Both rooms previously had internet access.
- The school has an unlimited cellular-data plan.
- Cellular reception is poor.

### Interpretation and limits

Vitali suspects that a cellular router may connect into the Ethernet network, but this was not verified. The relationship between the cellular service, Wi-Fi, and wired Ethernet, as well as the internet failure cause, remains unknown. The visit did not establish that internet at the school is inherently unusable or that any specific device is broken.

## Vitali's interpretations

- On two unannounced visits, the LTSP room was already in use for a full class session. Vitali interprets this as evidence that the Reneal system contains substantial field-tested operational knowledge and should not be dismissed merely as an old LTSP installation.
- From a user-facing perspective, the Reneal system appeared mature and robust. This was not a technical reliability assessment.
- The ability to enter administrative mode from an ordinary workstation validates, at the user-experience level, the UjimaOS design choice of allowing administration from an ordinary client after an authorization token is presented.
- The observed video-mirroring workflow was not usable enough for normal classroom video.
- Whole-class presentation and interactive computer work are separate needs that can work well together.
- A shared Excalidraw board may be worth demonstrating later because it is not UjimaOS-specific and could also work in the LTSP room.
- Teachers appeared to use only part of the available Reneal functionality. Training, complexity, relevance, time, or technical confidence may contribute, but no cause was established.
- Students were likely copying mathematics exercises from PDFs into notebooks and solving them there, but this was inferred rather than confirmed.
- Manual USB copying obstructs coordinated classroom use of the Raspberry Pi room.
- The storage problem reflects limited persistent capacity, an inactive shared-content path, and undocumented system behavior rather than teacher error.
- Current open-access use of the Raspberry Pi room does not establish that open access is the school's preferred model. It may reflect preference, technical limitations, organizational constraints, or a mixture of these factors.

## Unknowns requiring verification

- Exact number and technical condition of LTSP laptops
- Reason, frequency, recovery process, and impact of reported LTSP server failures
- Exact LTSP account model
- Storage location of PDFs used in the LTSP room
- Extent of Reneal functionality used in normal lessons
- Exact hardware and storage condition of each Raspberry Pi workstation
- Failure mode of the original Raspberry Pi local server
- Whether the Windows computer provides any current file-sharing role
- Whether the school uses other exam workflows in addition to displaying PDF questions while students answer on paper
- Desired structured-lesson workflow and current blockers in the Raspberry Pi room
- Relationship between cellular service, Wi-Fi, and wired Ethernet; reception measurements; and internet failure cause

## Possible next visit

A future visit is expected to inspect unresolved technical conditions in the Raspberry Pi/Ubuntu room and gather additional evidence.

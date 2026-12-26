---
title: aktujo
subtitle: Your documents, kept safe – end to end
version: 0.3
status: Draft
---

> [!NOTE]
> Outline, from the falkOSS idea "Dokumentenverwaltung und Datenplattform" and the planning of 2026-11-04; brought to
> the state of aktujo 0.7.0 on 2026-12-26.
> Notes like this one and the section "Open points" stay in the Markdown only – the PDF leaves them out. Statements
> that are not verified yet are marked **OPEN**.

## 1. Summary

aktujo takes care of the whole life of a document: **capture** it – scanned, photographed or uploaded –, **improve**
it, **read** and **label** it, keep every **version** of it safe, **find** it, **share** it and run it through
**workflows** – approved by one person, signed by the next –, every step in an **audit log**. Documents stay where their
owners want them: end-to-end encrypted on their own devices, synced through a relay that cannot read them, or on a server
of their own or of their organisation, which can.

aktujo is built for every size: from an app on one computer to a cluster run by a Kubernetes operator with PostgreSQL
and S3-compatible storage – one edition, the same software. It is written in Rust, on the foundation of kernoid
(storage, encryption, sync), and is a library as well: aktujo runs as an application of its own, and other applications
can build it in – in the falkOSS family spezado (accounting) and notenwart (sheet music).

aktujo is free software published by falkOSS: **everything included** – no paid edition, no licence keys – and **no
telemetry**.

This paper describes where aktujo is going. What version 0.7 does already and what is still planned is in section 10.

## 2. The problem

Paper and PDFs pile up in every household and every organisation: notices, contracts, policies, payslips, medical
letters, warranties, invoices. Handling them takes several tools – a scanner app, a cloud folder, a document manager,
a service for signatures, e-mail for approvals – and each of them holds a copy, while nobody can say afterwards who
saw, changed, approved or signed what. The documents are among the most personal data there is,
yet most of these tools keep them readable to whoever runs the server.

Free document managers exist, but they are servers: they need to be installed and run, they keep documents
unencrypted, and taking a picture with a phone or signing a document needs other tools (assessment, **OPEN**: to be
verified against paperless-ngx and others before publication).

And every application that wants to work offline, sync between devices and encrypt end to end builds that layer
again – in the falkOSS family alone there are three ways of storing files today.

## 3. Principles

- **Your documents, your choice of place.** Local-first: aktujo works on one device without any server. Syncing over a
  relay or through a server – later also directly between one's own devices – is a choice, not a requirement.
- **Sealed end to end.** What leaves a device is encrypted; a relay stores and passes on what it cannot read. The one
  exception is chosen, not hidden: a server that people use from their browsers holds the keys and can read its spaces.
  It belongs where its operator may read them – an office, a school, a club.
- **The original stays the original.** Every document is kept byte for byte, named by its hash; a change makes a new
  version, never overwrites. Everything aktujo reads from it is a **suggestion** that a person confirms – nothing is
  changed behind their back.
- **Every step on record.** Who added, opened, changed, shared, approved or signed a document is written to an audit
  log that cannot be changed unnoticed.
- **One edition for everyone.** The same software for one person and for an enterprise; every feature free.
- **No telemetry.** aktujo connects only where it is needed or where its user asks it to.
- **Built to be built in.** The core is a set of libraries with a stable interface, so other applications can use it
  instead of writing their own.

## 4. The life of a document

| Step | What aktujo does |
|---|---|
| **Capture** | Upload files and folders, import from a scanner or by mail; later the mobile app photographs paper directly. |
| **Improve** | Tools for scans and photos: find the page's edges, straighten a page shot at an angle (perspective), crop, rotate, black and white or greyscale, contrast; several pages into one document. |
| **Read** | The text layer of digital PDFs, OCR for scans. aktujo suggests the kind of document and its fields from rules that are data – kinds and rules a person defines for their own documents, whether letters, sheet music, research papers or a collection of books; templates to start from; programs that build aktujo in bring the rules of their trade. |
| **Label** | Folders, kinds of documents and own fields; suggested from rules and from what was labelled before, confirmed by a person; rules that file new documents on their own once trusted. |
| **Version** | Every change – a new scan, an edited page, a signature – is a new version beside the old ones; any version can be opened, compared and restored. |
| **Keep** | Originals by hash and an event log of every change; encrypted on the device and on the way; retention and deletion by rule. |
| **Find** | Full-text search, also over encrypted documents on the device that holds the key; filters by kind, sender, date and field. |
| **Share** | With people and devices, by role (admin, user, guest or one of your own) and right; whole spaces, folders or single documents, also until a date; guest links for people without aktujo – a household, a team, a tax adviser who may only read. |
| **Workflows** | Chains of steps across people: first person A approves, then person B signs, then person C countersigns or files – in order or side by side, with reminders, comments, rejections and a deadline per step; templates for recurring chains such as invoice approval, contracts or applications. |
| **Sign** | Check the signatures of documents that arrive; sign as a step of a workflow or on its own – also people without an account, by link; qualified signatures through the providers that are allowed to issue them (OPEN, see 7). |
| **Audit** | One log per document and per workspace: who did what and when, chained by hash and signed, so a gap or a change shows; exported as a report with the document. |
| **Hand over** | Pass a document on without copying it – an invoice becomes a receipt in spezado, same original, same hash; export everything at any time in an open format. |

## 5. Where it runs

| Setting | What it is |
|---|---|
| **One computer** | The app with its data in a folder and SQLite; no server, no account. |
| **Own devices** | The same, synced between laptop, desktop and phone through a relay that cannot read the data; later also directly between the devices. |
| **A server of one's own** | `aktujo serve` with accounts, on a virtual machine or a small machine at home, later also as a simple Docker Compose installation; the web app for every browser. The accounts are its own, on PostgreSQL, or at an OpenID provider, with everything in one folder. |
| **An organisation** | The same server for one or several organisations, with PostgreSQL and S3-compatible object storage; login with OpenID Connect – for example through kernoid. Later Kubernetes for high availability: an operator that installs, updates and scales aktujo across several nodes. |

The data is to stay the same in every setting, so that moving from one to the next is a sync, not a migration.

## 6. Built in, or on its own

aktujo is built in two layers of Rust libraries. The foundation is kernoid's: storage of originals (folder, S3), the
event log with sync, members and keys with end-to-end encryption. On it are aktujo's own: the document model, kinds and
rules, recognition, the scan tools and an SDK that joins them. The libraries of both layers are under the MIT licence, so
any application may build them in – also apps published in app stores. The relay is a program of kernoid's, run by
oneself.

- **spezado** is to keep its receipts in it and read invoices with it.
- **notenwart** is to read sheet music with its recognition.
- **kernoid** brings the foundation, the relay and, in an organisation, the accounts.
- **aktujo itself** – command line, terminal, web app, later desktop and mobile apps – is the application anyone can
  use on its own, without any of the others.

Recognition is written in Rust so that it runs everywhere – on servers, on phones, in the browser – also over
documents only the device can decrypt; established external programs (for example Tesseract) can be plugged in.

## 7. Security, audit and signatures

- **Encryption:** XChaCha20-Poly1305 for the content; keys are sealed with X25519 and ML-KEM-768 together and signed
  with Ed25519 and ML-DSA-65 together, so that both the classical and the post-quantum half would have to be broken.
  Every space has its members, every member their devices and keys, every device what it needs. An independent review
  of the cryptography is still to be done (OPEN).
- **Audit log:** every step is an event of the log the sync is built on – signed by the device that wrote it and
  chained by hash, so it is complete and cannot be changed unnoticed; in an organisation it can be kept longer than
  the documents it describes (OPEN: retention rules, GoBD).
- **Recovery** of a space on one's own devices, without a server that could read along: a recovery code, a second device, or – in an organisation –
  a recovery the organisation holds, if it chooses so.
- **Signatures** in three steps: first checking the signatures of incoming documents (PAdES); then signing within
  workflows – simple and advanced electronic signatures under eIDAS, with identities from an OpenID Connect provider such
  as kernoid; then qualified signatures through those who are allowed to issue them: qualified trust service
  providers and the European Digital Identity Wallet. aktujo does not become a trust service provider itself.
  **OPEN:** the legal requirements per kind of document, the state of the German wallet, Rust libraries for PAdES.

## 8. Licences and governance

aktujo is free software published by falkOSS – everything included, no telemetry. The program is under
AGPL-3.0-or-later; the libraries other projects build on and the apps for the app stores are under MIT; this text is
under CC BY 4.0.

## 9. The name

```
akto   a document that attests something
 -ujo  a container for it
      → aktujo
```

*aktujo* is Esperanto for a document folder. *akto* is an official document that attests something – a notice, a
contract, a certificate – and the suffix *-ujo* makes a container for it. The Reta Vortaro, one of the standard
dictionaries, describes an *aktujo* as a container for documents, at its simplest a folded sheet of cardboard [1].
Said ak-TU-jo, stressed on the second-to-last syllable like every Esperanto word.

## 10. Where it stands, and the roadmap

Version 0.7 (December 2026) is a program for one's own computer – Linux, macOS and Windows, in the browser, the
terminal and on the command line – and, new in this version, a server for many people. Before version 1.0 the format of
the data may still change.

| Part | State |
|---|---|
| Storage of originals, event log, encryption | in 0.7, on kernoid's foundation |
| Capture (upload, watched folders), improve, read (text layer, OCR), kinds and fields as suggestions, folders, versions, search, export | in 0.7 |
| `aktujo-minimal`, without scanning and OCR | in 0.7 |
| Sync between devices and sharing through a relay; roles, groups, locks, retention, guest links | in 0.7 |
| Server for organisations: accounts of its own or at an OpenID provider, PostgreSQL or SQLite, S3; one process, in the browser | in 0.7 (OPEN: certificates by ACME are not tried yet, large archives not measured) |
| Apps for computers and phones, with the camera | in work |
| The apps at a server; several processes side by side | planned |
| Docker Compose; the Kubernetes operator for high availability | planned |
| The audit log as a report with the document | planned |
| Direct sync between devices | planned |
| Workflows and signatures: checking signatures, approval chains, signing, then qualified signatures | planned |
| Import from other programs | later (OPEN: when) |

## Sources

[1] Reta Vortaro, article *akt/o*, entry *aktujo*. <https://www.reta-vortaro.de/revo/art/akt.html> (retrieved
2026-11-04).

---

## Open points

- OPEN: weaknesses of other document managers (paperless-ngx and others), verified in their repositories and issues.
- OPEN: Rust libraries for PAdES (maturity, licence, WASM).
- OPEN: eIDAS levels per kind of document, EUDI Wallet (Germany), qualified providers (CSC API).
- OPEN: workflow model (sequential, parallel, conditions) – an own format or BPMN as import.
- OPEN: direct sync between devices (transport, reaching devices behind NAT).

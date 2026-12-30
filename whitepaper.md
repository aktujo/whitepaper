---
title: aktujo
subtitle: Your documents, kept safe – end to end
version: 0.5
status: Draft
---

> [!NOTE]
> Written anew on 2026-12-29 after the whitepaper rule of falkoss/starterpack (docs/practices.md, "The whitepaper"): why
> and where to, not how far. The former version (0.3) is in this repository's history; what it said about the state of
> aktujo is in the main repository. Notes like this one and the section "Open points" stay in the Markdown only – the PDF
> leaves them out. Statements that are not verified yet are marked **OPEN**.

*This paper says why aktujo exists and what it wants to become. What it can do today is in the
[main repository](https://github.com/aktujo/aktujo).*

## 1. The problem

Every life leaves a trail of documents. A birth certificate, a school report, an employment contract, a doctor's letter,
a tenancy agreement, a will. Every organisation has its own: invoices, minutes, permits, personnel files. Most of them
are looked at once and then lie somewhere for years – until the day one of them decides something. Then it has to be
found, it has to be the right version, and sometimes somebody has to believe that it was never altered.

Few things say more about a person. Together, a household's documents tell what its members earn, what they suffer from,
whom they married and from whom they parted, what they own and what they owe.

And yet this is how they are usually kept: some in a folder on a shelf, some in an e-mail inbox, some in a photo gallery
between holiday pictures, some with a cloud provider, a few on a laptop nobody has backed up. Five questions show what is
wrong with that:

- **Would you find it?** Not "is it somewhere", but: now, on the phone, at the counter of an office.
- **Who else can read it?** Whoever runs the place where the documents lie, as long as they lie there in the clear.
- **Is it still the original?** A scan that was cropped, a contract that exists in three versions, a file that was
  overwritten: often nobody can say any more what was there first.
- **Who agreed to it?** Approvals live in e-mails, signatures in the service of yet another provider, and a year later
  no one can put the two back together.
- **Will it still open in twenty years?** And if not for you, then for the person who needs it when you are no longer
  there? Accounts are closed, programs disappear, passwords are taken to the grave.

There is a tool for each of these questions. That is the problem: each tool holds a copy of its own, and we know of
none that answers all five.

## 2. How it came to this

The wish is old. In July 1945 the engineer Vannevar Bush described the *memex*, a desk in which a person stores all their
books, records and communications and finds them again faster than in any cabinet [1]. It was a private device. What was
in it belonged to the person who sat at it.

It came differently. Documents did become digital, but in two places that Bush's desk did not foresee.

The one is **somebody else's computer**. Storage in the cloud solved the most tedious part, having everything on every
device, and it did so well that the price was easy to overlook. The price is that the provider holds the documents
*and* the means to read them. Trust took the place of the lock.

The other is **a server of one's own**. Those who did not want to pay that price began to build. *Paperless* began in
2015, when one person wanted to get a handle on the paper that their visa applications brought with them. It became so
popular that it grew too much for them. But it was free, so others could carry it on, first as *Paperless-ng* and
today as *paperless-ngx* [2, 3]. It showed three things: how many people want to have their documents in their own
hands, that a free program can outlast the strength of the person who began it – and that until now all this has meant
running a server.

So a choice remained that should not be one: convenient and read along, or private and an administrator in one's spare
time.

## 3. What there is today

**paperless-ngx** is a well-known free document archive, and for good reason. It recognises text in more than a
hundred languages, files by rules or by learning from what was filed before, fetches mail, knows permissions for
single documents, keeps the original beside an archival copy, several versions of a file and a history of the changes
[2, 4]. Whoever runs a server at home and trusts it is well served by it.

It leaves off where aktujo begins, and it says so itself. Its documents are stored in clear text, without encryption, and
its own README therefore advises never to run it on a host one does not trust; the safest place is a server at home, with
backups [5]. It is a web application with a database and a message broker [6]: without the server there is no archive. The apps
for phones come from the community, not from the project [2]. Its workflows file, tag, mail and notify; a step in which a
person approves or signs is not among those the documentation lists [7].

**Docspell** has a similar aim. It suggests correspondents, tags and dates by learning from what is there, and shares
documents through links. It, too, is a server, made of several parts, and its list of features names no encryption of
what it stores [8, 9].

**Mayan EDMS** comes from the other side, the organisation. It has versions, roles, a record of every action, and a
workflow engine that knows states such as review and approval, and it checks digital signatures and can record
handwritten ones [10]. It is built as a server installation – at least 4 GB of memory and PostgreSQL [11] –, not for the
phone of someone who has just received a letter.

**Papra** is younger and deliberately simple. It can encrypt what it stores, every document with a key of its own. But the
key that opens those keys belongs to whoever runs the instance, and its documentation says plainly what follows: if the
whole instance is compromised, the documents are accessible [12].

**Cloud storage with end-to-end encryption**, such as the encrypted folders of Nextcloud, protects the content even from
the server [13]. But it keeps files, not documents: a folder does not know that it holds a contract, when that contract ends,
or who has agreed to it.

None of this is a reproach. Each of these programs does well what it set out to do. But whoever wants a document to be
unreadable to the server **and** easy to find, unaltered **and** easy to work with, private **and** shared with the right
person, has to choose today.

This is the gap that aktujo is made for. It does not close it in one day, and approvals and signatures are a part that
is still to come. How far it has got is in the [main repository](https://github.com/aktujo/aktujo).

## 4. The idea

**The document stays with the person, not with the server.** Everything else follows from that.

If the archive lives on the devices of the people it belongs to, it needs no server to work. A server becomes what it
should be: a help for syncing, not the place where the documents are. What only passes through need not be readable
there. And what is recognised, sorted and searched on one's own device can be found without anybody else reading it.

Seven principles come out of this:

- **Your documents, your choice of place.** One device, several, a server of one's own, an organisation. Moving from one
  to the next is a sync, not a migration.
- **Sealed end to end.** What leaves a device is encrypted. There is one exception, and it is chosen, not hidden: a server
  that people use from their browsers can read what it shows them. It belongs with an operator who may read it – an
  office, a school, a club.
- **The original stays the original.** A document is kept byte for byte and named by its content. A change is a new
  version, never the end of the old one.
- **The machine suggests, a person decides.** Text recognition and rules take over the tedious part. What a document is
  and says is confirmed by someone who has read it.
- **Every step on record.** Who added, changed, shared, approved or signed something is written into a log that cannot be
  altered unnoticed.
- **Able to forget.** An archive that cannot delete anything is a trap. Whoever may do so can remove a document for
  good. What stays is that something was deleted, by whom and when – not what it said.
- **Built to be built in.** Sheet music, receipts and research papers are documents, too. Instead of every program
  inventing its own store for them, they can share one that is made well.

aktujo does not begin at zero. Storing, encrypting, syncing and sharing are not questions about documents, and they
are answered in [kernoid](https://kernoid.org), the core that aktujo is built on. The difference is simple: kernoid
keeps files, aktujo understands documents. A file has a name and a size. A document is a contract, a receipt or a
certificate; it has a date, a deadline and a history, and somebody has agreed to it or not.

## 5. What has to last

An archive that only its owner can open has a weak spot, and that is the owner. A provider who holds the keys can help
somebody who has forgotten their password. aktujo cannot, and this is no oversight: whoever could help could also
read. Proton, which encrypts mail and files, says it just as plainly: without a method of recovery, one risks losing
access to one's data for good [14].

With a single message that is annoying. With an archive that is to last for decades it is the most important question
of all, because in the course of a life everything happens that can happen.

**Something gets lost.** A phone falls into a lake, a laptop is stolen. An archive that is on several devices survives
that. For the day when all of them are gone there is a recovery code, on paper, in a place that one would also choose
for a spare key. A good program asks for this before there is anything to lose, in plain words, and does not hide it
in the settings.

**Somebody dies.** That is the very moment when documents are needed: the insurance policy, the deed to the house, the
account nobody knew about. Others have found ways. With Apple one can name a person who gets access after one's death,
with a key and the death certificate [15]. With Bitwarden a trusted person can ask for access and gets it after a
waiting time, unless the owner refuses [16]. In aktujo, too, one should be able to settle during one's lifetime who
may open what one day, without anybody getting in unnoticed.

**The program goes out of use.** Every program does at some point, and this one will, too. That is why the originals
stay as they came, byte for byte, in their own format. And that is why the whole archive can be put into an ordinary
folder at any time, with everything that was read, filed and decided beside it, in a form that people and other
programs can read. An archive is only as good as the way out of it.

**Some paper has to stay paper.** A scan is not always worth as much as the sheet. In Germany, for example, a will
made without a notary has to be written and signed by hand [17]. The scan helps to find it. It does not replace it.
An archive should know this about a document and say where the paper lies.

Safe does not only mean that no stranger gets in. It also means that the right person still does.

## 6. The vision

A letter arrives. You hold the phone over it, and it is where it belongs: straightened, readable, recognised as what
it is, with its deadline noted. Most paper can go after that. For the few sheets that have to stay, it says so, and
where they lie. In ten years you will find it with two words, and you will be able to show that it is the same one.

Your partner has it as well, because you share the folder. Your tax adviser sees this year's receipts until the end of
the month. Then the door closes. What they have taken along by then they keep, as they would with paper. The provider
who carries all this from device to device knows that something was carried, but not what.

In a club, the treasurer submits an invoice, the chair approves it, a third person signs. Nobody sends an attachment. A
year later the auditors do not ask around; they read the log.

And one day somebody is no longer there. The daughter does not have to search through drawers or guess passwords. She
opens what was meant for her, finds the insurance policy and reads where the will lies. What was not meant for her
stays closed.

An office with a thousand employees uses the same software as the family next door. Not a smaller one and a bigger one,
but the same, with every feature, because privacy is no premium feature.

And when someone writes a program for something nobody has thought of yet, a register of old recipes or the archive of a
village, they do not have to solve again how documents are kept safe, synced and shared. That part is there, and it is
free.

That is the aim: **a place for documents that is as private as the drawer at home and as handy as the cloud** – and that
lasts as long as the documents have to. Whoever wants to leave can take everything along, in formats that other programs
read.

## 7. Why free and open

An archive is a promise over decades. Contracts, certificates and records of property outlive companies, price lists
and business models. Whoever entrusts their documents to a program must be able to open them even when its makers no
longer exist. That is possible only if anyone may read, run and carry on the program and the format. The story of
*Paperless* shows that this is more than a theory: the first project ended, and the archives lived on.

Encryption needs openness for another reason: "we cannot read your documents" is a sentence one should not have to
believe. It has to be possible to check it.

aktujo is therefore free software. It is published by [falkOSS](https://falkoss.org), which is being founded to work
for the common good and measures itself against its [manifesto](https://github.com/falkoss/manifesto). The program is
under AGPL-3.0-or-later, so that improvements stay free even when someone offers it as a service; the libraries and
the apps are under MIT, so that any program may build them in. There is one edition with everything in it, and no
telemetry. A program that keeps people's most personal papers has no business reporting on them.

## 8. The name

```
akto   a document that attests something
 -ujo  a container for it
      → aktujo
```

*aktujo* is Esperanto for a document folder. *akto* is an official document that attests something – a notice, a
contract, a certificate – and the suffix *-ujo* makes a container for it. The Reta Vortaro, one of the standard
dictionaries, describes an *aktujo* as a container for documents, at its simplest a folded sheet of cardboard [18].
Said ak-TU-jo, stressed on the second-to-last syllable like every Esperanto word.

The mark shows just that: a folder with a sheet in it and a keyhole in its front. A folder keeps things together. The
keyhole says who may open it: whoever has the key, and nobody else.

## Sources

Web pages retrieved on 2026-12-29 unless noted otherwise.

[1] Vannevar Bush, *As We May Think*, The Atlantic, July 1945. <https://www.w3.org/History/1945/vbush/vbush.txt>

[2] paperless-ngx, documentation, start page (features, community apps, history). <https://docs.paperless-ngx.com/>

[3] The Paperless project, README (beginning, handover) and repository (created in December 2015).
<https://github.com/the-paperless-project/paperless> (retrieved 2026-12-30)

[4] paperless-ngx, documentation, usage (originals, versions, history of changes) and permissions.
<https://docs.paperless-ngx.com/usage/>, <https://docs.paperless-ngx.com/permissions/>

[5] paperless-ngx, README, "Important Note". <https://github.com/paperless-ngx/paperless-ngx>

[6] paperless-ngx, documentation, installation without containers. <https://docs.paperless-ngx.com/bare-metal/>

[7] paperless-ngx, documentation, workflows. <https://docs.paperless-ngx.com/workflows/>

[8] Docspell, documentation, features. <https://docspell.org/docs/features/> (retrieved 2026-12-30)

[9] Docspell, README. <https://github.com/eikek/docspell> (retrieved 2026-12-30)

[10] Mayan EDMS, documentation, features. <https://docs.mayan-edms.com/chapters/features.html>

[11] Mayan EDMS, documentation, requirements. <https://docs.mayan-edms.com/chapters/requirements.html>

[12] Papra, documentation, document encryption. <https://docs.papra.app/guides/document-encryption/>

[13] Nextcloud, encryption. <https://nextcloud.com/encryption/>

[14] Proton, support, *Proton Account recovery explained*. <https://proton.me/support/set-account-recovery-methods>
(retrieved 2026-12-30)

[15] Apple, support, *How to add a Legacy Contact for your Apple Account*. <https://support.apple.com/en-us/102631>
(retrieved 2026-12-30)

[16] Bitwarden, help, *About Emergency Access*. <https://bitwarden.com/help/emergency-access/> (retrieved 2026-12-30)

[17] German Civil Code (BGB), section 2247. <https://www.gesetze-im-internet.de/englisch_bgb/englisch_bgb.html>
(retrieved 2026-12-30)

[18] Reta Vortaro, article *akt/o*, entry *aktujo*. <https://www.reta-vortaro.de/revo/art/akt.html> (retrieved
2026-11-04)

---

## Open points

- OPEN: whether Mayan EDMS signs documents itself; its documentation speaks of checking signatures and of detached ones.
- OPEN: that paperless-ngx has no approval or signing step rests on its documentation's list, not on its source code.
- OPEN: an independent review of aktujo's cryptography; the vision above depends on it.
- OPEN: access for somebody else after one's death or in an emergency is an aim; how it works without a server that decides
  is not designed yet.

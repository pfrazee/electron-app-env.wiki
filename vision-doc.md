

Patchwork is a user-driven applications network.


## Vision

Our vision is to create a community-authored, open-source system.

In this network, host-servers are not the authorities of data, identity, or software.
Instead, the users publish applications themselves, run the apps on their devices, and sync with peer-to-peer protocols.

We solve:

 - Hostless data syncronization, with a distributed gossip mesh.
 - User-identity, with a cryptographic social network.
 - Secure software-publishing and -updating, using community signatures, checksums, and audits.



## Overview

Secure Scuttlebutt is the backbone of Patchwork.
It is a peer-to-peer log store used as a database, identity provider, and messaging system.
It features global replication, file-syncronization, and end-to-end encryption.

Importantly, Secure Scuttlebutt is an *extensible* database.
Patchwork loads user-published javascript to add features to SSB.
The default APIs include social profiles, discussion threads, file publishing, encrypted messaging, and search.
Users can quickly write new applications on the network, using these APIs.

New APIs and applications are published on SSB.
After receiving cryptographic signatures from programmers and auditers, the plugins install automatically.
This makes Patchwork an ever-growing ecosystem of user-created software.




## Default APIs

Patchwork comes with basic SSB plugins already installed.

```js
// social graph
ssb.contacts.follow(userId, cb)
ssb.contacts.unfollow(userId, cb)
ssb.contacts.flag(userId, reason, cb)
ssb.contacts.unflag(userId, cb)
ssb.contacts.friends(userId, cb)
ssb.contacts.followers(userId, cb)
ssb.contacts.following(userId, cb)
ssb.contacts.flaggers(userId, cb)
ssb.contacts.flagging(userId, cb)
ssb.contacts.followGraph(cb)
ssb.contacts.flagGraph(cb)
ssb.contacts.changeStream()

// user, file, and message "profiles"
ssb.about.set(id, KVs, cb)
ssb.about.get(id|ids, [key|keys], cb)
ssb.about.getStream(id|ids, [key|keys], cb)

// general naming
ssb.names.signifier(id, cb)
ssb.names.signified(name, cb)

// discussion threads
ssb.threads.startPublic(text, { channel: }, cb)
ssb.threads.startPrivate(text, { recps: }, cb)
ssb.threads.reply(threadId, text, cb)
ssb.threads.tree(threadId, cb)
ssb.threads.flat(threadId, cb)
ssb.threads.summary(threadId, cb)
ssb.threads.list({ channel: })

// inbox
ssb.inbox.add(...)
ssb.inbox.remove(...)
ssb.inbox.mark(...)
ssb.inbox.markAll(...)
ssb.inbox.count(...)
ssb.inbox.list(...)
ssb.inbox.changeStream(...)

// general voting
ssb.vote.up(id, value, [reason], cb)
ssb.vote.down(id, value, [reason], cb)
ssb.vote.remove(id, cb)
ssb.vote.get(id, cb)

// files
ssb.blobs.checkin(...)  // file path -> blobstore
ssb.blobs.checkout(...) // blobstore -> file path
ssb.blobs.add(...)      // write stream -> blobstore
ssb.blobs.get(...)      // blobstore -> read stream
ssb.blobs.have(..., cb) // do we have the blob?
ssb.blobs.want(..., cb) // find the blob, please

// links
ssb.links. ...

// search
ssb.search. ...

// low-level
ssb.*
```


----


## What we want people to do

- Be excited when they see the APIs
- Publish new APIs for each other
- Audit software for each other
- Reskin each others' software
- Apply high standards.
  - We dont want bad code to proliferate. In fact, we need to take great care that good code rises to the top.
  - We dont want feel-good security signoffs. We want people to actually read all code and be 100% certain.
- Integrate applications fairly directly (linking to each other, at least)




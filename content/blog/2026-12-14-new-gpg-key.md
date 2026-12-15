---
title: ...and speaking of changes, GPG key update.
date: 2026-12-14
categories:
  - Security
---
I've updated my GPG key for ...reasons.  Not that I'm particularly paranoid re: the recent /sturm und drang/ regarding AI and post-quantum cryptography, but...  Well, when you look at what the folks who _are_ in the know are doing, better to be safe than to be sorry.  SO, I'm going back to RSA (4096) keys instead of trusting in ed25519 keys.  Yes, it takes longer to encrypt and decrypt, but, more of the systems that I touch support RSA4096 than ECDSA P-384, which would otherwise have been my preferred option.

Anyway, here is the [signing statement](/2026/12/14/gpg-key-update.md), and here is the [signature](/2026/12/14/gpg-key-update.md.sig), containing both my old and new GPG keys.
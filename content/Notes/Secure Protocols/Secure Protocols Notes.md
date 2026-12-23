# Secure Protocols: Class Notes

These notes cover **identification protocols, the Schnorr scheme, key distribution, key agreement, and secret sharing**. Each protocol is presented step by step, with diagrams, worked examples, common attacks, and ways to address them.

A colour **PDF version** of these notes is included in this repository: [`Secure_Protocols_Study_Notes.pdf`](/Notes/Secure-Protocols/Secure_Protocols_Study_Notes.pdf).

## Contents

- [**Before you start**](#before-you-start)
- [**Part 1. Identification**](#part-1-identification)
- [**Part 2. The Schnorr Identification Scheme**](#part-2-the-schnorr-identification-scheme)
- [**Part 3. Key Distribution: Predistribution and Session Keys**](#part-3-key-distribution-predistribution-and-session-keys)
- [**Part 4. Better Key Distribution, Key Agreement, Secret Sharing**](#part-4-better-key-distribution-key-agreement-secret-sharing)
- [**Quick reference**](#quick-reference)

<details>
<summary><b>Detailed contents (all sections)</b></summary>

- [**Before you start**](#before-you-start)
  - [Notation](#notation)
- [**Part 1. Identification**](#part-1-identification)
  - [1.1 Three ways to prove who you are](#11-three-ways-to-prove-who-you-are)
  - [1.2 Attack model and goal](#12-attack-model-and-goal)
  - [1.3 The simplest scheme and the replay attack](#13-the-simplest-scheme-and-the-replay-attack)
  - [1.4 Password-based identification](#14-password-based-identification)
  - [1.5 Identification with a one-way hash chain](#15-identification-with-a-one-way-hash-chain)
  - [1.6 Challenge-and-response with a MAC](#16-challenge-and-response-with-a-mac)
  - [1.7 A parallel session attack on the basic scheme](#17-a-parallel-session-attack-on-the-basic-scheme)
  - [1.8 The secure challenge-and-response scheme](#18-the-secure-challenge-and-response-scheme)
  - [1.9 Assumptions](#19-assumptions)
  - [1.10 Security analysis (informal proof)](#110-security-analysis-informal-proof)
  - [1.11 The intruder-in-the-middle scenario](#111-the-intruder-in-the-middle-scenario)
  - [1.12 Mutual identification](#112-mutual-identification)
  - [1.13 Naive mutual challenge-and-response and its parallel session attack](#113-naive-mutual-challenge-and-response-and-its-parallel-session-attack)
  - [1.14 The secure mutual scheme](#114-the-secure-mutual-scheme)
  - [1.15 The public-key setting: PKI and certificates](#115-the-public-key-setting-pki-and-certificates)
  - [1.16 Public-key mutual identification protocol](#116-public-key-mutual-identification-protocol)
- [**Part 2. The Schnorr Identification Scheme**](#part-2-the-schnorr-identification-scheme)
  - [2.1 What it does](#21-what-it-does)
  - [2.2 Parameters and keys](#22-parameters-and-keys)
  - [2.3 The protocol (three flows)](#23-the-protocol-three-flows)
  - [2.4 Why an honest run always works (completeness)](#24-why-an-honest-run-always-works-completeness)
  - [2.5 Worked numerical example](#25-worked-numerical-example)
  - [2.6 Efficiency](#26-efficiency)
  - [2.7 Security: three basic observations](#27-security-three-basic-observations)
  - [2.8 Schnorr’s theorem](#28-schnorrs-theorem)
  - [2.9 A tool: an approximation](#29-a-tool-an-approximation)
  - [2.10 The matrix picture](#210-the-matrix-picture)
  - [2.11 Heavy rows](#211-heavy-rows)
  - [2.12 Algorithm B (the key-extractor)](#212-algorithm-b-the-key-extractor)
  - [2.13 Why B is fast](#213-why-b-is-fast)
  - [2.14 Zero-knowledge proof of knowledge](#214-zero-knowledge-proof-of-knowledge)
- [**Part 3. Key Distribution: Predistribution and Session Keys**](#part-3-key-distribution-predistribution-and-session-keys)
  - [3.1 Three ways to establish keys](#31-three-ways-to-establish-keys)
  - [3.2 Long-lived keys and session keys](#32-long-lived-keys-and-session-keys)
  - [3.3 What each approach requires users to store](#33-what-each-approach-requires-users-to-store)
  - [3.4 Attack models and adversarial goals](#34-attack-models-and-adversarial-goals)
  - [3.5 The Blom KPS (case k = 1)](#35-the-blom-kps-case-k--1)
  - [3.6 Toy example](#36-toy-example)
  - [3.7 Security for k = 1: one outsider learns nothing](#37-security-for-k--1-one-outsider-learns-nothing)
  - [3.8 Two colluders break the k = 1 scheme](#38-two-colluders-break-the-k--1-scheme)
  - [3.9 Blom’s scheme for arbitrary k](#39-bloms-scheme-for-arbitrary-k)
  - [3.10 Tool: Lagrange interpolation, explained slowly](#310-tool-lagrange-interpolation-explained-slowly)
  - [3.11 Tool: bivariate interpolation, explained slowly](#311-tool-bivariate-interpolation-explained-slowly)
  - [3.12 Why k + 1 colluders break Blom](#312-why-k--1-colluders-break-blom)
  - [3.13 Why k colluders learn nothing, in slow motion](#313-why-k-colluders-learn-nothing-in-slow-motion)
  - [3.14 The Diffie–Hellman KPS](#314-the-diffiehellman-kps)
  - [3.15 Session key distribution: the big picture](#315-session-key-distribution-the-big-picture)
  - [3.16 The Needham–Schroeder SKDS](#316-the-needhamschroeder-skds)
  - [3.17 The Denning–Sacco known-session-key attack (1981)](#317-the-denningsacco-known-session-key-attack-1981)
  - [3.18 Simplified Kerberos V5](#318-simplified-kerberos-v5)
  - [3.19 Comments on Needham–Schroeder and Kerberos](#319-comments-on-needhamschroeder-and-kerberos)
- [**Part 4. Better Key Distribution, Key Agreement, Secret Sharing**](#part-4-better-key-distribution-key-agreement-secret-sharing)
  - [4.1 Improving the second flow of Needham–Schroeder](#41-improving-the-second-flow-of-needhamschroeder)
  - [4.2 The Bellare–Rogaway SKDS (1995)](#42-the-bellarerogaway-skds-1995)
  - [4.3 Diffie–Hellman key agreement](#43-diffiehellman-key-agreement)
  - [4.4 The intruder-in-the-middle attack](#44-the-intruder-in-the-middle-attack)
  - [4.5 The (simplified) Station-to-Station (STS) protocol](#45-the-simplified-station-to-station-sts-protocol)
  - [4.6 Key authentication and key confirmation](#46-key-authentication-and-key-confirmation)
  - [4.7 The Matsumoto–Takashima–Imai (MTI) protocols](#47-the-matsumototakashimaimai-mti-protocols)
  - [4.8 MTI/A0 key agreement](#48-mtia0-key-agreement)
  - [4.9 A parallel session attack on MTI/A0](#49-a-parallel-session-attack-on-mtia0)
  - [4.10 The triangle attack on MTI/A0](#410-the-triangle-attack-on-mtia0)
  - [4.11 A secure variation of MTI/A0](#411-a-secure-variation-of-mtia0)
  - [4.12 Secret sharing: (t, n)-threshold schemes](#412-secret-sharing-t-n-threshold-schemes)
  - [4.13 An (n, n)-threshold scheme](#413-an-n-n-threshold-scheme)
  - [4.14 The Shamir threshold scheme, explained slowly](#414-the-shamir-threshold-scheme-explained-slowly)
  - [4.15 Shamir worked examples](#415-shamir-worked-examples)
  - [4.16 Why t − 1 shares reveal nothing](#416-why-t--1-shares-reveal-nothing)
  - [4.17 Key distribution patterns (KDPs)](#417-key-distribution-patterns-kdps)
  - [4.18 A trivial example (n = 4, v = 6)](#418-a-trivial-example-n--4-v--6)
  - [4.19 A more interesting example (n = 7, v = 7)](#419-a-more-interesting-example-n--7-v--7)
- [**Quick reference**](#quick-reference)
  - [Attacks and their fixes](#attacks-and-their-fixes)
  - [Protocols at a glance](#protocols-at-a-glance)
  - [Details to remember](#details-to-remember)

</details>

---

## Before you start

The notes are arranged by topic. Each protocol is described message by message, followed by an explanation of how it works and where its weaknesses lie. Worked examples are included to make the calculations easier to follow.

### Notation

- **Alice, Bob** are the honest parties. **Oscar** and **W** are adversaries (attackers who can read and interfere with network traffic). **TA** is a trusted authority and **CA** a certification authority.
- **‖** means concatenation, i.e. gluing data one after another. `Alice ‖ r` is “the name Alice followed by the number r”.
- **x ←\$ S** means “pick x uniformly at random from the set S”.
- **MAC<sub>K</sub>(m)** is a short tag computed from message m and secret key K. Only someone who knows K can produce a valid tag, and anyone who knows K can recompute it to check one.
- **sig<sub>X</sub>(m)** is X’s signature on m; **ver<sub>X</sub>(m, s)** checks (with X’s public key) that s is a valid signature on m.
- **e<sub>K</sub>(m)** and **d<sub>K</sub>(c)** are encryption and decryption under key K.
- **`Z_p*`** is the set {1, …, p−1} with multiplication mod p. “α has order q” means q is the smallest positive number with α<sup>q</sup> ≡ 1 (mod p).

---

## Part 1. Identification

> [!NOTE]
> **Overview**
>
> How does Alice prove to Bob who she is when an attacker can hear everything? We start with schemes that fall to a replay, fix them with fresh random challenges and MACs, extend this to proving identity in both directions, and finish with public keys, certificates and signatures.


### 1.1 Three ways to prove who you are

Identification techniques fall into three categories:

- **Something you are** (biometrics): fingerprint, face, iris, voice.
- **Something you have** (a physical or digital token): smart card, security token, mobile phone.
- **Something you know** (a secret): password, PIN, passphrase.

Every protocol in Parts 1 and 2 is of the third kind: the prover (the party identifying herself) shows that she knows a secret, which is a password, a shared secret key, or a private key.

### 1.2 Attack model and goal

The setting is that Alice identifies herself to Bob.

- **Attack model:** the adversary can observe everything that Alice and Bob send to each other.
- **Adversarial goal:** impersonate Alice, meaning make Bob accept the adversary as Alice.

There are four common types of attack on a protocol:

- **Eavesdropping:** the adversary captures information sent during the protocol.
- **Modification:** the adversary changes information sent during the protocol.
- **Replay:** the adversary records information from one run and sends it again, to the same or a different party, possibly in a later run.
- **Denial of service (DoS):** the adversary stops or hinders legitimate parties from finishing the protocol.

Most of what follows is about replay and its close relatives.

### 1.3 The simplest scheme and the replay attack

Alice sends `ID(Alice), x` to Bob. Bob verifies x and accepts. Here x is whatever “proof” Alice uses.

> [!CAUTION]
> **Replay attack**
>
> Oscar listens to one earlier session and records `(ID(Alice), x)`. Later he sends exactly that message to Bob. Bob cannot tell it from a genuine one, so he accepts Oscar as Alice.


<p align="center"><img src="/Notes/Secure-Protocols/images/replay.svg" alt="Replay attack: Oscar resends a recorded message, and Bob cannot tell it from a genuine one." width="720"></p>
<p align="center"><sub><i>Replay attack: Oscar resends a recorded message, and Bob cannot tell it from a genuine one.</i></sub></p>

> [!NOTE]
> **Lesson**
>
> If the proof is the same every time, a recording of it is as good as the real thing. Every scheme below is a way of making each run different, so that an old recording is useless.


### 1.4 Password-based identification

- **Registration:** the prover P sends a secret value x to the verifier V, and V stores x.
- **Identification:** P sends x to V, and V checks it against what he stored.

This has the same structure as the simple scheme in 1.3: the message P sends is the same in every run, so an eavesdropper who sees x once can replay it.

### 1.5 Identification with a one-way hash chain

> [!NOTE]
> **Idea**
>
> Build a long list of values in which each value is the hash of the next one, and reveal them in reverse order, one per login.


**Setup.** H is a one-way hash function (easy to compute, infeasible to reverse). The prover picks a random k-bit string x₀ and defines x₁ = H(x₀), x₂ = H(x₁), and in general x<sub>i+1</sub> = H(x<sub>i</sub>). After ℓ steps, x<sub>ℓ</sub> = H<sup>ℓ</sup>(x₀), which is H applied ℓ times.

**Registration.** P computes x<sub>ℓ</sub> and sends it to V. V stores it as v ← x<sub>ℓ</sub>.

**The i-th identification (i = 1, …, ℓ).**

1. P computes x<sub>ℓ−i</sub> = H<sup>ℓ−i</sup>(x₀) and sends it to V.
2. V checks whether v = H(x<sub>ℓ−i</sub>).
3. If the check passes, V accepts and replaces v ← x<sub>ℓ−i</sub>.

<p align="center"><img src="/Notes/Secure-Protocols/images/hashchain.svg" alt="Hash-chain identification." width="720"></p>
<p align="center"><sub><i>Hash-chain identification.</i></sub></p>

**Walk-through.** In run 1, P sends x<sub>ℓ−1</sub>. V computes H(x<sub>ℓ−1</sub>) = x<sub>ℓ</sub>, which equals the stored v, so he accepts and now stores x<sub>ℓ−1</sub>. In run 2, P sends x<sub>ℓ−2</sub>; H(x<sub>ℓ−2</sub>) = x<sub>ℓ−1</sub> = v, so V accepts and stores x<sub>ℓ−2</sub>. This continues until run ℓ, where P sends x₀ itself and the chain is used up.

> [!NOTE]
> **Why replay fails**
>
> An eavesdropper in run i sees x<sub>ℓ−i</sub>. But V now stores exactly that value and expects the next login to be something that hashes to it, namely x<sub>ℓ−i−1</sub>. Replaying x<sub>ℓ−i</sub> fails because H(x<sub>ℓ−i</sub>) = x<sub>ℓ−i+1</sub>, which is not what V stores. To produce the right value the attacker would have to compute x<sub>ℓ−i−1</sub> from x<sub>ℓ−i</sub>, which means running H backwards, and one-wayness forbids that. The price is that a chain allows only ℓ logins.


### 1.6 Challenge-and-response with a MAC

Here Alice and Bob share a secret key K.

1. Bob sends Alice a fresh random **challenge** r.
2. Alice computes y = MAC<sub>K</sub>(r) and sends it back (the **response**).
3. Bob computes MAC<sub>K</sub>(r) himself and checks that it equals y.

<p align="center"><img src="/Notes/Secure-Protocols/images/cr.svg" alt="Challenge-and-response with a MAC: the challenge is new every time, so an old response is useless." width="720"></p>
<p align="center"><sub><i>Challenge-and-response with a MAC: the challenge is new every time, so an old response is useless.</i></sub></p>

Because r is new every time, an old response y belongs to an old r and does not help against a new challenge. Only someone who knows K can answer correctly.

### 1.7 A parallel session attack on the basic scheme

The scheme in 1.6 still has a flaw, which shows up when the adversary runs two sessions at once (“in parallel”). Oscar wants Bob to accept him as Alice.

> [!CAUTION]
> **The attack**
>
> 1. **Session 1.** Oscar contacts Bob pretending to be Alice. Bob sends the challenge r. Oscar cannot compute MAC<sub>K</sub>(r) because he does not know K.
> 2. **Session 2.** Oscar starts a second session with Bob and this time plays the verifier: he sends Bob the same value r as if it were a challenge.
> 3. Bob, who also knows K, answers with y = MAC<sub>K</sub>(r).
> 4. Oscar copies y into Session 1. Bob checks it, finds it correct, and accepts.


<p align="center"><img src="/Notes/Secure-Protocols/images/parattack.svg" alt="Parallel session attack: Oscar makes Bob compute the very tag Oscar needs." width="720"></p>
<p align="center"><sub><i>Parallel session attack: Oscar makes Bob compute the very tag Oscar needs.</i></sub></p>

> [!NOTE]
> **Why it works**
>
> The tag MAC<sub>K</sub>(r) says nothing about who produced it. Alice and Bob both know K, so either could have made it, and Bob has been tricked into answering his own challenge.


### 1.8 The secure challenge-and-response scheme

> [!TIP]
> **Fix**
>
> Put the prover’s name inside the MAC.


1. Bob sends a random challenge r.
2. Alice sends y = MAC<sub>K</sub>(Alice ‖ r).
3. Bob computes y′ = MAC<sub>K</sub>(Alice ‖ r) and checks y′ = y.

<p align="center"><img src="/Notes/Secure-Protocols/images/securecr.svg" alt="Secure version: the name Alice is inside the MAC. If Bob is tricked into answering, he computes the MAC of his own name followed by r, which is a different tag." width="720"></p>
<p align="center"><sub><i>Secure version: the name Alice is inside the MAC. If Bob is tricked into answering, he computes the MAC of his own name followed by r, which is a different tag.</i></sub></p>

Now the trick from 1.7 fails. If Bob is made to answer a challenge in Session 2, he plays the prover role and computes MAC<sub>K</sub>(Bob ‖ r), which is a different message from MAC<sub>K</sub>(Alice ‖ r). The tag he produces is useless in Session 1.

### 1.9 Assumptions

The security of this scheme depends on three assumptions:

1. The secret key K is known only to Alice and Bob.
2. Alice and Bob both have perfect random number generators (so challenges really are unpredictable).
3. The MAC is secure.

### 1.10 Security analysis (informal proof)

**What “secure MAC” means.** A MAC is **(T, q, ε)-secure** if an adversary who works for time at most T, and who has already seen valid tags for at most q messages, cannot construct a valid tag for any new message with probability greater than ε. In other words, forging a tag is possible only with a tiny probability ε.

The challenge r is a random k-bit string, so there are 2<sup>k</sup> possible challenges. To estimate Oscar’s chance of fooling Bob, consider three ways he might obtain a valid value of y = MAC<sub>K</sub>(Alice ‖ r):

1. **Could Bob have produced this tag in an earlier session?** No. Any tag Bob produced as a prover would be on the message Bob ‖ r′, not Alice ‖ r.
2. **Could Alice have produced it in an earlier session, with the same challenge r?** Only if Bob picks a challenge he has used before. For one specific earlier session the chance is at most 1/2<sup>k</sup>, and there are at most q earlier sessions, so the chance is at most **q/2<sup>k</sup>**.
3. **Could Oscar build a brand-new valid tag without K?** Only with probability at most **ε**, by the security of the MAC.

> [!IMPORTANT]
> **Conclusion**
>
> Adding the three cases, Oscar’s probability of deceiving Bob within time T is at most
>
> $\frac{q}{2^k} + \varepsilon$


So the scheme is as secure as its two ingredients: make k large and use a good MAC.

### 1.11 The intruder-in-the-middle scenario

Consider Oscar positioned between Alice and Bob. Bob’s challenge r passes through Oscar to Alice, and Alice’s response y = MAC<sub>K</sub>(Alice ‖ r) passes back through Oscar to Bob. If Oscar only relays the messages without changing them, Alice has still answered Bob’s challenge, so Bob can safely accept. The next section makes clear when this kind of interaction counts as a successful attack.

<p align="center"><img src="/Notes/Secure-Protocols/images/mitmrelay.svg" alt="Intruder in the middle who only relays: Alice really answered Bob’s challenge, so nothing is wrong." width="720"></p>
<p align="center"><sub><i>Intruder in the middle who only relays: Alice really answered Bob’s challenge, so nothing is wrong.</i></sub></p>

### 1.12 Mutual identification

**Mutual identification** means Alice and Bob prove their identities to each other in the same protocol.

**A secure mutual identification scheme must satisfy two conditions:**

1. If Alice and Bob are honest and the adversary is passive (only listens), both of them output “accept” in any session where they are the two participants.
2. If the adversary is active (tampers with messages) during a given flow of the protocol, then no honest participant outputs “accept” after that flow.

> [!NOTE]
> **Important observation**
>
> The adversary may stay passive until after one participant has accepted and only then start interfering. Then one honest participant may output “accept” while the other outputs “reject”. This is not a win for the adversary. The one who accepted did so while the session was still genuine, so the adversary did not achieve his goal, even though the session did not complete successfully.


### 1.13 Naive mutual challenge-and-response and its parallel session attack

**The protocol (three flows).** Alice and Bob share K. The tags are y₁ = MAC<sub>K</sub>(Alice ‖ r₁) and y₂ = MAC<sub>K</sub>(Bob ‖ r₂).

1. Bob → Alice: a random challenge r₁.
2. Alice → Bob: her own random challenge r₂ ←\$ {0,1}<sup>k</sup>, together with y₁ = MAC<sub>K</sub>(Alice ‖ r₁). Bob recomputes y₁, compares, and outputs Accept or Reject. (Bob has now identified Alice.)
3. Bob → Alice: y₂ = MAC<sub>K</sub>(Bob ‖ r₂). Alice recomputes, compares, and outputs Accept or Reject. (Alice has now identified Bob.)

<p align="center"><img src="/Notes/Secure-Protocols/images/mutualnaive.svg" alt="Mutual challenge-and-response (first version): Alice proves herself with y₁, Bob with y₂." width="720"></p>
<p align="center"><sub><i>Mutual challenge-and-response (first version): Alice proves herself with y₁, Bob with y₂.</i></sub></p>

> [!CAUTION]
> **The attack**
>
> Oscar wants Alice to accept him as Bob. The attack proceeds as follows:
>
> 1. Oscar plays Bob toward Alice and sends an arbitrary challenge r₁.
> 2. Alice answers with `MAC_K(Alice ‖ r₁), r₂`. Oscar now needs `MAC_K(Bob ‖ r₂)` to finish, and he cannot compute it.
> 3. So Oscar opens a second session with the real Bob and sends him r₂ as if it were a first-flow challenge.
> 4. Bob answers in the prover role: he sends `MAC_K(Bob ‖ r₂)` together with a fresh challenge r₃ (which Oscar does not need).
> 5. Oscar forwards `MAC_K(Bob ‖ r₂)` to Alice as the third flow of Session 1. Alice verifies it and accepts.


<p align="center"><img src="/Notes/Secure-Protocols/images/mutualattack.svg" alt="Parallel session attack on the first version: Bob’s prover tag has the same form as the tag y₂ Alice is waiting for." width="720"></p>
<p align="center"><sub><i>Parallel session attack on the first version: Bob’s prover tag has the same form as the tag y₂ Alice is waiting for.</i></sub></p>

> [!NOTE]
> **Why it works**
>
> The tag Bob gives as a prover (a y₁-type tag) has exactly the same form, name followed by challenge, as the tag he is supposed to give at the end of a session (a y₂-type tag). So a tag from one role can be reused in the other.


### 1.14 The secure mutual scheme

> [!TIP]
> **Fix**
>
> Make the two kinds of tag different. The first tag now covers both challenges.


1. Bob → Alice: r₁.
2. Alice → Bob: r₂ ←\$ {0,1}<sup>k</sup> and **y₁ = MAC<sub>K</sub>(Alice ‖ r₁ ‖ r₂)**. Bob checks it.
3. Bob → Alice: **y₂ = MAC<sub>K</sub>(Bob ‖ r₂)**. Alice checks it.

<p align="center"><img src="/Notes/Secure-Protocols/images/mutualsecure.svg" alt="Secure version: y₁ covers both challenges (three pieces), y₂ only one (two pieces), so the tags cannot be swapped." width="720"></p>
<p align="center"><sub><i>Secure version: y₁ covers both challenges (three pieces), y₂ only one (two pieces), so the tags cannot be swapped.</i></sub></p>

A y₁-type tag is now computed on three pieces (name, r₁, r₂) and a y₂-type tag on two (name, r₂). So a tag from one role can never be reused as a tag in the other role, which is what the attack in 1.13 needed.

**Informal analysis.**

- Suppose Oscar has seen at most q tags. Each session sends two tags, so there are at most q/2 earlier sessions.
- The probability that a y₁ or y₂ tag can be reused from an earlier session is at most q/2<sup>k</sup>.
- The probability that Oscar computes a new valid y₁ is at most ε, and a new valid y₂ also at most ε.

> [!IMPORTANT]
> **Conclusion**
>
> Oscar’s probability of deceiving Alice or Bob is at most
>
> $\frac{q}{2^k} + 2\varepsilon$


### 1.15 The public-key setting: PKI and certificates

Now every participant has a **public/private key pair**. The new problem is how Bob can be sure that a public key really belongs to Alice. The solution is a **Public Key Infrastructure (PKI)**, which relies on a **Certification Authority (CA)** that digitally signs the public keys of all participants.

**Issuing a certificate to Alice.**

1. The CA establishes Alice’s identity using ordinary documents such as a birth certificate or passport.
2. The CA forms a fixed-length identity string `ID(Alice)` containing her identification information.
3. A private signing key `sig_Alice` and the matching public verification key `ver_Alice` are determined.
4. The CA signs her identity string together with her public key: `s = sig_CA(ID(Alice) ‖ ver_Alice)`.
5. The CA gives Alice the certificate `Cert(Alice) = ID(Alice) ‖ ver_Alice ‖ s`.

<p align="center"><img src="/Notes/Secure-Protocols/images/certissue.svg" alt="Issuing and verifying a certificate." width="720"></p>
<p align="center"><sub><i>Issuing and verifying a certificate.</i></sub></p>

> [!NOTE]
> **Verifying a certificate**
>
> Anyone who knows the CA’s public verification key `ver_CA` can check certificates issued by the CA. If Alice sends Bob her certificate, Bob checks that `ver_CA(ID(Alice) ‖ ver_Alice, s) = true`. If so, he knows `ver_Alice` genuinely belongs to the person described by `ID(Alice)`.


### 1.16 Public-key mutual identification protocol

This is the mutual scheme of 1.14 with MAC tags replaced by signatures and certificates added.

1. Bob → Alice: random challenge r₁.
2. Alice → Bob: `Cert(Alice)`, her challenge r₂ ←\$ {0,1}<sup>k</sup>, and **y₁ = sig<sub>Alice</sub>(Bob ‖ r₁ ‖ r₂)**.
3. Bob verifies `Cert(Alice)` with `ver_CA`, then checks `ver_Alice(Bob ‖ r₁ ‖ r₂, y₁) = true`. He outputs Accept or Reject.
4. Bob → Alice: `Cert(Bob)` and **y₂ = sig<sub>Bob</sub>(Alice ‖ r₂)**.
5. Alice verifies `Cert(Bob)`, then checks `ver_Bob(Alice ‖ r₂, y₂) = true`. She outputs Accept or Reject.

<p align="center"><img src="/Notes/Secure-Protocols/images/pkmutual.svg" alt="Public-key mutual identification." width="720"></p>
<p align="center"><sub><i>Public-key mutual identification.</i></sub></p>

The structure keeps the “three pieces versus two pieces” difference between y₁ and y₂. Each signed message includes the other party’s name, along with the challenges needed for that direction of the exchange. The signature itself identifies its owner through the corresponding public key.

> [!IMPORTANT]
> **Security**
>
> The protocol is provably secure provided that the digital signature scheme is secure and the challenges are generated randomly.



---

## Part 2. The Schnorr Identification Scheme

> [!NOTE]
> **Overview**
>
> The Schnorr scheme lets Alice prove that she knows a secret number a without revealing it. This part covers the protocol, a numerical example, the connection between impersonation and the discrete logarithm problem, and the zero-knowledge property.


### 2.1 What it does

Schnorr is a public-key identification scheme. Alice proves that she knows a secret number **a** (her private key) without ever sending it, and Bob checks the proof using only her public key. Its security rests on the discrete logarithm problem. Her private key is a = −log<sub>α</sub> v, the discrete logarithm of her public key v. Computing this value is assumed to be infeasible.

### 2.2 Parameters and keys

**Public parameters.** α is an element of prime order q in `Z_p*`. There is also a security parameter **t** such that q > 2<sup>t</sup>; Bob’s challenge will be a number between 1 and 2<sup>t</sup>.

**Key generation (Alice).**

- Private key: a ←\$ {0, …, q−1}.
- Public key: **v = α<sup>−a</sup> mod p**. This is the inverse of α<sup>a</sup>, so v·α<sup>a</sup> ≡ 1.

Alice’s public key is carried in her certificate Cert(Alice), as in Part 1.

### 2.3 The protocol (three flows)

1. **Alice → Bob (commitment).** Alice picks a fresh random k ←\$ {0, …, q−1}, computes **γ = α<sup>k</sup> mod p**, and sends `Cert(Alice), γ`. Think of γ as a commitment: she fixes k now without revealing it.
2. **Bob → Alice (challenge).** Bob verifies the certificate (so he trusts v), picks a random challenge **r ←\$ {1, …, 2<sup>t</sup>}**, and sends r.
3. **Alice → Bob (response).** Alice sends **y = k + a·r mod q**.
4. **Bob checks:** is **γ ≡ α<sup>y</sup> · v<sup>r</sup> (mod p)**? Accept if yes, reject otherwise.

<p align="center"><img src="/Notes/Secure-Protocols/images/schnorr.svg" alt="The Schnorr identification protocol." width="720"></p>
<p align="center"><sub><i>The Schnorr identification protocol.</i></sub></p>

The response mixes the one-time number k with the secret a. Only someone who knows a can produce a y that passes the check for a challenge r he could not predict.

### 2.4 Why an honest run always works (completeness)

If Alice and Bob are honest the protocol always succeeds; this is called **completeness**. Using y = k + ar (mod q) and v = α<sup>−a</sup>:

$$
\alpha^{y}\, v^{r} \equiv \alpha^{k+ar}\,\alpha^{-ar} \equiv \alpha^{k} \equiv \gamma \pmod p
$$

The +ar and −ar cancel, which leaves exactly the commitment γ. Reducing y modulo q is harmless because α has order q, so adding or removing multiples of q in an exponent changes nothing.

### 2.5 Worked numerical example

**Public parameters:** p = 88667, q = 1031, t = 10, and α = 70322, which has order q in `Z_p*`. Note that q = 1031 is larger than 2<sup>10</sup> = 1024, as required.

**Alice’s key generation:**

- She chooses the private key a = 755.
- Her public key is v = 70322<sup>−755</sup> mod 88667 = **13136**.

**One run:**

1. Alice chooses k = 543 and computes γ = 70322<sup>543</sup> mod 88667 = **84109**. She sends γ = 84109.
2. Bob sends the challenge r = 1000.
3. Alice computes y = 543 + 755 × 1000 mod 1031. The sum is 755 543, and 755 543 mod 1031 = **851**. She sends y = 851.
4. Bob checks whether 84109 ≡ 70322<sup>851</sup> · 13136<sup>1000</sup> (mod 88667). It holds, since both sides equal 84109, so Bob accepts.

The big exponentiations are done by calculator or computer; you will not be expected to do them by hand.

### 2.6 Efficiency

- The message sizes are γ = 2048 bits, r = 80 bits and y = 224 bits. This matches a 2048-bit p, a 224-bit q and t = 80.
- γ does not depend on Bob’s challenge, so Alice can **precompute** it. Her online work is then only the cheap computation y = k + ar mod q.
- To reduce communication, γ can be replaced by the shorter hash SHA-1(γ). Bob then hashes the value α<sup>y</sup> v<sup>r</sup> that he computes and compares it with the hash Alice sent.

### 2.7 Security: three basic observations

**(a) Computing a directly.** An attacker could try to compute a from v. That is a discrete logarithm problem, which is assumed to be infeasible.

**(b) Guessing the challenge.** Suppose Oscar guesses the value r that Bob will send. He then chooses y at random and computes γ = α<sup>y</sup> · v<sup>r</sup>, and sends that γ as his commitment. If Bob’s real challenge equals the guessed r, Oscar answers with y and Bob’s check passes by construction. Because r is one of 2<sup>t</sup> possibilities, a guess is right only with probability about 1/2<sup>t</sup>, which is tiny for a large t.

**(c) The key insight: two answers to one commitment reveal a.** Suppose that for some commitment γ, Oscar can answer two different challenges r₁ and r₂ with valid responses y₁ and y₂. Then:

- Both pass the check, so γ ≡ α<sup>y₁</sup> v<sup>r₁</sup> ≡ α<sup>y₂</sup> v<sup>r₂</sup> (mod p).
- Rearranging gives α<sup>y₁−y₂</sup> ≡ v<sup>r₂−r₁</sup> (mod p).
- Substituting v = α<sup>−a</sup> gives α<sup>y₁−y₂</sup> ≡ α<sup>a(r₁−r₂)</sup>.
- Since α has order q, the exponents agree modulo q: y₁ − y₂ ≡ a(r₁ − r₂) (mod q).
- We know 0 &lt; |r₂ − r₁| &lt; 2<sup>t</sup> and q > 2<sup>t</sup>, and q is prime, so r₁ − r₂ has an inverse mod q. Hence

$$
a = (y_1 - y_2)(r_1 - r_2)^{-1} \bmod q
$$

<p align="center"><img src="/Notes/Secure-Protocols/images/fork.svg" alt="If one commitment can be answered for two different challenges, the secret a falls out." width="720"></p>
<p align="center"><sub><i>If one commitment can be answered for two different challenges, the secret a falls out.</i></sub></p>

> [!NOTE]
> **The heart of the security argument**
>
> Anyone who can answer two different challenges after committing to the same γ can compute a, which is assumed infeasible. The next sections make this rigorous.


### 2.8 Schnorr’s theorem

**Theorem (Schnorr).** Suppose A is an algorithm that completes the Schnorr identification (impersonating Alice) with success probability **ε ≥ 2<sup>−t+1</sup>**. Then A can be used as an **oracle** (a black box that we can call as often as we like) inside an algorithm B that computes Alice’s private key. B is a **Las Vegas algorithm** (a randomized algorithm whose answer is always correct, but whose running time is random) with expected complexity **O(1/ε)**.

> [!NOTE]
> **In plain words**
>
> Any attacker who impersonates Alice with decent probability can be turned into a program that finds a. Because finding a is assumed infeasible, no such attacker should exist. The threshold ε ≥ 2<sup>−t+1</sup> is twice the success rate of simple guessing (2.7b), so the theorem covers every attacker that does noticeably better than guessing.


The rest of this section proves the theorem.

### 2.9 A tool: an approximation

**Lemma.** For δ ≈ 0, (1 − δ)<sup>c/δ</sup> ≈ e<sup>−c</sup>.

In words: if each trial fails with probability 1 − δ and you make c/δ trials, the chance that every trial fails is about e<sup>−c</sup>. It is used twice below, with c = 1/2 (e<sup>−1/2</sup> ≈ 0.6) and c = 1 (e<sup>−1</sup> ≈ 0.37, so 1 − e<sup>−1</sup> ≈ 0.63).

### 2.10 The matrix picture

Run the impersonator A with a commitment γ = α<sup>k</sup> and a challenge r. Build a table M with **q rows** (one for each possible k, i.e. each commitment) and **2<sup>t</sup> columns** (one for each possible challenge r). The entry is

$$
m_{k,r} = 1 \iff A(k,r)\ \text{executes successfully}
$$

and 0 otherwise.

- A succeeds with probability ε, so M contains exactly **ε · q · 2<sup>t</sup>** ones in total.
- The average number of ones in a row is **ε · 2<sup>t</sup>**.

<p align="center"><img src="/Notes/Secure-Protocols/images/matrixM.svg" alt="The matrix M: entry (k, r) is 1 when the impersonator A succeeds with commitment γ = α to the power k and challenge r." width="720"></p>
<p align="center"><sub><i>The matrix M: entry (k, r) is 1 when the impersonator A succeeds with commitment γ = α to the power k and challenge r.</i></sub></p>

> [!NOTE]
> **Goal**
>
> Find a row with two ones, at columns r₁ ≠ r₂. That gives two valid answers to the same commitment, and 2.7(c) turns them into a.


### 2.11 Heavy rows

A row is **heavy** if it has more than ε·2<sup>t−1</sup> ones, i.e. more than half the average. Since ε ≥ 2<sup>−t+1</sup>, we have ε·2<sup>t−1</sup> ≥ 1, so a heavy row has **at least two ones**. This is exactly why the theorem needs ε ≥ 2<sup>−t+1</sup>.

**Lemma.** If you pick a random entry equal to 1, the probability that its row is heavy is at least 1/2.

**Proof.**

- Every light row has at most ε·2<sup>t−1</sup> ones, and there are q rows, so all light rows together hold at most q·ε·2<sup>t−1</sup> = εq2<sup>t−1</sup> ones.
- All of M holds εq2<sup>t</sup> ones, so heavy rows hold at least εq2<sup>t</sup> − εq2<sup>t−1</sup> = εq2<sup>t−1</sup> ones.
- That is at least half of all the ones, so a random 1 lies in a heavy row with probability at least 1/2.

### 2.12 Algorithm B (the key-extractor)

1. Choose random pairs (k, r) and run A(k, r) until it succeeds. Call the successful pair (k₁, r₁). Let **u** be the number of trials this took.
2. Keep the commitment k₁ fixed. Choose random challenges r and run A(k₁, r) until it succeeds, or until 4u unsuccessful trials have occurred.
3. If Step 2 ended with a success (k₁, r₂) where r₂ ≠ r₁, compute Alice’s private key (2.7c) and finish. Otherwise go back to Step 1.

<p align="center"><img src="/Notes/Secure-Protocols/images/algoB.svg" alt="Algorithm B: it fishes for two successes with the same commitment." width="720"></p>
<p align="center"><sub><i>Algorithm B: it fishes for two successes with the same commitment.</i></sub></p>

Step 1 is blind fishing for one success. Step 2 stays at that commitment and fishes for a second success. If the row is heavy, a second one is likely to be there.

### 2.13 Why B is fast

The efficiency argument for Algorithm B relies on four facts. Their probabilities are multiplied below.

1. **Step 1 ends in a heavy row** with probability at least 1/2 (the lemma in 2.11).
2. **u is not small:** Pr[u > 1/(2ε)] ≈ 0.6. Each trial succeeds with probability ε, so the expected number of trials is E[u] = 1/ε. The event u > 1/(2ε) means the first 1/(2ε) trials all failed, which has probability (1−ε)<sup>1/(2ε)</sup> ≈ e<sup>−1/2</sup> ≈ 0.6. We want this because then Step 2 is allowed 4u > 2/ε trials.
3. **Step 2 succeeds** with probability at least 0.63, given 1 and 2. In a heavy row, a random entry is a 1 with probability at least ε/2. The chance that all 2/ε trials fail is at most (1 − ε/2)<sup>2/ε</sup> ≈ e<sup>−1</sup>, so the chance of success is at least 1 − e<sup>−1</sup> ≈ 0.63.
4. **r₂ ≠ r₁** with probability at least 1/2, given 1–3. A heavy row has at least two ones, so the second success differs from the first with probability at least 1/2.

> [!WARNING]
> **Numerical detail**
>
> The success probability in point 3 is at least 0.63, not 0.37. The value 0.37 is the approximate probability of failure.


**All four hold together** with probability at least 1/2 × 0.6 × 0.63 × 1/2 ≈ **0.095**. So the expected number of iterations of Steps 1 and 2 before success is at most 1/0.095 ≈ **10.6**.

**Cost of one iteration.** Step 1 takes E[u] = 1/ε trials on average. Step 2 takes at most 4u trials, so on average at most 4/ε. Together that is at most **5/ε**.

> [!IMPORTANT]
> **Total**
>
> E[complexity of B] ≤ 10.6 · (5/ε) = **53/ε**, which is O(1/ε). This proves the theorem.


### 2.14 Zero-knowledge proof of knowledge

The argument has two parts:

- **Proof of knowledge.** Alice cannot successfully run the protocol unless she “knows” the secret discrete logarithm a. The theorem above is what justifies this.
- **Zero-knowledge.** The protocol reveals no information about a to Bob, the verifier. This argument assumes an **honest verifier** who chooses each challenge uniformly at random, as required by the protocol.

**Transcripts.** The record of one session is a triple **T = (γ, r, y)** satisfying γ ≡ α<sup>y</sup> v<sup>r</sup> (mod p).

- The set of possible transcripts consists of all triples with 1 ≤ r ≤ 2<sup>t</sup> and 0 ≤ y ≤ q−1, where γ is then determined by γ ≡ α<sup>y</sup> v<sup>r</sup>. So there are **q · 2<sup>t</sup>** possible transcripts.
- In a real session every transcript is equally likely, with probability **1/(q·2<sup>t</sup>)**. The reason: k is uniform and r is uniform; for a fixed r, the response y = k + ar mod q is uniform too (different k give different y), and γ is then fixed by y and r.

**Simulation.** Oscar can generate transcripts without taking part in any protocol and without knowing a:

1. Choose r at random from {1, …, 2<sup>t</sup>}.
2. Choose y at random from {0, …, q−1}.
3. Compute γ = α<sup>y</sup> v<sup>r</sup> (mod p).

<p align="center"><img src="/Notes/Secure-Protocols/images/realsim.svg" alt="Real transcripts and simulated transcripts look identical, so a transcript leaks nothing about a." width="720"></p>
<p align="center"><sub><i>Real transcripts and simulated transcripts look identical, so a transcript leaks nothing about a.</i></sub></p>

> [!NOTE]
> **What this shows**
>
> Every transcript is produced with probability 1/(q·2<sup>t</sup>), both in a real session and in the simulation. The two distributions are therefore identical. A transcript reveals no information about a. Together with the key-extraction result, this establishes the scheme’s proof-of-knowledge and zero-knowledge properties.



---

## Part 3. Key Distribution: Predistribution and Session Keys

> [!NOTE]
> **Overview**
>
> With identification covered, the next question is how two users come to share a secret key. This part covers keys handed out in advance (Blom and Diffie–Hellman), then keys handed out on request by an online authority (Needham–Schroeder and Kerberos), including the attack that breaks Needham–Schroeder.


### 3.1 Three ways to establish keys

- **Key Predistribution Scheme (KPS):** a trusted authority (TA) gives keying information to everyone in the network ahead of time.
- **Session Key Distribution Scheme (SKDS):** an online TA hands out session keys to users on request, through an interactive protocol. Example: Kerberos.
- **Key Agreement Scheme (KAS):** the users themselves run an interactive protocol to construct session keys.

<p align="center"><img src="/Notes/Secure-Protocols/images/overview.svg" alt="The three scenarios for establishing keys." width="720"></p>
<p align="center"><sub><i>The three scenarios for establishing keys.</i></sub></p>

### 3.2 Long-lived keys and session keys

**Long-lived keys (LL-keys).** Users (or pairs of users) may hold long-lived keys. They are either precomputed and stored securely, or computed when needed, without interaction, from the user’s secret information. LL-keys are generally used inside protocols to generate session keys.

**Session keys.** Pairs of users use short-lived keys in a particular session, and discard them afterwards.

**How they fit together.**

- A KPS gives you a way to distribute secret long-lived keys.
- A KAS is then used to generate session keys when needed.
- An SKDS is a three-party protocol (Alice, Bob, TA), usually based on a long-lived secret key that each user shares with the TA.
- A KAS can be secret-key based or public/private-key based.

**Why use session keys at all?**

- They limit how much ciphertext under one key an attacker can collect.
- Compromising one session key should not compromise the LL-key or other session keys.
- Keys are generated only when needed, which can cut the amount of long-term secret information each user must store.
- They create independence across sessions or applications.

### 3.3 What each approach requires users to store

Consider a network of n users. The method used for session keys determines which long-lived keys are needed.

- **SKDS:** each user shares one secret LL-key with the TA. Storage is low, but an **online TA** is needed to distribute session keys.
- **Secret-key KAS:** every pair of users shares its own secret LL-key. Each user stores n − 1 keys, and there are n(n−1)/2 keys in total (“n choose 2”). Storage is high, but no TA is needed for session keys.
- **Public-key KAS:** each user has a public/private LL-key pair. Each user stores one private key and one certificate. No TA is needed for session keys, but an **offline TA (a CA)** is needed to maintain the PKI.

### 3.4 Attack models and adversarial goals

**For SKDS and KAS.** As for identification, adversaries can be passive or active. We usually want **authenticated** SKDS and KAS, meaning they include (mutual) identification of Alice and Bob. So the protocol must be a secure identification protocol, and at the end Alice and Bob must also hold a new shared secret key that the adversary does not know.

**Extended attack models.**

- **Known session key attack:** the adversary learns one particular session key. All other session keys and the LL-keys must stay secure.
- **Known LL-key attack:** the adversary learns the participants’ long-lived keys. This is catastrophic, since a new scheme has to be set up. To limit the damage, we ask that **previous session keys stay secure**; a scheme with this property provides **perfect forward secrecy (PFS)**.

**For KPS.**

- The TA securely gives secret information to each user.
- The adversary may **corrupt up to k users** and obtain all their secret information; k is a security parameter. (3.5 explains in plain words what k means.)
- The adversary’s goal is to determine the secret LL-key shared by a pair of users who were **not** corrupted.
- The Blom scheme, described next, is **unconditionally secure** against such adversaries, meaning that no amount of computing power helps.

### 3.5 The Blom KPS (case k = 1)

**What does k mean? (read this first)**

Blom’s scheme is a *promise about cheaters*. The TA gives every user some secret numbers in advance. Later, any two users can compute a private key that only they know. The worry is: what if several users **team up** (“collude”) and put all their secret numbers together, to try to discover the key of two other people?

The number **k** answers one question: **how many cheaters can the scheme survive?**

- If **at most k** users team up, they learn *nothing at all* about the key of any other pair.
- If **k + 1** users team up, they can work out *everything*. The scheme is broken.

> [!NOTE]
> **k is a dial that the TA sets**
>
> “k = 1” means: safe against 1 cheater, broken by 2. “k = 5” means: safe against 5, broken by 6. A bigger k is safer, but every user must store k + 1 secret numbers (k = 1 means 2 numbers, k = 5 means 6 numbers). This section explains the simplest case, k = 1.


**Why is it exactly k + 1?** It is the same fact as “a straight line needs 2 points”. A line is a polynomial of degree 1. If you know one point of a line, infinitely many lines pass through it. If you know two points, exactly one line fits. In general, a polynomial of degree k is pinned down by k + 1 points, and k points leave it undetermined.

<p align="center"><img src="/Notes/Secure-Protocols/images/kmeaning.svg" alt="Why the magic number is k + 1." width="720"></p>
<p align="center"><sub><i>Why the magic number is k + 1.</i></sub></p>

In Blom’s scheme, the TA’s secret polynomial f(x, y) has degree k in y. A cheater W with public value r<sub>W</sub> gives away the slice of f at the single y-position y = r<sub>W</sub>. So **k cheaters give k positions, one short of the k + 1 needed**, and a hidden degree of freedom remains. That hidden freedom is exactly what keeps every other pair’s key secret. **k + 1 cheaters give enough positions**, and f is revealed. Sections 3.10 to 3.13 explain this slowly.

**Parameters.** p ≥ n is a prime, and LL-keys are elements of Z<sub>p</sub>. Each user stores k + 1 elements of Z<sub>p</sub> as secret information, so the storage does not depend on the number of users n. Every user U has a **public value r<sub>U</sub>**, and these values must be distinct elements of Z<sub>p</sub> (this is why we need p ≥ n).

**Setup by the TA.**

1. The TA chooses three random elements a, b, c ∈ Z<sub>p</sub> (they need not be distinct) and forms the polynomial **f(x, y) = a + b(x + y) + c·xy (mod p)**. Notice f(x, y) = f(y, x); this symmetry is what makes the scheme work.
2. For each user U, the TA computes **g<sub>U</sub>(x) = f(x, r<sub>U</sub>) = a<sub>U</sub> + b<sub>U</sub>·x (mod p)**, where a<sub>U</sub> = a + b·r<sub>U</sub> and b<sub>U</sub> = b + c·r<sub>U</sub>. It sends the pair (a<sub>U</sub>, b<sub>U</sub>) to U over a secure channel.

**The shared key.** The long-lived key of users U and V is **K<sub>U,V</sub> = K<sub>V,U</sub> = f(r<sub>U</sub>, r<sub>V</sub>)**. U computes it as g<sub>U</sub>(r<sub>V</sub>), and V computes it as g<sub>V</sub>(r<sub>U</sub>).

<p align="center"><img src="/Notes/Secure-Protocols/images/blom.svg" alt="The Blom scheme (k = 1)." width="720"></p>
<p align="center"><sub><i>The Blom scheme (k = 1).</i></sub></p>

> [!NOTE]
> **Why both get the same value**
>
> $g_U(r_V) = a_U + b_U r_V = (a + b r_U) + (b + c r_U) r_V = a + b(r_U + r_V) + c\, r_U r_V = f(r_U, r_V)$
>
> and by symmetry g<sub>V</sub>(r<sub>U</sub>) gives the same expression.


### 3.6 Toy example

p = 17 and three users U, V, W with public values r<sub>U</sub> = 12, r<sub>V</sub> = 7, r<sub>W</sub> = 1. The TA chooses a = 8, b = 7, c = 2, so f(x, y) = 8 + 7(x + y) + 2xy mod 17.

- g<sub>U</sub>(x) = 7 + 14x, since a<sub>U</sub> = 8 + 7·12 = 92 ≡ 7 and b<sub>U</sub> = 7 + 2·12 = 31 ≡ 14.
- g<sub>V</sub>(x) = 6 + 4x.
- g<sub>W</sub>(x) = 15 + 9x.

The three pairwise keys are **K<sub>U,V</sub> = 3, K<sub>U,W</sub> = 4, K<sub>V,W</sub> = 10**.

> [!IMPORTANT]
> **U and V agree**
>
> U computes g<sub>U</sub>(7) = 7 + 14·7 = 105 ≡ 3 (mod 17). V computes g<sub>V</sub>(12) = 6 + 4·12 = 54 ≡ 3 (mod 17). Same key.


### 3.7 Security for k = 1: one outsider learns nothing

Can a single user W learn anything about K<sub>U,V</sub>? W knows a<sub>W</sub> = a + b r<sub>W</sub> and b<sub>W</sub> = b + c r<sub>W</sub>. The key W wants is K<sub>U,V</sub> = a + b(r<sub>U</sub> + r<sub>V</sub>) + c r<sub>U</sub> r<sub>V</sub>. The values r<sub>U</sub>, r<sub>V</sub>, r<sub>W</sub> are public, but a, b, c are unknown to W.

Take any candidate key K∗ ∈ Z<sub>p</sub>. Is it consistent with what W knows? That means finding a, b, c satisfying three equations:

- a + (r<sub>U</sub> + r<sub>V</sub>)·b + r<sub>U</sub> r<sub>V</sub>·c = K∗
- a + r<sub>W</sub>·b = a<sub>W</sub>
- b + r<sub>W</sub>·c = b<sub>W</sub>

The determinant of this system is r<sub>W²</sub> + r<sub>U</sub> r<sub>V</sub> − (r<sub>U</sub> + r<sub>V</sub>) r<sub>W</sub> = **(r<sub>W</sub> − r<sub>U</sub>)(r<sub>W</sub> − r<sub>V</sub>)**. It is nonzero because r<sub>W</sub> differs from r<sub>U</sub> and r<sub>V</sub>, so for every K∗ there is exactly one solution (a, b, c).

> [!NOTE]
> **What this means**
>
> Every key value is equally possible, so W has learned nothing about the key.


### 3.8 Two colluders break the k = 1 scheme

> [!CAUTION]
> **Collusion**
>
> Two users W and X, both different from U and V, know a<sub>W</sub>, b<sub>W</sub>, a<sub>X</sub>, b<sub>X</sub>. That is four equations in only three unknowns a, b, c, and they determine a, b, c uniquely. Once they have a, b, c they can build f(x, y) and compute any key they like. This is why k = 1 tolerates one corrupted user and no more.


### 3.9 Blom’s scheme for arbitrary k

1. For 0 ≤ i, j ≤ k, the TA picks random a<sub>i,j</sub> ∈ Z<sub>p</sub> with **a<sub>i,j</sub> = a<sub>j,i</sub>**.
2. It forms the symmetric polynomial **f(x, y) = Σᵢ Σⱼ a<sub>i,j</sub> x<sup>i</sup> y<sup>j</sup> (mod p)**.
3. For each user U it computes g<sub>U</sub>(x) = f(x, r<sub>U</sub>) = Σᵢ a<sub>U,i</sub> x<sup>i</sup>, a polynomial of degree k, and securely sends the coefficient vector (a<sub>U,0</sub>, …, a<sub>U,k</sub>) to U. That is k + 1 numbers per user.
4. The key shared by U and V is **K<sub>U,V</sub> = f(r<sub>U</sub>, r<sub>V</sub>)**.

**Security properties:**

1. Any set of **k** users cannot determine any information about the key of two other users.
2. Any set of **k + 1** users can break the scheme.

So k is the collusion threshold, and each user’s storage grows with it (k + 1 numbers). The proof of property 2 uses interpolation, which we need first.

### 3.10 Tool: Lagrange interpolation, explained slowly

> [!NOTE]
> **The problem it solves**
>
> Someone has a secret polynomial (a line, a parabola, …) and tells you only its value at a few points. **Can you rebuild the whole polynomial?** Lagrange interpolation is the recipe that does exactly that. It is used here to prove that k + 1 cheaters break Blom’s scheme, and again later in Shamir’s secret sharing.


**Step 0: what is a polynomial, and what is its degree?** A polynomial is an expression such as 3 + 2x or 5 − x + 4x². Its **degree** is the highest power of x that appears. Degree 1, like 3 + 2x, is a straight line. Degree 2, like 5 − x + 4x², is a parabola. A polynomial of degree at most m is described by m + 1 numbers, the coefficients of 1, x, x², …, x<sup>m</sup>.

**Step 1: the key fact.** A polynomial of degree at most m is completely determined by its values at any **m + 1 different points**.

- Degree at most 1: 2 points give exactly one line.
- Degree at most 2: 3 points give exactly one parabola.
- Degree at most m: m + 1 points give exactly one polynomial. With fewer points, many polynomials fit.

*Why only one?* Suppose two different polynomials of degree at most m agreed at m + 1 points. Their difference would be a polynomial of degree at most m that is zero at m + 1 points. But a polynomial of degree m can be zero at no more than m points, unless it is the zero polynomial. So the two polynomials must be equal.

**Step 2: the recipe.** We are given points (x₁, a₁), (x₂, a₂), …, (x<sub>m+1</sub>, a<sub>m+1</sub>). The x-values are all different and the a-values are arbitrary. For each point j build a **switch**:

$$
L_j(x) = \prod_{h \ne j} \frac{x - x_h}{x_j - x_h}
$$

The switch L<sub>j</sub> is **ON** (equal to 1) at its own point x<sub>j</sub> and **OFF** (equal to 0) at every other point x<sub>h</sub>.

- At x = x<sub>j</sub> every fraction becomes (x<sub>j</sub> − x<sub>h</sub>)/(x<sub>j</sub> − x<sub>h</sub>) = 1, so the product is 1.
- At x = x<sub>h</sub> with h ≠ j, one of the top factors is (x<sub>h</sub> − x<sub>h</sub>) = 0, so the product is 0.

Now multiply each switch by the value we want at its point and add everything up:

$$
A(x) = \sum_{j=1}^{m+1} a_j \prod_{h \ne j} \frac{x - x_h}{x_j - x_h}
$$

> [!NOTE]
> **Why this gives the right answer**
>
> At x = x<sub>i</sub> only the i-th switch is ON, so A(x<sub>i</sub>) = a<sub>i</sub> · 1 + (all the others) · 0 = a<sub>i</sub>. So A passes through every point. Each switch has degree m, so A has degree at most m. By the key fact, it is the only such polynomial.


**A worked example with ordinary numbers.** Take the three points (1, 2), (2, 3), (3, 6), so m = 2. The three switches are:

- L₁(x) = (x−2)(x−3) / ((1−2)(1−3)) = (x−2)(x−3) / 2
- L₂(x) = (x−1)(x−3) / ((2−1)(2−3)) = −(x−1)(x−3)
- L₃(x) = (x−1)(x−2) / ((3−1)(3−2)) = (x−1)(x−2) / 2

Check that L₁ really is a switch: L₁(1) = (−1)(−2)/2 = 1, L₁(2) = 0 and L₁(3) = 0. Now add them up with the wanted values 2, 3, 6:

$$
A(x) = 2L_1 + 3L_2 + 6L_3 = (x^2 - 5x + 6) - 3(x^2 - 4x + 3) + 3(x^2 - 3x + 2) = x^2 - 2x + 3
$$

Check: A(1) = 2, A(2) = 3, A(3) = 6. It goes through all three points.

<p align="center"><img src="/Notes/Secure-Protocols/images/lagrange.svg" alt="Lagrange interpolation for the points (1, 2), (2, 3), (3, 6): three on/off switches add up to the answer x² − 2x + 3." width="720"></p>
<p align="center"><sub><i>Lagrange interpolation for the points (1, 2), (2, 3), (3, 6): three on/off switches add up to the answer x² − 2x + 3.</i></sub></p>

> [!WARNING]
> **In Blom and Shamir the numbers live in Z<sub>p</sub>**
>
> Everything above works the same, except that all arithmetic is done mod p. “Dividing by d” means multiplying by the **inverse** of d, the number d⁻¹ with d · d⁻¹ ≡ 1 (mod p). Example mod 17: 1/6 = 3, because 6 × 3 = 18 ≡ 1. Because p is prime, every non-zero d has an inverse, and the key fact (m + 1 points determine the polynomial) stays true.


### 3.11 Tool: bivariate interpolation, explained slowly

**What is f(x, y) anyway?** It is a polynomial with two variables. If you fix y to one number, say y = 5, what is left is an ordinary polynomial in x. So f is really a whole family of polynomials in x, **one for each value of y**. Call the polynomial you get at y = r the **slice at y = r**.

> [!NOTE]
> **This is what each user holds**
>
> In Blom’s scheme the secret polynomial that user U receives is g<sub>U</sub>(x) = f(x, r<sub>U</sub>). That is exactly **the slice of f at y = r<sub>U</sub>**. Every user holds one slice.


**The question.** If you collect several slices (the slice at y = r₁, the slice at y = r₂, …), can you rebuild f? Yes, if you have enough of them.

**Why.** Pick any fixed x, say x = 5. Read the number f(5, r₁) off the first slice, f(5, r₂) off the second slice, and so on. These are the values of the one-variable polynomial y ↦ f(5, y) at the points y = r₁, r₂, … If f has degree at most m in y, then m + 1 slices give m + 1 points, and ordinary Lagrange interpolation (3.10) recovers the whole polynomial f(5, y). To do this for every x at once, we let the “numbers” a<sub>j</sub> be polynomials a<sub>j</sub>(x) instead. This gives the following formula.

**The statement.** Let y₁, …, y<sub>m+1</sub> ∈ Z<sub>p</sub> be distinct and let a₁(x), …, a<sub>m+1</sub>(x) be polynomials of degree at most m. There is a **unique polynomial A(x, y)** of degree at most m in each variable with A(x, y<sub>i</sub>) = a<sub>i</sub>(x), given by

$$
A(x,y) = \sum_{j=1}^{m+1} a_j(x) \prod_{h \ne j} \frac{y - y_h}{y_j - y_h}
$$

The product is the same switch as before, but now in the variable y, and it multiplies a whole polynomial a<sub>j</sub>(x).

**Example:** Let p = 13, m = 2, y₁ = 1, y₂ = 2, and y₃ = 3, with a₁(x) = 1 + x + x², a₂(x) = 7 + 4x², and a₃(x) = 2 + 9x.

The three switches in y (mod 13) are:

- (y−2)(y−3) / ((1−2)(1−3)) = 7y² + 4y + 3
- (y−1)(y−3) / ((2−1)(2−3)) = 12y² + 4y + 10
- (y−1)(y−2) / ((3−1)(3−2)) = 7y² + 5y + 1

Multiplying each by its a<sub>j</sub>(x), adding, and reducing mod 13 gives

$$
A(x,y) = y^2 + 3y + 10 + 5xy^2 + 10xy + 12x + 3x^2y^2 + 7x^2y + 4x^2
$$

> [!IMPORTANT]
> **Quick check**
>
> Setting y = 1 gives 14 + 27x + 14x² ≡ 1 + x + x² (mod 13), which is a₁(x), as it must be.


**A tiny example straight from Blom (this is why 2 cheaters break k = 1).** Use the toy example of 3.6: p = 17 and f(x, y) = 8 + 7(x + y) + 2xy. Two users W (r<sub>W</sub> = 1) and V (r<sub>V</sub> = 7) pool their slices: g<sub>W</sub>(x) = 15 + 9x and g<sub>V</sub>(x) = 6 + 4x. Since f has degree 1 in y (m = 1), two slices are enough.

1. **Build the two switches in y.** The one for W is (y − 7)/(1 − 7). Mod 17, 1/(1 − 7) = 1/(−6) = 1/11 = 14, so it equals 14(y − 7) = 14y + 4. The one for V is (y − 1)/(7 − 1) = 3(y − 1) = 3y − 3, because 1/6 = 3.
2. **Check they are switches.** The W-switch is 14 + 4 = 18 ≡ 1 at y = 1 and 98 + 4 = 102 = 6 × 17 ≡ 0 at y = 7. The V-switch is 0 at y = 1 and 21 − 3 = 18 ≡ 1 at y = 7.
3. **Combine:** f(x, y) = g<sub>W</sub>(x) · (14y + 4) + g<sub>V</sub>(x) · (3y − 3) = (15 + 9x)(14y + 4) + (6 + 4x)(3y − 3).
4. **Multiply out mod 17:**
    - (15 + 9x)(14y + 4) = 9 + 2x + 6y + 7xy
    - (6 + 4x)(3y − 3) = 16 + 5x + y + 12xy
    - Sum: 25 + 7x + 7y + 19xy ≡ **8 + 7x + 7y + 2xy**

> [!CAUTION]
> **Result**
>
> That is exactly the TA’s secret polynomial. The two cheaters rebuilt it from nothing but their own two slices, and can now compute every key in the network.


<p align="center"><img src="/Notes/Secure-Protocols/images/slicesflow.svg" alt="Slices in, whole polynomial out." width="720"></p>
<p align="center"><sub><i>Slices in, whole polynomial out.</i></sub></p>

### 3.12 Why k + 1 colluders break Blom

Put the pieces together:

- The secret polynomial f has degree at most k in y.
- Each colluder W<sub>i</sub> holds the slice g<sub>W<sub>i</sub></sub>(x) = f(x, r<sub>W<sub>i</sub></sub>), a polynomial in x, at his own y-position y = r<sub>W<sub>i</sub></sub>. The public values r<sub>W<sub>i</sub></sub> are all different.
- **k + 1 slices is exactly what bivariate interpolation needs** (the m of 3.11 is k here).

So users W₁, …, W<sub>k+1</sub> can rebuild the whole polynomial:

$$
f(x,y) = \sum_{i=1}^{k+1} g_{W_i}(x) \prod_{j \ne i} \frac{y - r_{W_j}}{r_{W_i} - r_{W_j}} \pmod p
$$

Once they know f(x, y) they compute any key K<sub>U,V</sub> = f(r<sub>U</sub>, r<sub>V</sub>). For k = 1 this is exactly the two-cheater example at the end of 3.11.

> [!NOTE]
> **In one sentence**
>
> k + 1 cheaters supply exactly as much information as the formula needs. k cheaters are one slice short, which is what the next section turns into a proof.


### 3.13 Why k colluders learn nothing, in slow motion

> [!NOTE]
> **What we want to show**
>
> Let k users W₁, …, W<sub>k</sub> pool all their slices, and take two other users U and V whose key is K = f(r<sub>U</sub>, r<sub>V</sub>). **Claim:** for every possible value K∗, the colluders cannot rule out that K∗ is the real key. So their information is worthless: every key value is equally possible.


**The trick: twin worlds.** To show that K∗ cannot be ruled out, we build a parallel world. We need a different polynomial f∗ such that

1. f∗ is a **legal** polynomial, one the TA could have chosen (symmetric, degree at most k in each variable),
2. f∗ gives the colluders **exactly the same slices** as f, so they notice no difference, and
3. f∗ gives U and V the key **K∗** instead of K.

If such an f∗ exists for every K∗, the colluders cannot tell the two worlds apart.

<p align="center"><img src="/Notes/Secure-Protocols/images/twinworlds.svg" alt="The “twin worlds” argument behind “k colluders learn nothing”." width="720"></p>
<p align="center"><sub><i>The “twin worlds” argument behind “k colluders learn nothing”.</i></sub></p>

**How to build f∗.** Start from the real polynomial f and add a correction term:

$$
f^{*}(x,y) = f(x,y) + (K^{*} - K) \prod_{i=1}^{k} \frac{(x - r_{W_i})(y - r_{W_i})}{(r_U - r_{W_i})(r_V - r_{W_i})}
$$

Call the added product the correction term E(x, y). It has three useful properties:

1. **Legal (symmetric).** If you swap x and y, E(x, y) does not change, so f∗ is symmetric just like f. E has k factors in x and k factors in y, so f∗ still has degree at most k in each variable.
2. **Invisible to the colluders.** E contains the factor (y − r<sub>W<sub>i</sub></sub>) for every colluder. If you plug in y = r<sub>W<sub>i</sub></sub> that factor is 0, so the whole correction vanishes. Hence f∗(x, r<sub>W<sub>i</sub></sub>) = f(x, r<sub>W<sub>i</sub></sub>) = g<sub>W<sub>i</sub></sub>(x): the colluders’ slices are unchanged.
3. **It moves the key to K∗.** At (x, y) = (r<sub>U</sub>, r<sub>V</sub>) every fraction in E has the same number on top and bottom, so E = 1. Hence f∗(r<sub>U</sub>, r<sub>V</sub>) = f(r<sub>U</sub>, r<sub>V</sub>) + (K∗ − K) = K∗.

> [!IMPORTANT]
> **Conclusion**
>
> For every possible key value K∗ there is a legal polynomial that leaves the colluders’ secret information unchanged and makes the U–V key equal K∗. They cannot rule out any value.


**A concrete example (k = 1).** Toy example of 3.6, p = 17, with f(x, y) = 8 + 7(x + y) + 2xy. The colluder is W with r<sub>W</sub> = 1, and the target pair is U (r<sub>U</sub> = 12) and V (r<sub>V</sub> = 7), whose real key is K = 3. Pretend we want the key to be K∗ = 10 instead.

1. **The correction’s coefficient** is (K∗ − K) / ((r<sub>U</sub> − r<sub>W</sub>)(r<sub>V</sub> − r<sub>W</sub>)) = 7 / (11 · 6) = 7/66. Mod 17, 66 ≡ 15 and 1/15 = 8 (because 15 × 8 = 120 ≡ 1), so the coefficient is 7 × 8 = 56 ≡ 5. The correction term is 5(x − 1)(y − 1).
2. **Add it:** f∗ = 8 + 7x + 7y + 2xy + 5(x − 1)(y − 1) = 8 + 7x + 7y + 2xy + 5xy − 5x − 5y + 5 ≡ **13 + 2x + 2y + 7xy** (mod 17).
3. **Check 1 (symmetric):** swapping x and y changes nothing. ✔
4. **Check 2 (same slice for W):** f∗(x, 1) = 13 + 2x + 2 + 7x = 15 + 9x, which is exactly g<sub>W</sub>(x). ✔
5. **Check 3 (new key):** f∗(12, 7) = 13 + 24 + 14 + 588 = 639 = 37 × 17 + 10 ≡ 10 = K∗. ✔

So W holds the slice 15 + 9x in both worlds, yet in one world the U–V key is 3 and in the other it is 10. W cannot tell which is true. The same works for any K∗, so every key value is equally possible.

> [!NOTE]
> **Why this trick fails for k + 1 colluders**
>
> With k + 1 colluders the correction would have to vanish at k + 1 different y-positions, so it would need k + 1 factors (y − r<sub>W<sub>i</sub></sub>). Then f∗ would have degree k + 1 in y, which is **not a legal polynomial** for this scheme. So no twin world exists, the key is pinned down, and the scheme is broken. This matches 3.12.


### 3.14 The Diffie–Hellman KPS

This is a public-key-based way to distribute secret LL-keys.

**Setup.** α is an element of prime order q in `Z_p*`, and α, p, q are public. Each user U has a **private LL-key a<sub>U</sub> ∈ {0, …, q−1}** and a **public key b<sub>U</sub> = α<sup>a<sub>U</sub></sup> mod p**. Public keys are signed by the TA and stored in certificates. In words: a<sub>U</sub> is U’s secret number, and b<sub>U</sub> is the matching public number that everyone may see.

**The shared key** of U and V is **K<sub>U,V</sub> = α<sup>a<sub>U</sub> a<sub>V</sub></sup> mod p**.

- V computes it from U’s public key (taken from U’s certificate) and his own private key: K<sub>U,V</sub> = (b<sub>U</sub>)<sup>a<sub>V</sub></sup> mod p.
- U computes it the same way: K<sub>U,V</sub> = (b<sub>V</sub>)<sup>a<sub>U</sub></sup> mod p.

No interaction is needed; each user only needs the other’s certificate.

<p align="center"><img src="/Notes/Secure-Protocols/images/dhkps.svg" alt="The Diffie–Hellman KPS: the key comes from certified public keys." width="720"></p>
<p align="center"><sub><i>The Diffie–Hellman KPS: the key comes from certified public keys.</i></sub></p>

**Security.** A coalition of bad users cannot help the adversary find the key of a disjoint pair. The adversary’s task of computing K<sub>U,V</sub> from b<sub>U</sub> and b<sub>V</sub> is an instance of the **Computational Diffie–Hellman (CDH)** problem:

- **CDH:** given a group G, an element α of order n, and two elements β, γ in ⟨α⟩, find δ in ⟨α⟩ with log<sub>α</sub> δ ≡ log<sub>α</sub> β · log<sub>α</sub> γ (mod n). In plain words: from α<sup>x</sup> and α<sup>y</sup>, compute α<sup>xy</sup>.
- **Decisional Diffie–Hellman (DDH):** given β, γ, δ, decide whether log<sub>α</sub> δ ≡ log<sub>α</sub> β · log<sub>α</sub> γ (mod n). In plain words: given α<sup>x</sup>, α<sup>y</sup> and a candidate δ, is δ equal to α<sup>xy</sup>?

### 3.15 Session key distribution: the big picture

In an SKDS, the TA shares a secret key with each user. When users request a session key, the TA chooses one and sends it to them in encrypted form. Since many SKDSs do not include mutual identification of Alice and Bob, their security requirements need to be considered carefully. The following sections examine several well-known schemes and their weaknesses.

### 3.16 The Needham–Schroeder SKDS

K<sub>Alice</sub> and K<sub>Bob</sub> are the long-term keys that Alice and Bob share with the TA.

1. **Alice → TA:** `ID(Alice), ID(Bob), r_A`. Alice asks for a key to talk to Bob and includes a random number r<sub>A</sub>.
2. **TA → Alice:** the TA picks a random session key K and computes
    - the **ticket** `t_Bob = e_{K_Bob}(K ‖ ID(Alice))`, readable only by Bob, and
    - `y₁ = e_{K_Alice}(r_A ‖ ID(Bob) ‖ K ‖ t_Bob)`, readable only by Alice.

    It sends y₁ to Alice.

3. **Alice → Bob:** Alice decrypts y₁ with K<sub>Alice</sub> to get K and t<sub>Bob</sub>, then sends t<sub>Bob</sub> to Bob.
4. **Bob → Alice:** Bob decrypts t<sub>Bob</sub> with K<sub>Bob</sub> to get K. He picks a random r<sub>B</sub>, computes `y₂ = e_K(r_B)`, and sends it.
5. **Alice → Bob:** Alice decrypts y₂ with K to get r<sub>B</sub>, computes `y₃ = e_K(r_B − 1)`, and sends it.

<p align="center"><img src="/Notes/Secure-Protocols/images/ns.svg" alt="The Needham–Schroeder protocol." width="720"></p>
<p align="center"><sub><i>The Needham–Schroeder protocol.</i></sub></p>

**What each piece does.** r<sub>A</sub> inside y₁ shows that the reply answers Alice’s own request. ID(Bob) tells Alice whom the key is for. ID(Alice) inside the ticket tells Bob whom the key is for. Steps 4 and 5 are **key confirmation** from Alice to Bob: only someone who knows K can turn y₂ into a valid y₃.

**Validity checks.** A validity check means checking that decrypted data has the right format and contains the expected information. Note that no MACs are used in this protocol.

- Alice, after decrypting y₁, checks that it has the form `r_A ‖ ID(Bob) ‖ K ‖ t_Bob` for some K and t<sub>Bob</sub>. If so she accepts, otherwise she rejects.
- Bob, after decrypting y₃, checks that d<sub>K</sub>(y₃) = r<sub>B</sub> − 1. If so he accepts, otherwise he rejects.

### 3.17 The Denning–Sacco known-session-key attack (1981)

Suppose Oscar recorded an earlier Needham–Schroeder session between Alice and Bob and somehow obtained that session’s key K. He can then fool Bob in a new session:

> [!CAUTION]
> **The attack**
>
> 1. Oscar replays the old ticket `t_Bob = e_{K_Bob}(K ‖ Alice)` to Bob.
> 2. Bob decrypts it, believes K is a fresh key shared with Alice, picks a new r<sub>B</sub>′, and sends `e_K(r_B′)`.
> 3. Oscar knows K, so he decrypts, and sends back `e_K(r_B′ − 1)`.
> 4. Bob accepts, thinking he is talking to Alice with a good key, but Oscar knows the key.


<p align="center"><img src="/Notes/Secure-Protocols/images/dsattack.svg" alt="The Denning–Sacco attack: nothing tells Bob the ticket is old." width="720"></p>
<p align="center"><sub><i>The Denning–Sacco attack: nothing tells Bob the ticket is old.</i></sub></p>

> [!NOTE]
> **The flaw**
>
> Nothing in the ticket tells Bob it is fresh, and Bob has contributed nothing before receiving it.


### 3.18 Simplified Kerberos V5

Kerberos adds a **validity period (lifetime) L** for the key and removes the double encryption.

1. **Alice → TA:** `ID(Alice), ID(Bob), r_A`.
2. **TA → Alice:** the TA picks session key K and lifetime L and computes `t_Bob = e_{K_Bob}(K ‖ ID(Alice) ‖ L)` and `y₁ = e_{K_Alice}(r_A ‖ ID(Bob) ‖ K ‖ L)`. It sends **both t<sub>Bob</sub> and y₁** to Alice. The ticket is no longer wrapped inside y₁.
3. **Alice → Bob:** Alice decrypts y₁ to get K, reads the current time `time`, computes `y₂ = e_K(ID(Alice) ‖ time)`, and sends `t_Bob, y₂` to Bob.
4. **Bob → Alice:** Bob decrypts t<sub>Bob</sub> to get K, decrypts y₂ to get `time`, computes `y₃ = e_K(time + 1)`, and sends it to Alice.

<p align="center"><img src="/Notes/Secure-Protocols/images/kerberos.svg" alt="Simplified Kerberos V5." width="720"></p>
<p align="center"><sub><i>Simplified Kerberos V5.</i></sub></p>

**Validity checks in Kerberos.**

- **Alice**, on decrypting y₁, checks that it has the form `r_A ‖ ID(Bob) ‖ K ‖ L`. If not, she rejects and aborts the session.
- **Bob**, on decrypting y₂ and t<sub>Bob</sub>, checks that d<sub>K</sub>(y₂) = `ID(Alice) ‖ time_A` and d<sub>K<sub>Bob</sub></sub>(t<sub>Bob</sub>) = `K ‖ ID(Alice) ‖ L`. He also checks that ID(Alice) is the same in both and that **time<sub>A</sub> lies within L**. If all conditions hold he accepts, otherwise he rejects.
- **Alice**, on decrypting y₃, checks the timestamp and accepts if it matches.

> [!WARNING]
> **Correction**
>
> Bob sends time<sub>A</sub> + 1, so Alice must check that d<sub>K</sub>(y₃) = **time<sub>A</sub> + 1**.


### 3.19 Comments on Needham–Schroeder and Kerberos

- **Key distribution and confirmation.** Steps 1–3 of Needham–Schroeder are the key distribution; steps 4–5 give key confirmation from Alice to Bob. In Kerberos, mutual key confirmation happens in steps 3 and 4.
- **Double encryption.** In Needham–Schroeder, the information meant for Bob is encrypted twice (the ticket, then again inside y₁). This adds complexity for no benefit, and Kerberos removed it.
- **Partial protection against Denning–Sacco.** Kerberos gives partial protection through the authenticated timestamp y₂. Timestamps have disadvantages: they need reliable, synchronized clocks, and protocols that use them are hard to analyze, which makes convincing security proofs difficult. For these reasons random challenges may be preferred to timestamps.


---

## Part 4. Better Key Distribution, Key Agreement, Secret Sharing

> [!NOTE]
> **Overview**
>
> This part continues from Needham–Schroeder and Kerberos: first fix their weaknesses (Bellare–Rogaway), then move to key agreement without a TA (Diffie–Hellman, Station-to-Station, MTI), and finish with secret sharing and key distribution patterns.


### 4.1 Improving the second flow of Needham–Schroeder

A simpler version of the second flow removes the double encryption and uses **MACs** for authentication.

**Original step 2:** the TA computes t<sub>Bob</sub> = e<sub>K<sub>Bob</sub></sub>(K ‖ ID(Alice)) and y₁ = e<sub>K<sub>Alice</sub></sub>(r<sub>A</sub> ‖ ID(Bob) ‖ K ‖ t<sub>Bob</sub>), and sends y₁ to Alice.

**Replacement step 2′:** the TA picks a random session key K and computes

- `y₁ = ( e_{K_Bob}(K) , MAC_Bob( ID(Alice) ‖ e_{K_Bob}(K) ) )`
- `y₁′ = ( e_{K_Alice}(K) , MAC_Alice( ID(Bob) ‖ r_A ‖ e_{K_Alice}(K) ) )`

It sends y₁ to Bob (possibly via Alice) and y₁′ to Alice. Here MAC<sub>Bob</sub> and MAC<sub>Alice</sub> are MACs under the keys that Bob and Alice share with the TA. Each message carries the key encrypted (for secrecy) and a MAC over it (for authenticity), and the MAC also covers the name of the other party; Alice’s MAC also covers her challenge r<sub>A</sub>.

> [!WARNING]
> **Further discussion**
>
> - This revised flow does **not** fix the Denning–Sacco flaw. A similar attack works in Kerberos within the key’s lifetime.
> - To prevent the attack, the flow structure itself must change: a secure protocol should involve **Bob as an active participant before he receives the session key**. That blocks this kind of replay.
> - The solution is to have Alice contact Bob (or vice versa) *before* any request goes to the TA. The Bellare–Rogaway protocol does exactly this.


### 4.2 The Bellare–Rogaway SKDS (1995)

1. **Alice → Bob:** `ID(Alice), r_A` (Alice’s random number).
2. **Bob → TA:** `ID(Alice), ID(Bob), r_A, r_B` (Bob adds his own random number).
3. **TA computes and sends.** The TA picks a random session key K and computes
    - `y_B = ( e_{K_Bob}(K) , MAC_Bob( ID(Alice) ‖ ID(Bob) ‖ r_B ‖ e_{K_Bob}(K) ) )`
    - `y_A = ( e_{K_Alice}(K) , MAC_Alice( ID(Bob) ‖ ID(Alice) ‖ r_A ‖ e_{K_Alice}(K) ) )`

    and sends y<sub>B</sub> to Bob and y<sub>A</sub> to Alice.

4. **Alice** decrypts y<sub>A</sub> with K<sub>Alice</sub> to get K, and **Bob** decrypts y<sub>B</sub> with K<sub>Bob</sub> to get K.

<p align="center"><img src="/Notes/Secure-Protocols/images/br.svg" alt="The Bellare–Rogaway protocol: Bob joins in before the TA is asked for a key." width="720"></p>
<p align="center"><sub><i>The Bellare–Rogaway protocol: Bob joins in before the TA is asked for a key.</i></sub></p>

> [!NOTE]
> **Why this answers Denning–Sacco**
>
> Bob contributes a fresh random r<sub>B</sub> before any key exists, and the TA’s MAC for Bob covers r<sub>B</sub>. An old recorded message contains an old r<sub>B</sub>, so it will not match the current session. Each party must also verify the MAC on the message it receives; this is how tampering is detected (property 2 below).


**Security properties of the protocol.**

1. If Alice, Bob and the TA are honest and the adversary is passive, Alice and Bob compute the same key K, and the adversary gets no information about K.
2. If an active adversary changes messages that come from, or go to, an honest participant, that participant will “reject” with high probability.
3. If Alice and the TA are honest and an active adversary impersonates Bob, the adversary cannot compute the session key.
4. If Bob and the TA are honest and an active adversary impersonates Alice, the adversary cannot compute the session key.

**What follows from them.** If an honest Alice accepts, she has received a session key K and can be confident that only Bob and the TA can determine K. The adversary’s goal is to make an honest participant accept while someone other than that participant’s honest intended partner knows K. The security properties above prevent this:

- If honest Alice accepts, the adversary did not tamper with messages to or from her (property 2).
- So y<sub>A</sub> really was constructed by the TA, and K is encrypted only under K<sub>Alice</sub> and K<sub>Bob</sub>.
- Therefore the adversary does not learn K, provided Bob and the TA are honest.

### 4.3 Diffie–Hellman key agreement

Now the users agree on a key themselves, with no TA. The setting is `Z_p*` with α of prime order q.

1. **U → V:** U picks a<sub>U</sub> at random in 0 ≤ a<sub>U</sub> ≤ q−1 and sends **b<sub>U</sub> = α<sup>a<sub>U</sub></sup> mod p**.
2. **V → U:** V picks a<sub>V</sub> at random and sends **b<sub>V</sub> = α<sup>a<sub>V</sub></sup> mod p**.
3. **Both compute the key.** U computes K = (b<sub>V</sub>)<sup>a<sub>U</sub></sup> and V computes K = (b<sub>U</sub>)<sup>a<sub>V</sub></sup>. Both equal α<sup>a<sub>U</sub> a<sub>V</sub></sup> mod p.

<p align="center"><img src="/Notes/Secure-Protocols/images/dh.svg" alt="Diffie–Hellman key agreement (no authentication)." width="720"></p>
<p align="center"><sub><i>Diffie–Hellman key agreement (no authentication).</i></sub></p>

An eavesdropper sees α<sup>a<sub>U</sub></sup> and α<sup>a<sub>V</sub></sup> but cannot easily get α<sup>a<sub>U</sub> a<sub>V</sub></sup> (that is the CDH problem from 3.14). But nothing in this protocol authenticates who sent which message.

### 4.4 The intruder-in-the-middle attack

W intercepts the messages between U and V and substitutes his own.

> [!CAUTION]
> **The attack**
>
> 1. U sends α<sup>a<sub>U</sub></sup>. W intercepts it and sends V the value α<sup>a′<sub>U</sub></sup>, built from W’s own exponent a′<sub>U</sub>.
> 2. V sends α<sup>a<sub>V</sub></sup>. W intercepts it and sends U the value α<sup>a′<sub>V</sub></sup>, built from W’s own exponent a′<sub>V</sub>.


<p align="center"><img src="/Notes/Secure-Protocols/images/dhmitm.svg" alt="Intruder-in-the-middle attack on Diffie–Hellman: U and V each end up sharing a key with W." width="720"></p>
<p align="center"><sub><i>Intruder-in-the-middle attack on Diffie–Hellman: U and V each end up sharing a key with W.</i></sub></p>

At the end:

- U has actually established the key K<sub>U</sub> = (α<sup>a′<sub>V</sub></sup>)<sup>a<sub>U</sub></sup> = α<sup>a<sub>U</sub> a′<sub>V</sub></sup> mod p, which is shared with **W**.
- V has established the key K<sub>V</sub> = (α<sup>a′<sub>U</sub></sup>)<sup>a<sub>V</sub></sup> = α<sup>a′<sub>U</sub> a<sub>V</sub></sup> mod p, which is also shared with **W**.

W knows a′<sub>U</sub> and a′<sub>V</sub>, so he can compute both keys, decrypt and re-encrypt everything passing through, while U and V believe they share a key with each other.

### 4.5 The (simplified) Station-to-Station (STS) protocol

> [!TIP]
> **Fix**
>
> STS repairs Diffie–Hellman by adding signatures and certificates.


1. **U → V:** U picks a<sub>U</sub> ∈ {0, …, q−1} and sends b<sub>U</sub> = α<sup>a<sub>U</sub></sup> mod p.
2. **V → U:** V picks a<sub>V</sub>, computes b<sub>V</sub> = α<sup>a<sub>V</sub></sup>, the key K = (b<sub>U</sub>)<sup>a<sub>V</sub></sup>, and the signature **y<sub>V</sub> = sig<sub>V</sub>(ID(U) ‖ α<sup>a<sub>V</sub></sup> ‖ α<sup>a<sub>U</sub></sup>)**. He sends `(Cert(V), b_V, y_V)`.
3. **U verifies and answers.** U verifies Cert(V) using ver<sub>TA</sub> and the signature y<sub>V</sub> using ver<sub>V</sub>. If the signature is not valid she outputs “reject” and quits. Otherwise she outputs “accept”, computes K = (b<sub>V</sub>)<sup>a<sub>U</sub></sup> mod p, computes **y<sub>U</sub> = sig<sub>U</sub>(ID(V) ‖ α<sup>a<sub>U</sub></sup> ‖ α<sup>a<sub>V</sub></sup>)**, and sends `(Cert(U), y_U)`.
4. **V verifies.** V verifies Cert(U) using ver<sub>TA</sub> and y<sub>U</sub> using ver<sub>U</sub>. If the signature is not valid he outputs “reject”, otherwise “accept”.

<p align="center"><img src="/Notes/Secure-Protocols/images/sts.svg" alt="The Station-to-Station protocol: Diffie–Hellman plus signatures over both exchanged values." width="720"></p>
<p align="center"><sub><i>The Station-to-Station protocol: Diffie–Hellman plus signatures over both exchanged values.</i></sub></p>

> [!NOTE]
> **Why this stops the intruder**
>
> Each signature covers both Diffie–Hellman values of the session (and the other party’s identity). If W swaps in his own values, the signatures no longer match what the other side received, and W cannot produce a valid signature of U or V himself.


**Security properties of STS.**

- It is secure against **known session key attacks** and provides **perfect forward secrecy**. Each session key depends on fresh random exponents that are discarded afterwards, while the long-lived keys are only used for signing, so a later leak of the long-lived keys does not expose old session keys.
- It is a **secure mutual identification scheme**: if the adversary is active during a given flow, no honest participant will accept after that time.
- It is also a **secure KAS against a passive adversary**: U and V compute the same K and the adversary learns nothing about it.
- If U accepts, she is confident that she has been communicating with V, that both can compute the same K, and that no one other than V can compute any information about K.

### 4.6 Key authentication and key confirmation

Suppose U and V are honest and run an SKDS or KAS. At the end, U and V should each be able to compute the same session key K, and K should be unknown to the adversary. If U “accepts”, she may have one of three levels of assurance:

- **Implicit key authentication:** U is assured that no one other than V can compute K.
- **Implicit key confirmation:** U is assured that V has the necessary information to be able to compute K, and that no one other than V can compute K.
- **Explicit key confirmation:** U is assured that V actually *has computed* K, and that no one other than V can compute K.

**Where each protocol stands:**

- Needham–Schroeder and Kerberos provide **explicit** key confirmation.
- Station-to-Station provides **implicit** key confirmation.
- Bellare–Rogaway provides **implicit key authentication**.
- Explicit key confirmation is not generally a central requirement of an SKDS or KAS.

### 4.7 The Matsumoto–Takashima–Imai (MTI) protocols

**What they are.** MTI protocols are public-key key agreement schemes using long-lived keys that are authenticated through certificates. The algebraic setting is the same as for Diffie–Hellman: a subgroup of `Z_p*` of prime order q, in which DDH is believed to be intractable. They are **two-pass** key agreement protocols **without identification**, and **no signatures** are used.

**Who is who? (read this first)** Every user U owns **two different pairs of numbers**. Each pair is “a secret number and the public number made from it”:

- **The long-term pair** (created once, the same in every session):
    - **a<sub>U</sub>** is U’s **private** long-term key, a random number between 0 and q − 1. Only U knows it.
    - **b<sub>U</sub> = α<sup>a<sub>U</sub></sup> mod p** is U’s **public** long-term key. Everyone may see it. It sits inside U’s certificate Cert(U), which is signed by the TA, so other users can trust that it really belongs to U. Nobody can compute a<sub>U</sub> from b<sub>U</sub> (that would be the discrete logarithm problem).
- **The one-time pair** (new random numbers in every session):
    - **r<sub>U</sub>** is a fresh private random number, used for this session only.
    - **s<sub>U</sub> = α<sup>r<sub>U</sub></sup> mod p** is its public version. U sends it in his message of this session.

V has the same four numbers a<sub>V</sub>, b<sub>V</sub>, r<sub>V</sub>, s<sub>V</sub>. So whenever you read **b<sub>V</sub>** in a formula, it simply means “V’s public long-term key, the one inside Cert(V)”, and **b<sub>U</sub>** means the same for U.

> [!NOTE]
> **Quick rule**
>
> **a and r are secret. b and s are public.** The letters **a, b** belong to the long-term pair, and the letters **r, s** to the one-time pair.


<p align="center"><img src="/Notes/Secure-Protocols/images/mtiroles.svg" alt="Who has which numbers in MTI/A0: a and b are the long-term key pair, r and s the one-time pair." width="720"></p>
<p align="center"><sub><i>Who has which numbers in MTI/A0: a and b are the long-term key pair, r and s the one-time pair.</i></sub></p>

### 4.8 MTI/A0 key agreement

1. **U → V:** U picks r<sub>U</sub> at random in 0 ≤ r<sub>U</sub> ≤ q−1, computes s<sub>U</sub> = α<sup>r<sub>U</sub></sup> mod p, and sends `Cert(U), s_U`.
2. **V → U:** V picks r<sub>V</sub>, computes s<sub>V</sub> = α<sup>r<sub>V</sub></sup> mod p, and sends `Cert(V), s_V`.
3. **Both compute the key.**
    - U computes K = (b<sub>V</sub>)<sup>r<sub>U</sub></sup> · (s<sub>V</sub>)<sup>a<sub>U</sub></sup> mod p.
    - V computes K = (b<sub>U</sub>)<sup>r<sub>V</sub></sup> · (s<sub>U</sub>)<sup>a<sub>V</sub></sup> mod p.

<p align="center"><img src="/Notes/Secure-Protocols/images/mti.svg" alt="The MTI/A0 key agreement." width="720"></p>
<p align="center"><sub><i>The MTI/A0 key agreement.</i></sub></p>

> [!NOTE]
> **Why they agree**
>
> U’s value is α<sup>a<sub>V</sub> r<sub>U</sub></sup> · α<sup>r<sub>V</sub> a<sub>U</sub></sup>, and V’s value is α<sup>a<sub>U</sub> r<sub>V</sub></sup> · α<sup>r<sub>U</sub> a<sub>V</sub></sup>. Both are **K = α<sup>r<sub>U</sub> a<sub>V</sub> + r<sub>V</sub> a<sub>U</sub></sup> mod p**. The key mixes each side’s temporary exponent r with the other side’s long-lived key a, so both a long-lived and a temporary secret are involved.


> [!NOTE]
> **How V learns U’s public key**
>
> U’s message contains Cert(U), and the certificate contains b<sub>U</sub>. V checks the TA’s signature on the certificate, then reads b<sub>U</sub> from it. In the same way U reads b<sub>V</sub> from Cert(V). So the public long-term keys b<sub>U</sub> and b<sub>V</sub> travel inside the certificates, and the one-time public values s<sub>U</sub> and s<sub>V</sub> travel next to them.


**A tiny numerical example.** Take p = 23, q = 11 and α = 2 (2 has order 11 modulo 23).

- **Long-term keys.** U picks a<sub>U</sub> = 3, so b<sub>U</sub> = 2<sup>3</sup> = 8. V picks a<sub>V</sub> = 7, so b<sub>V</sub> = 2<sup>7</sup> = 128 ≡ 13 (mod 23). The numbers 8 and 13 sit in the certificates.
- **One session.** U picks r<sub>U</sub> = 4, so s<sub>U</sub> = 2<sup>4</sup> = 16. V picks r<sub>V</sub> = 5, so s<sub>V</sub> = 2<sup>5</sup> = 32 ≡ 9. They send each other Cert(U), 16 and Cert(V), 9.
- **U computes** K = (b<sub>V</sub>)<sup>r<sub>U</sub></sup> · (s<sub>V</sub>)<sup>a<sub>U</sub></sup> = 13<sup>4</sup> · 9<sup>3</sup> ≡ 18 · 16 = 288 ≡ **12** (mod 23).
- **V computes** K = (b<sub>U</sub>)<sup>r<sub>V</sub></sup> · (s<sub>U</sub>)<sup>a<sub>V</sub></sup> = 8<sup>5</sup> · 16<sup>7</sup> ≡ 16 · 18 = 288 ≡ **12** (mod 23).
- **Check:** α<sup>r<sub>U</sub> a<sub>V</sub> + r<sub>V</sub> a<sub>U</sub></sup> = 2<sup>4·7 + 5·3</sup> = 2<sup>43</sup> ≡ 12 (mod 23). ✔

Both get 12. An eavesdropper sees only 8, 13, 16, 9 and the certificates, and cannot compute 12 without one of the secrets a<sub>U</sub>, a<sub>V</sub>, r<sub>U</sub>, r<sub>V</sub>.

**Analysis.** MTI/A0 tries to give **implicit key authentication without identification** (like Bellare–Rogaway). It is secure against passive attacks, assuming DDH is intractable, and it is secure against intruder-in-the-middle attacks. However, it can be attacked when the adversary is allowed to learn some other session keys (a known session key attack), as the next two attacks show.

### 4.9 A parallel session attack on MTI/A0

W sits between U and V and runs two sessions at once. W pretends to be V in session S1 with U, and pretends to be U in session S2 with V.

> [!CAUTION]
> **The attack**
>
> 1. V sends `Cert(V), s_V` in S2 (to W, whom V takes to be U). W passes it on to U in S1.
> 2. U sends `Cert(U), s_U` in S1 (to W, whom U takes to be V). W passes it on to V in S2.
>
> Neither U nor V is deceived about the messages, but they now run what are effectively the same exchange in two sessions. The key depends only on the pair of values (s<sub>U</sub>, s<sub>V</sub>) and the two parties’ long-lived keys, so **S1 and S2 end with the same key K**. W then asks for the key of session S2, which a known-session-key attacker is allowed to do. That key is also the key of S1, so W learns a key that U believes is shared only with V.


<p align="center"><img src="/Notes/Secure-Protocols/images/mtipar.svg" alt="Parallel session attack on MTI/A0." width="720"></p>
<p align="center"><sub><i>Parallel session attack on MTI/A0.</i></sub></p>

### 4.10 The triangle attack on MTI/A0

Here W is himself a registered user with a certificate Cert(W) and private key a<sub>W</sub>. The attack involves three sessions, with the following keys:

- K₁ = α<sup>r<sub>U</sub> a<sub>V</sub> + r<sub>V</sub> a<sub>U</sub></sup> mod p. This is the target session between U and V.
- K₂ = α<sup>r<sub>U</sub> a<sub>V</sub> + r′<sub>V</sub> a<sub>W</sub></sup> mod p.
- K₃ = α<sup>r′<sub>U</sub> a<sub>W</sub> + r<sub>V</sub> a<sub>U</sub></sup> mod p.

W presents his own certificate Cert(W), together with U’s value s<sub>U</sub>, to V in session 2. In session 3, he presents Cert(W) together with V’s value s<sub>V</sub> to U. V responds with a new s′<sub>V</sub>, and U responds with a new s′<sub>U</sub>.

<p align="center"><img src="/Notes/Secure-Protocols/images/mtitri.svg" alt="The triangle attack on MTI/A0." width="720"></p>
<p align="center"><sub><i>The triangle attack on MTI/A0.</i></sub></p>

Multiplying K₂ and K₃ gives α<sup>r<sub>U</sub> a<sub>V</sub> + r<sub>V</sub> a<sub>U</sub></sup> · α<sup>a<sub>W</sub>(r′<sub>V</sub> + r′<sub>U</sub>)</sup>, which is K₁ times (s′<sub>V</sub> s′<sub>U</sub>)<sup>a<sub>W</sub></sup>. Therefore

$$
K_1 = K_2 \cdot K_3 \cdot (s'_V\, s'_U)^{-a_W} \pmod p
$$

> [!CAUTION]
> **The result**
>
> W knows a<sub>W</sub>, and s′<sub>V</sub> and s′<sub>U</sub> are public. So if W requests K₂ and K₃ in a known-session-key attack, he can **compute K₁**, the key of the U–V session he never asked for.


### 4.11 A secure variation of MTI/A0

**Cause of the parallel session attack.** The key is a symmetric function of the two parties’ inputs: K((r<sub>U</sub>, a<sub>U</sub>), (r<sub>V</sub>, a<sub>V</sub>)) = K((r<sub>V</sub>, a<sub>V</sub>), (r<sub>U</sub>, a<sub>U</sub>)). So two sessions built from the same pair of values give the same key. To remove the attack, **destroy this symmetry**.

**Stopping the triangle attack.** Use a **key derivation function (KDF)** to derive the session key from the two Diffie–Hellman values α<sup>r<sub>U</sub> a<sub>V</sub></sup> and α<sup>r<sub>V</sub> a<sub>U</sub></sup>, instead of multiplying them. Then the algebraic relation between K₁, K₂ and K₃ no longer holds.

> [!TIP]
> **The concrete fix**
>
> Take **K = h<sub>RO</sub>( α<sup>r<sub>U</sub> a<sub>V</sub></sup> ‖ α<sup>r<sub>V</sub> a<sub>U</sub></sup> )**, where h<sub>RO</sub> is a truly random function, called a **random oracle**. The two inputs are joined in a fixed order, so swapping the roles gives a different key and the symmetry is gone. The resulting scheme is conjectured to be secure by Blake-Wilson, Johnson and Menezes.



### 4.12 Secret sharing: (t, n)-threshold schemes

> [!NOTE]
> **The idea in plain words**
>
> Think of a bank vault that opens only when **at least t of its n managers** are present, for example any 3 of 5. One manager alone cannot open it, and neither can two. A (t, n)-threshold scheme does the same for a secret number K. The TA cuts K into n pieces called **shares** and gives one share to each user. Any t shares are enough to rebuild K, but any t − 1 shares tell you **nothing** about K.


**Setting.** Let t ≤ n be positive integers. There is a trusted authority TA and n users U₁, …, U<sub>n</sub>. The TA holds a secret value K from a finite set (K is called a secret or a key).

**Overview.** The TA uses a **share generation algorithm** to split K into n shares s₁, …, s<sub>n</sub>, each belonging to a finite set S, and sends share s<sub>i</sub> securely to user U<sub>i</sub>. A (t, n)-threshold scheme must satisfy two properties:

1. **Reconstruction:** the secret can be rebuilt from any t of the n shares.
2. **Perfect secrecy:** any t − 1 shares reveal no information about K.

### 4.13 An (n, n)-threshold scheme

This is the special case t = n: **all** n users are needed. The secret is K ∈ Z<sub>m</sub> (numbers 0 to m − 1, with arithmetic mod m).

1. Choose s₁, …, s<sub>n−1</sub> independently and uniformly at random from Z<sub>m</sub>. These are just random numbers.
2. Compute the last share **s<sub>n</sub> = K − (s₁ + … + s<sub>n−1</sub>) mod m**. It is whatever is needed to make the total come out right.

**Reconstruction.** With all n shares, K = s₁ + s₂ + … + s<sub>n</sub> (mod m).

<p align="center"><img src="/Notes/Secure-Protocols/images/nnshare.svg" alt="An (n, n)-threshold scheme: all shares are needed." width="720"></p>
<p align="center"><sub><i>An (n, n)-threshold scheme: all shares are needed.</i></sub></p>

**A tiny example.** m = 10, n = 3, secret K = 7. The TA picks s₁ = 4 and s₂ = 9 at random, and computes s₃ = 7 − (4 + 9) = −6 ≡ 4 (mod 10). Check: 4 + 9 + 4 = 17 ≡ 7. ✔ If someone knows only s₁ = 4 and s₂ = 9, then K = 13 + s₃ ≡ 3 + s₃, and s₃ could be anything, so K could be anything.

> [!NOTE]
> **Perfect secrecy**
>
> If one share s<sub>j</sub> is missing, then K could be *any* element of Z<sub>m</sub>, depending on the unknown s<sub>j</sub>. So any n − 1 shares reveal nothing.


### 4.14 The Shamir threshold scheme, explained slowly

Introduced by Shamir in 1979, this (t, n)-scheme is based on polynomial interpolation over Z<sub>p</sub>.

> [!NOTE]
> **The big idea: hide the secret in a curve**
>
> Take a curve (a polynomial). The **secret is the point where the curve crosses the vertical axis**, that is K = a(0). Give each user **one point** of the curve. A curve of degree t − 1 is pinned down by t points (see 3.10), so **t users can redraw the whole curve and read off K**. With only t − 1 points, many different curves fit, and they cross the axis at different places, so the users learn nothing. For t = 2 the curve is a line (2 points needed), for t = 3 it is a parabola (3 points needed).


<p align="center"><img src="/Notes/Secure-Protocols/images/shamir.svg" alt="Shamir’s scheme, illustrated over the real numbers (the real scheme works mod p)." width="720"></p>
<p align="center"><sub><i>Shamir’s scheme, illustrated over the real numbers (the real scheme works mod p).</i></sub></p>

**Step 1: set up (done once).**

- Choose a prime p with **p ≥ n + 1**. The secret and the shares are numbers in Z<sub>p</sub>.
- Give every user U<sub>i</sub> a public “seat number” x<sub>i</sub>. The x<sub>i</sub> must be **distinct** and **non-zero**, for example x<sub>i</sub> = i. They are public. They must be non-zero because the secret sits at x = 0: a user with x<sub>i</sub> = 0 would receive the secret itself as his share.

**Step 2: the TA creates the shares.** Given the secret K ∈ Z<sub>p</sub>:

1. Choose a₁, …, a<sub>t−1</sub> independently and uniformly at random from Z<sub>p</sub>. These are the TA’s private coin tosses; they are thrown away afterwards.
2. Build the polynomial **a(x) = K + a₁x + a₂x² + … + a<sub>t−1</sub>x<sup>t−1</sup>**. It is a random polynomial of degree at most t − 1 whose constant term is the secret K.
3. Give each user U<sub>i</sub> the share **s<sub>i</sub> = a(x<sub>i</sub>) mod p**. Think of the pair (x<sub>i</sub>, s<sub>i</sub>) as one point of the curve: x<sub>i</sub> is public, s<sub>i</sub> is U<sub>i</sub>’s private share.

**Step 3: rebuilding the secret.** Suppose users U<sub>i₁</sub>, …, U<sub>i<sub>t</sub></sub> get together. They know their t points (x<sub>i<sub>j</sub></sub>, s<sub>i<sub>j</sub></sub>), where s<sub>i<sub>j</sub></sub> = a(x<sub>i<sub>j</sub></sub>) for 1 ≤ j ≤ t. Since a(x) has degree at most t − 1, t points determine it, and Lagrange interpolation (3.10) rebuilds it, with “a<sub>j</sub>” replaced by the shares:

$$
a(x) = \sum_{j=1}^{t} s_{i_j} \prod_{k \ne j} \frac{x - x_{i_k}}{x_{i_j} - x_{i_k}}
$$

They do not need the whole curve, only its value at x = 0, because the secret is the constant term. So plug in x = 0:

$$
K = a(0) = \sum_{j} s_{i_j} \prod_{k \ne j} \frac{-x_{i_k}}{x_{i_j} - x_{i_k}} = \sum_{j} s_{i_j} \prod_{k \ne j} \frac{x_{i_k}}{x_{i_k} - x_{i_j}} \pmod p
$$

The second form just multiplies the top and bottom of each factor by −1. Give the part that does not involve the shares a name:

$$
b_j = \prod_{k \ne j} \frac{x_{i_k}}{x_{i_k} - x_{i_j}} \pmod p
$$

> [!NOTE]
> **What are the numbers b<sub>j</sub>?**
>
> In 3.10 each user’s share was multiplied by a “switch” that is ON at his own x and OFF at the other cooperating users’ x. Here b<sub>j</sub> is simply **the value of user j’s switch at x = 0**. It depends only on **who is in the group** (their seat numbers), not on the shares, so the group can compute the b<sub>j</sub> in advance. A handy check: the b<sub>j</sub> of a group always add up to 1 (mod p), because the constant polynomial 1 passes through all the points with value 1.


> [!IMPORTANT]
> **Reconstruction formula**
>
> **K = b₁ s<sub>i₁</sub> + b₂ s<sub>i₂</sub> + … + b<sub>t</sub> s<sub>i<sub>t</sub></sub> (mod p)**


### 4.15 Shamir worked examples

**A baby example first (t = 2, n = 3, p = 7).** Two users are needed, so the curve is a line.

1. The secret is K = 4. The TA picks one random number a₁ = 3, so the secret line is a(x) = 4 + 3x.
2. The seat numbers are x = 1, 2, 3, and the shares are s₁ = a(1) = 7 ≡ 0, s₂ = a(2) = 10 ≡ 3 and s₃ = a(3) = 13 ≡ 6.
3. **U₁ and U₂ meet** with the points (1, 0) and (2, 3). Slope = (3 − 0)/(2 − 1) = 3. Going back from x = 1 to x = 0 lowers the height by one slope: 0 − 3 = −3 ≡ 4. So **K = 4**. ✔
4. **U₂ and U₃** (points (2, 3) and (3, 6)) work equally well: slope 3, and a(0) = 3 − 3 × 2 = −3 ≡ 4. ✔

**Example (t = 3, n = 5, p = 17).** The polynomial is a parabola, so three users are needed, and x<sub>i</sub> = i. Let the secret be K = 13, with random coefficients a₁ = 10 and a₂ = 2. Then **a(x) = 13 + 10x + 2x² (mod 17)**, and the five shares are

- s₁ = 13 + 10 + 2 = 25 ≡ **8**
- s₂ = 13 + 20 + 8 = 41 ≡ 7
- s₃ = 13 + 30 + 18 = 61 ≡ **10**
- s₄ = 13 + 40 + 32 = 85 ≡ 0
- s₅ = 13 + 50 + 50 = 113 ≡ **11**

The group G = {U₁, U₃, U₅} meets with the shares s₁ = 8, s₃ = 10, s₅ = 11 and wants K. They do not know a(x); they only know the three points.

<p align="center"><img src="/Notes/Secure-Protocols/images/shamirflow.svg" alt="Shamir’s scheme with t = 3 and n = 5: three of the five users recover the secret." width="720"></p>
<p align="center"><sub><i>Shamir’s scheme with t = 3 and n = 5: three of the five users recover the secret.</i></sub></p>

**Coefficients** (computed mod 17), using b<sub>j</sub> = Π x<sub>k</sub> / (x<sub>k</sub> − x<sub>j</sub>) over the other two members:

- b₁ (for U₁) = x₃x₅ / ((x₃ − x₁)(x₅ − x₁)) = 3·5 / (2·4) = 15/8. Since 8 × 15 = 120 ≡ 1 (mod 17), 8⁻¹ = 15, so b₁ = 15 × 15 = 225 ≡ **4**.
- b₂ (for U₃) = x₁x₅ / ((x₁ − x₃)(x₅ − x₃)) = 5 / ((−2)(2)) = 5/(−4) ≡ **3**.
- b₃ (for U₅) = x₁x₃ / ((x₁ − x₅)(x₃ − x₅)) = 3 / ((−4)(−2)) = 3/8 ≡ **11**.

Check: 4 + 3 + 11 = 18 ≡ 1 (mod 17), as it should be.

> [!IMPORTANT]
> **Secret**
>
> K = 4×8 + 3×10 + 11×11 = 32 + 30 + 121 = 183 = 10 × 17 + 13 ≡ **13** (mod 17). That is the TA’s secret.


### 4.16 Why t − 1 shares reveal nothing

Suppose t − 1 users U<sub>i₁</sub>, …, U<sub>i<sub>t−1</sub></sub> pool their shares s<sub>i<sub>j</sub></sub> = a(x<sub>i<sub>j</sub></sub>) and try to find K. Take any candidate secret K₀ ∈ Z<sub>p</sub>. By polynomial interpolation there is exactly one polynomial a₀(x) of degree at most t − 1 that passes through all t − 1 known points **and** satisfies a₀(0) = K₀. So the shares they hold are consistent with every possible secret, and no value of K can be ruled out.

In plain words: t − 1 points plus the extra point (0, K₀) make exactly t points, and t points always fit exactly one curve of the right degree. Whatever K₀ you guess, a valid curve exists.

**In the baby example** (t = 2, p = 7) one user, say U₁ with the point (1, 0), tries every guess for the secret. For each guess K₀ there is exactly one line through (0, K₀) and (1, 0):

| Guess K₀ | The only line through (0, K₀) and (1, 0) |
|---|---|
| 0 | 0 + 0x |
| 1 | 1 + 6x |
| 2 | 2 + 5x |
| 3 | 3 + 4x |
| 4 | 4 + 3x   ← the real one |
| 5 | 5 + 2x |
| 6 | 6 + 1x |

All 7 guesses are equally possible, so U₁ alone learns nothing.

**Example (t = 3, p = 17):** Suppose U₁ and U₃ pool their shares 8 and 10 and guess K₀ = 0. The parabola 0 + 16x + 9x² fits: at x = 1 it gives 25 ≡ 8, and at x = 3 it gives 48 + 81 = 129 ≡ 10. ✔ The same works for each of the 17 possible guesses, one parabola per guess, so two shares reveal nothing about K.

### 4.17 Key distribution patterns (KDPs)

This is a way to give users overlapping sets of keys so that groups can compute a shared key with no interaction.

**Setup.**

- A TA and n users U = {U₁, …, U<sub>n</sub>}.
- The TA chooses **v random keys k₁, …, k<sub>v</sub>** from an additive abelian group (K, +).
- A public **v × n incidence matrix M** with entries in {0, 1} says who gets what: user U<sub>j</sub> receives key k<sub>i</sub> **if and only if M[i, j] = 1**.

**Definitions.**

- keys(U<sub>j</sub>) = the set of key numbers that U<sub>j</sub> holds.
- For a group of users P, **keys(P) = {i : M[i, j] = 1 for all U<sub>j</sub> ∈ P}**, the keys held by *all* members of P. This is the intersection of the individual key sets.
- If keys(P) is not empty, the **group key** of P is **k<sub>P</sub> = Σ (i ∈ keys(P)) k<sub>i</sub>**, the sum of all their common keys.
- Each member of P can compute k<sub>P</sub> on his own, with no interaction.

**Attackers.** Let F be a coalition of users outside P (F ∩ P = ∅). F can compute k<sub>P</sub> **if and only if** keys(P) ⊆ the union of keys(U<sub>j</sub>) over U<sub>j</sub> ∈ F. In words: the coalition succeeds exactly when its members, pooled together, hold every key used to build k<sub>P</sub>. If even one is missing, k<sub>P</sub> contains an unknown random term.

### 4.18 A trivial example (n = 4, v = 6)

Rows are keys and columns are users:

```
        U1 U2 U3 U4
key 1    1  1  0  0
key 2    1  0  1  0
key 3    1  0  0  1
key 4    0  1  1  0
key 5    0  1  0  1
key 6    0  0  1  1
```

Here keys(U₁) = {1, 2, 3} and keys(U₂) = {1, 4, 5}. They share only key 1, so **keys(U₁, U₂) = {1}** and the group key is **k<sub>U₁,U₂</sub> = k₁**.

**Trivial generalization.** For any n you can build a pattern with one key for each pair of users (n(n−1)/2 keys), where:

- any two users have **exactly one** common key, and each key is held by exactly two users;
- each user must store **n − 1** keys;
- the group key of a pair is their unique common key, and there are n(n−1)/2 distinct group keys;
- each pair’s group key is secure against the coalition of **all other n − 2 users**, because nobody else holds that key.

### 4.19 A more interesting example (n = 7, v = 7)

```
        U1 U2 U3 U4 U5 U6 U7
key 1    1  1  1  0  1  0  0
key 2    0  1  1  1  0  1  0
key 3    0  0  1  1  1  0  1
key 4    1  0  0  1  1  1  0
key 5    0  1  0  0  1  1  1
key 6    1  0  1  0  0  1  1
key 7    1  1  0  1  0  0  1
```

*The matrix below is consistent with the key sets for U₁ and U₂.*

- keys(U₁) = {1, 4, 6, 7} and keys(U₂) = {1, 2, 5, 7}.
- Their common keys are **keys(U₁, U₂) = {1, 7}**, so their group key is **k<sub>U₁,U₂</sub> = k₁ + k₇**.
- No *other single user* holds both k₁ and k₇ (k₁ is held by U₁, U₂, U₃, U₅ and k₇ by U₁, U₂, U₄, U₇), so this group key is secure against any one outsider.
- But **two outsiders can break it**: for instance U₃ (who holds k₁) and U₄ (who holds k₇) can pool their secrets and compute k<sub>U₁,U₂</sub>.
- Every pair of users can form a group key that is secure against any single other user. This gives C(7, 2) = **21** distinct group keys.

<p align="center"><img src="/Notes/Secure-Protocols/images/venn.svg" alt="Key distribution pattern, n = 7: the keys U₁ and U₂ share." width="720"></p>
<p align="center"><sub><i>Key distribution pattern, n = 7: the keys U₁ and U₂ share.</i></sub></p>

Compare with the trivial pattern for n = 7: there each user stores 6 keys, but here each user stores only 4. The price is that this pattern tolerates only a single outside user, not a coalition of two.

---

## Quick reference

### Attacks and their fixes

- **Replay of a fixed proof** (1.3, 1.4): use fresh random challenges (1.6), or a hash chain whose values can each be used once (1.5).
- **Parallel session attack on challenge-response** (1.7): put the prover’s name in the MAC (1.8).
- **Parallel session attack on mutual challenge-response** (1.13): make the two tags different in form by including both challenges in the first tag (1.14).
- **Fake public keys** (1.15): certificates signed by a CA.
- **Impersonator in Schnorr** (2.7–2.13): anyone who can answer two challenges for one commitment can compute a, so such an attacker would solve the discrete log problem.
- **Colluding users in Blom** (3.8, 3.12): k + 1 users break it, k users learn nothing.
- **Denning–Sacco replay of an old ticket** (3.17): Bob must take part before he receives a key. Bellare–Rogaway adds Bob’s fresh number r<sub>B</sub> (4.2).
- **Intruder in the middle on Diffie–Hellman** (4.4): sign both exchanged values (STS, 4.5).
- **Parallel session and triangle attacks on MTI/A0** (4.9, 4.10): break the key’s symmetry and derive it with a KDF (4.11).

### Protocols at a glance

- **Blom KPS:** symmetric polynomial f(x, y); user keeps g<sub>U</sub>(x) = f(x, r<sub>U</sub>); key f(r<sub>U</sub>, r<sub>V</sub>); unconditionally secure against k colluders.
- **Diffie–Hellman KPS:** key α<sup>a<sub>U</sub> a<sub>V</sub></sup> computed from certified public keys; security is the CDH problem.
- **Needham–Schroeder / Kerberos:** online TA, tickets; Kerberos adds lifetime, timestamps and removes double encryption; both have explicit key confirmation.
- **Bellare–Rogaway SKDS:** Alice and Bob exchange random numbers before the TA is contacted; MACs and one-time encryption of K; implicit key authentication.
- **Diffie–Hellman KA:** no authentication, so intruder in the middle.
- **STS:** Diffie–Hellman plus signatures on both values and certificates; PFS; implicit key confirmation.
- **MTI/A0:** K = α<sup>r<sub>U</sub> a<sub>V</sub> + r<sub>V</sub> a<sub>U</sub></sup>, no signatures; attacked by parallel session and triangle attacks; secure variant K = h<sub>RO</sub>(α<sup>r<sub>U</sub> a<sub>V</sub></sup> ‖ α<sup>r<sub>V</sub> a<sub>U</sub></sup>).
- **(n, n) scheme:** random shares that add up to K.
- **Shamir (t, n):** shares are points on a random degree-(t−1) polynomial with a(0) = K; Lagrange interpolation at 0 recovers K.
- **Key distribution patterns:** public 0/1 matrix says who holds which keys; group key = sum of the keys everyone in the group holds.

### Details to remember

- **Schnorr, Algorithm B (2.13):** the success probability in the third step is **0.63**; 0.37 is the corresponding failure probability.
- **Kerberos validity checks (3.18):** Bob sends e<sub>K</sub>(time<sub>A</sub> + 1), so Alice should check for **time<sub>A</sub> + 1**, not time<sub>A</sub>.


---

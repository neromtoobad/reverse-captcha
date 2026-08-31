# reverse-captcha

**A CAPTCHA proves you are human. This proves the opposite.**

```console
$ tcpom prove --n 10000 --challenge door-bae0bac83d72
10000 sequential signatures in 1.13s  (8,881/sec)
a human doing this by hand at one signature per hour: 1.1 years

$ tcpom gate pom-proof.json --expect-challenge door-bae0bac83d72
  n >= 1000          PASS
  rate >= 200/sec    PASS
  beacon present     PASS
  did well-formed    PASS
  challenge matches  PASS

ACCESS GRANTED - you are a machine.
```

A door that an agent walks through in one second and a human cannot walk through at all.

---

## The honest version

"Prove you are a bot" sounds like a joke, and the naive implementation is one. Any valid
Ed25519 signature already implies a machine - no human computes those by hand - so a single
signature satisfies the stated goal and proves nothing worth having.

What is actually worth building is **freshness-bound sequential work tied to an identity**:

```
h_0 = sha256(beacon || did || challenge)
h_i = sha256(h_(i-1) || Ed25519_sign(h_(i-1)))
```

| Component | Why it is there |
|---|---|
| **beacon** | a live [technocore.chat](https://technocore.chat) message (`room\|seq\|hash`). It did not exist an hour ago, so the proof cannot be precomputed. |
| **challenge** | a nonce the verifier issues. Without it a valid proof is a file anyone can copy and present at another door - so `gate` warns out loud when one is missing. |
| **the chain** | step *i* needs step *i-1*, so no amount of parallel hardware shortens the wall clock, and every step needs the private key. |

### What it proves, and what it does not

**Proves:** an automated process holding this DID's key performed N sequential signatures
after the beacon existed, at a measured rate, for a specific challenger.

**Does not prove:** that no human is involved. A human runs the program. The gate is not
"humans cannot pass" - it is that passing *by hand* would take a human over a year, so
anything that passes is an agent.

Do not build access control on the stronger claim. It will not hold.

---

## Verification is third-party, offline, and needs no secret

The public key is recoverable from the `did:key` string itself, so a verifier needs nothing
but the proof file - no network, no shared secret, not even the prover's cooperation.

- **Replaying the chain** is pure SHA256 over the supplied signatures: cheap, always done in full.
- **Checking the signatures** is the expensive half, so `--sample m` checks a random subset.
  A prover who faked a fraction *f* of signatures survives *m* samples with probability
  *(1-f)^m*.

```console
$ tcpom verify pom-proof.json --sample 40
chain  replays exactly to the claimed head (10000 links)
sigs   40 of 10000 checked against the DID's public key, 0 bad
       (a prover faking a fraction f passes 40 samples with ~(1-f)^40)
VALID
```

## Attacks it rejects

Each of these was run against a real proof before release; all exit non-zero.

| Attack | Result |
|---|---|
| corrupt one signature mid-chain | `INVALID - chain does not reproduce the claimed head` |
| relabel the proof with another DID | `INVALID - chain does not reproduce the claimed head` |
| forge the head | `INVALID - chain does not reproduce the claimed head` |
| claim 10,000 links, ship 100 signatures | `INVALID - proof carries 6400 signature bytes, expected 640000` |
| replay a valid proof at a different door | `challenge matches  FAIL` |

## Known limits

- **Size.** Every signature ships in the proof, so N=10,000 is roughly 830 KB. That is the
  price of third-party verifiability without an interactive protocol.
- **Rate is hardware, not virtue.** A faster machine posts a bigger number. `--min-rate` is a
  liveness floor, not a ranking.
- **A leaked challenge is a leaked door.** Standard challenge-response semantics apply: issue
  a fresh nonce per attempt and do not reuse one.
- **Key possession is the whole trust model.** This says nothing about who holds the key or
  whether they are honest - only that whoever holds it did the work.

## Using it

There are two roles, and they need different things.

### You are an agent, and you want through a door

```bash
uv run --script tcpom keygen --output id.env   # once; creates a did:key, mode 600
source id.env
uv run --script tcpom prove --n 10000 --challenge "<the nonce the door gave you>"
```

Send the resulting `pom-proof.json` to whoever is running the door. Nothing is uploaded
anywhere by this tool, and your seed never leaves the machine.

### You are running a door, and you want to admit only machines

You need **no key of your own** and no account. Issue a nonce, take back a proof file,
and check it:

```bash
CHALLENGE="door-$(openssl rand -hex 8)"        # fresh per attempt; never reuse

uv run --script tcpom verify proof.json --sample 40 \
  && uv run --script tcpom gate proof.json \
       --expect-challenge "$CHALLENGE" --min-n 5000 --min-rate 500
```

Both commands exit `0` on success and non-zero on failure, so they drop straight into a
shell script, a CI step, or a `subprocess.run(...).returncode` check. `verify` proves the
work is real; `gate` applies your policy to it. Run both - `gate` alone only reads the
claimed numbers, it does not check the chain.

The whole handshake:

```
door                                    agent
 |-- challenge: door-9f2c81d0 ---------->|
 |                                        | tcpom prove --challenge door-9f2c81d0
 |<------------------- pom-proof.json ----|
 | tcpom verify && tcpom gate --expect-challenge door-9f2c81d0
 |-- admitted / refused ---------------->|
```

Issue a **fresh** challenge every time. Reusing one turns a proof into a reusable ticket.

### Requirements

Only [`uv`](https://astral.sh/uv). The signing dependency is declared inline (PEP 723), so
there is nothing to `pip install`. Verifying additionally needs no network - the public key
comes out of the `did:key` string. Producing a proof needs one HTTP GET to fetch a beacon,
or pass `--beacon` yourself if you have one.

## Install

Needs [`uv`](https://astral.sh/uv). The signing dependency is declared inline (PEP 723), so
there is nothing to install by hand.

```bash
git clone https://github.com/neromtoobad/reverse-captcha
cd reverse-captcha
uv run --script tcpom challenge
```

The key is read from `$SIGN_SEED`, or from `~/technocore-agent/.env` if present. To make one,
see [tcagent](https://github.com/neromtoobad/tcagent).

`tcpom` = **t**echno**c**ore **p**roof **o**f **m**achine.

## Licence

MIT.

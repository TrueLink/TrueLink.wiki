# TrueLink Key Exchange, Version 3.0 BETA

## Participants: Alice, Bob, Mallory

1. Alice and Bob agree to set up a channel, Alice opts to "generate codes", Bob to "enter codes"
2. Alice generates ECDH secret parameter `sA`, computes public parameter `qA` (as per Curve25519)
3. Alice generates `seed` and computes `aesKey1 = KDF(seed, 1)`, `channelId1 = KDF(seed, 2)`  
Let the `AB` channelId be bytes `0..2` of `channelId1`, `BA` - bytes `3..5` correspondingly.
4. Alice starts listening to the messages at `BA` channel.
5. Alice sends `InvitePackage = {seed}` to Bob over Insecure out-of-band channel ("Email")
6. Bob accepts `InvitePackage`, repeats step `3`, starts listening to messages at `AB` channel.
7. Alice sends `SetupPackage = AES({H(qA)}, aesKey1)` to the `AB` channel, committing to the `qA` value.
8. Bob accepts `SetupPackage`, decrypts it with `aesKey1`, verifies DH parameters (if variable)
9. Bob generates secret parameter `sB`, computes public parameter `qB`
10. Bob sends `AES(qB, aesKey1)` to channel `BA`, Alice receives and decrypts it
11. Alice sends `AES(qA, aesKey1)` to channel `AB`, Bob receives, decrypts it and verifies that `H(qA) = H_qA` from step 7
12. Alice and Bob compute shared secret `ECDHK` from `qA+sB` and `qB+sA` correspondingly.
13. Alice and Bob compute `key[i] = KDF(ECDHK, i)` where i = `3..6`
14. Alice and Bob destroy parameters `sA, qA, sB, qB, ECDHK`
15. Alice and Bob compute `validator = substring_of(HMAC({protocolVersion, seed}, key[3]))`.
16. Alice dictates `validator` to Bob, which enters it in the software. If the validators don't match, Bob's software shall reset the protocol state; and Bob shall communicate this to Alice. 

    16.1. To distinguish operator error from message forgery, we apply error-correction encoding both to `InvitePackage` and to `validator`  

    16.2. Substring length in step 15 and number of attempts allowed can vary.

17. Alice generates 512 bits of `rnd1` and sends `AES(rnd1, key[4])` over channel `AB` to Bob, Bob accepts and decrypts.
18. Alice and Bob compute `channelId2 = SHA256(key[5])` and `RCK = HMAC256(rnd1, key[6])`
19. When Bob believes the validators match, Alice and Bob exchange [OTS chains](Replay Attack Protection).
20. After OTS exchange has been completed, the [[TLEC]] is ready to use.

## Notes:
- KDF(x, i) can use different functions for different i
- All KDF must be irreversible

## Protocol is intentionally asymmetric so that
- More savvy user may guide the newbie one to enter codes
- Both codes may be transmitted via one-way channel (e.g. QR code->camera)
- if Bob's public key is available, then they may be simply sent there (using ECIES or similar scheme).

## Implementation details:
- For the ECDH, we use Curve25519 as described by djb
- `AES(X, key) = {IV, Encrypt_AES256_CBC({protocolVersion, stepNumber, X}, key, IV)`. After decryption, implementation must verify protocolVersion and stepNumber, and ignore the message if they don't match.
 - Should switch to AES_GCM probably
- `KDF(x, i) = SHA256({byte i, x})`
- protocolVersion is defined as `0x30`
- stepNumber is encoded as 1 byte

## Error handling:

If any internal assertions fail, implementation shall:
- prevent further network communication
- destroy protocol state
- alert the user with `Cryptographic error` without details.

## Assumptions:

### Attacker can: 
- Observe, alter, remove or inject any messages sent over "Network" and Insecure out-of-band channel ("Email")
- Observe Synchronous out-of-band channel ("Voice call")

### Attacker cannot:
- Intercept and forge voice call so that Bob and Alice will believe they're talking to each other while talking to Mallory
- Break AES and KDFi in reasonable time
- Compute base-G discrete logarithm in Zp* group in reasonable time
- Predict Alice or Bob RNG output
- Observe RAM of Alice or Bob's devices during the protocol steps

When the assumptions are met, protocol provides confidentiality of `RCK` and `key[i]`

## Attacks

- Spam Bob with `InvitePackage`s pretending to be Alice (Denial of Service)
- `aesKey1` is NOT confidential, therefore Mallory may spam Alice and Bob with innocent-looking packets until after Step 9, which may cause the protocol to abort, if the implementation cannot properly reject such a packet (Denial of Service).  

Both attacks can be mitigated by transmitting `InvitePackage` over reasonably secure channel (e.g. Bob scans `InvitePackage` as QR code from Alice's screen)

`TW-2015-75fa06d8-4fac-45ac-afa9-1456fa6920a4`
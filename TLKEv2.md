# TrueLink Key Exchange, Version 2

[DEPRECATED]: Superseded by [[TLKEv2.1]]

## Participants: Alice, Bob, Mallory

1. Alice and Bob agree to set up a channel, Alice opts to "generate codes", Bob to "enter codes"
2. Alice generates secret parameter `A`, computes public parameter `dhA = g^A` (as per Diffie-Hellman Key Exchange)
3. Alice generates `seed` and computes `aesKey1 = KDF(seed, 1)`, `channelId1 = KDF(seed, 2)`  
Let the `AB` channelId be bytes `0..2` of `channelId1`, `BA` - bytes `3..5` correspondingly.
4. Alice starts listening to the messages at `BA` channel.
5. Alice sends `InvitePackage = {seed}` to Bob over Insecure out-of-band channel ("Email")
6. Bob accepts `InvitePackage`, repeats step `3`, starts listening to messages at `AB` channel.
7. Alice sends `SetupPackage = AES({dhA, DHparams}, aesKey1)` to the `AB` channel
8. Bob accepts `SetupPackage`, decrypts it with `aesKey1`, verifies DH parameters (if variable)
9. Bob generates secret parameter `B`, computes public parameter `dhB = g^B`
10. Bob sends `AES(dhB, aesKey1)` to channel `BA`, Alice receives and decrypts it
11. Alice and Bob compute shared secret `DHK` from `p, g, A, B, dhA, dhB`
12. Alice and Bob compute `key[i] = KDF(DHK, i)` where i = `3..6`
13. Alice and Bob destroy parameters `A, B, DHK`
14. Alice and Bob compute `validator = substring_of(HMAC({protocolVersion, seed}, key[3]))`.
15. Alice dictates `validator` to Bob, which enters it in the software. If the validators don't match, Bob's software shall reset the protocol state; and Bob shall communicate this to alice. 

    15.1. To distinguish operator error from message forgery, we apply error-correction encoding both to `InvitePackage` and to `validator`  

    15.2. Substring length in step 14 and number of attempts allowed can vary.

16. Alice generates 512 bits of `rnd1` and sends `AES(rnd1, key[4])` over channel `AB` to Bob, Bob accepts and decrypts.
17. Alice and Bob compute `channelId2 = SHA256(key[5])` and `RCK = HMAC256(rnd1, key[6])`
18. When Bob believes the validators match, Alice and Bob exchange [OTS chains](Replay Attack Protection).
19. After OTS exchange has been completed, the [[TLEC]] is ready to use.

## Notes:
- DH parameters may be hardcoded or sent in Step 7 directly or as index in well-known table. Parameters must be verified when not hardcoded.
- KDF(x, i) can use different functions for different i
- All KDF must be irreversible

## Protocol is intentionally asymmetric so that
- More savvy user may guide the newbie one to enter codes
- Both codes may be transmitted via one-way channel (e.g. QR code->camera)
- if Bob's public key is available, then they may be simply sent there.

## Implementation details:
- `AES(X, key) = {IV, Encrypt_AES256_CBC({protocolVersion, stepNumber, X}, key, IV)`. After decryption, implementation must verify protocolVersion and stepNumber, and ignore the message if they don't match.
 - Should switch to AES_GCM probably
- `KDF(x, i) = SHA256({byte i, x})`
- protocolVersion is defined as `0x20`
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
- Compute base-g discrete logarithm in Zp* group in reasonable time
- Predict Alice or Bob RNG output
- Observe RAM of Alice or Bob's devices during the protocol steps

When the assumptions are met, protocol provides confidentiality of `RCK` and `key[i]`

## Attacks

- Spam Bob with `InvitePackage`s pretending to be Alice (Denial of Service)
- `aesKey1` is NOT confidential, therefore Mallory may spam Alice and Bob with innocent-looking packets until after Step 9, which may cause the protocol to abort, if the implementation cannot properly reject such a packet (Denial of Service).  
- Without hash commitment, Mallory can re-run an instance of the TLKE from Alice side offline, delaying release of dhB until the validation hashes match those obtained on Bob side.

Both attacks can be mitigated by transmitting `InvitePackage` over reasonably secure channel (e.g. Bob scans `InvitePackage` as QR code from Alice's screen)

`TW-2014-696da9ea-15cb-46af-839f-c386050b72fe`
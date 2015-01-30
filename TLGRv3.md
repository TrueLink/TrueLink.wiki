# TrueLink GRoup Chat Protocol, Version 3

## 1. General
### 1.1 Definitions

*1.1.1.* In this document, `participant` means a user, and `device` means a users' device, and a `chat` means a logical space where a group of participants can communicate.  
*1.1.2.* Each participant, for each chat has `CPK` (chat participant keypair), `ESK` (ephemeral symmetric key) and 2 channels `RC` and `TC` (receive and transmit). Participant is identified by `CPK`. Participant may change `CPK` as long as there exist a continuous chain of `Sign(CPKnew, CPKold)` signatures.  
*1.1.3.* Chat Snapshot means the state of the chat as believed by the snapshot creator by the time the snapshot was taken. It includes the list of participants and optional metadata. Snapshot MUST also reference pre-existing snapshots (where the Snapshot ID is defined as `HASH(canonical_snapshot_form)`), if they exist; and be signed by `CPK` of the originating user. Obviously, the originating user must be present in the participant list.

### 1.2 Participant Identification

*1.2.1.* Participant is identified by the ID (thumbprint) of the `CPK` ( Chat Participant Keypair)  
*1.2.2.* Messages are recognized by `AID` (abbreviated ID) of the `CPK`  
*1.2.3.* `AID` is defined as bytes `0..3` of `CPK`  
*1.2.4.* We assume `AID`s may easily collide, but `CPK`s do not.  


## 2. Protocol Description

### 2.1. Group Creation

Task: `A` creates a `TrueLink Group v3` with participants `A`, `B`, `C`, `D`.  
Precondition: `A` already has secure channels to `B`, `C`, `D`.  

*2.1.1.* `A` creates a `participant profile` (generates `RC`, `TC`, `CPK` and `ESK`), and a permanent `GroupID` using a secure RNG.  
*2.1.2.* `A` begins listening to messages on `RC`.  
*2.1.3.* `A` creates the Chat Snapshot that consists of the GroupID, one participant - itself, and metadata like the chat room name; and sends it to `B`, `C`, `D` over pre-existing channels.  
*2.1.4.* `A` creates the first OTS chain and publishes it to `TC` signed by `CPK`. Any subsequent [OTS chains](Replay Attack Protection) must reference some other OTC chain by this participant.  

### 2.2. Group Join

*2.2.1.* Upon receiving the Chat Snapshot, participant verifies the message, and then executes either `2.2. Group Join` or `2.3. Group Refresh` subprotocol, depending on whether he has already seen this chat room (as defined by `GroupId`).  
*2.2.2.* If the group is new, participant shall ask the User if it wants to join this chat room (or proceed automatically if set so); generate `participant profile`, include itself in the list of participants, add reference to previous Chat Snapshot and broadcast the message to `RC`s for each participant, encrypted with corresponding `CPK`s.   
*2.2.3.* Subscribe to `TC` for each participant, and begin fetching messages as they arrive.   
*2.2.4.* Generate and Publish at least one OTS chain as in 2.1.4.

Note that for a given snapshot, each participant may join zero or many times; this is intentional.

### 2.3. Group Refresh

*2.3.1.* If the group is already known, user shall compare the list of participants to the list that is known, and:  
*2.3.2.* Store received Snapshot, noting the source from which it was received;   
*2.3.2.* Determine which users shall be ultimately present in the combined participant list;  
*2.3.3.* For each participant in the new list: Compare the combined participant list with the list last received from that participant, and   
*2.3.3.1.* If there's any difference - send the combined list to `RC` for that participant, encrypted with its `CPK`, signed by our `CPK`.    
*2.3.4.* If the participants' `TC` has changed, subscribe to the new TC. Key revocation is handled separately.    

### 2.4. Message Send and Receive

*2.4.1.* Data messages have the form `{IV, AES({OTS[i], Message, AID}, ESK)}` and are sent to channel TC.  
*2.4.2.* Other Participants listen to the channel, decrypt the messages, extract `AID`, verify that the One-time Signature `OTS` can be traced to the particular `ID` and that the OTS has not been repeated.  
*2.4.3.* Unverifiable messages must be ignored.  
*2.4.4.* Repeated OTS means the message had been forged, participants` device has been stolen, cloned, or is running a non-compliant implementation. In either case, the participants' currently-active `CPK` and `ESK` should be considered compromised.  
*2.4.4.1.* Compliant implementation SHOULD then publish the Evidence message containing two messages with matching OTS, and begin the Group Refresh process excluding the misbehaving participant.  
*2.4.4.2.* That participant will implicitly be notified that one of its' devices misbehaved by receiving the Evidence message.  
*2.4.5.* It is allowed to display/process unverifiable messages in "debug" mode, however, that must not be available for the regular users to enable, as that trivially enables message forgery.

### 2.5. Key Rotation

*2.5.1.* Key rotation is equivalent to the Group Refresh, with the Chat Snapshot signed by new `CPK`. Key rotation can be initiated at will by any participant, since it does not affect other participants' state, unlike TLGRv1.  
*2.5.2.* Participants may combine key rotation with group membership changes at will. Participants should change `ESK` if the members leave the group.
*2.5.3.* If the `CPK` changes, new `CPK` must be published to old `TC` signed by old `CPK`.   
*2.5.4.* When participant changes the `ESK`, it should also publish the message(s) containing the last OTS chain positions that were allowed to use the old `ESK`. (`ESK rotate` messages)  
*2.5.5.* Participant shall continue listening to `RC` channel for old `CPK` as long as at there are other active participants which have not confirmed the `CPK` change by publishing the `CPK_Acknowledge` message to new `RC`.  
*2.5.6.* Upon receiving the message and attributing it to the user via OTS chain, participant shall check whether that chain was allowed to use `ESK` used at that point in time. This also means there's a slight possibility that user will see a message that will later be considered forged, if the duplicate OTS arrives, such a message is a particular case of `2.4.4.`.  
*2.5.7.* Participant should treat the messages signed by the new `ESK` before the arrival of the `ESK rotate` messages as valid, and may conservatively use that information as if the `ESK rotate` message pointed to the OTS point immediately before the first message with the new ESK.  

### 2.6. Snapshot Merge

*2.6.1.* Since Snapshots point to their older versions, they always form an ordered lattice. That lattice may be sparse, if the snapshots are received out-of-order. In this case, participant must request missing snapshots via `RequestSnapshot` message, and queue the snapshots that cannot be merged, until they could.  
*2.6.2.* When multiple snapshots arrive that don't reference each other, they should be merged as described in `CRDT algorithm`. In short, resulting snapshot shall include all users ever observed, except the users that were observed leaving.  
*2.6.3.* To prevent accidental reappearing the users who left the chat, it is mandatory to store the set of CPK IDs for all users ever observed in this chat.  

### 2.7. Rejoin

*2.7.1.* To simplify the merge algorithm, if the participant decides to leave and then join again, it must change both `CPK` and `ESK`, and clear its internal protocol state, otherwise it will not be accepted by the merge algorithm.     

### 2.8. Kick and Leave

*2.8.1.* Both Kick and Leave are accomplished by performing the Group Refresh, except that the leaving participant shall perform `ESK rotate` to all zeros.  
*2.8.2.* Leaving participant shall publish `ESK rotate` messages for all its OTS chains, but is not required to do so.

### 2.9 Versioning

*2.9.1.* Transition from TLGRv3 to any other protocol version is not supported.

### 2.10. Multiple device support

Here we need to distinguish participant (user owning a set of devices) and the device.

*2.10.1.* Multiple OTS.  
*2.10.1.1.* Each participant or device may have one or more OTS chains. In this version of the protocol, all participant devices must have no more than 2 `ESK` or `CPK` active at any time.  
*2.10.1.2.* Within each participant, each OTS is associated with the device UUID. This information is private.  
*2.10.1.3.* For any message to be sent via `TC`, including `CPK change`, we select one of the available OTS assigned to this device at random, and sign the message.  
*2.10.1.4.* To prevent disclosing the number of the devices and usage patterns, OTS can be reassigned (delegated) from one device to another; this happens out-of-band (via the synchronization mechanism). Delegation info should include new owning device ID, OTS itself and the OTS position.  
*2.10.1.5.* Additional chains are announced via the message `ht` signed by old OTS chain.  

*2.10.2.* Multiple GJP - Join  
*2.10.2.1.* Fist device executes regular procedure 2.2.  
*2.10.2.2.* Subsequent devices receive OTS chains and `CPK` from the first devices during synchronization, and don't execute procedure 2.2.  

*2.10.3.* Multiple GJP - Rekey  
*2.11.3.1.* `CPK change` may be performed by any device; however other devices must be eventually informed about that, or they will lost the ability to keep up with Group Refresh messages.  
*2.11.3.2.* `ESK change` is performed by each device separately, for each OTS chain it owns.  

### 2.11. Miscellaneous
*2.11.1.* `AID` collisions are resolved via looking up OTS in all matching participants.  
*2.11.2.* This protocol is idempotent. However, reordering and retrying failed messages is currently underspecified.  

`TW-2014-77745df0-2701-4af2-b2aa-3ef9a82319e6`
`TW-2015-4d2faf26-30c5-403c-9efb-d93cc968f84d`

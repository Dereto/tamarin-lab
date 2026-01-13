# Needham-Schroeder Authentication Exercise

In this exercise, you will model the **Needham-Schroeder authentication protocol**, a classic protocol that uses a trusted server to establish secure communication between two parties. This protocol has a well-known vulnerability that you will discover through formal analysis.

The file `exNeedhamSchroeder.spthy` provides you with a skeleton model.

## Protocol Description

The Needham-Schroeder protocol involves three parties:
- **Alice (A)**: Wants to authenticate and communicate with Bob
- **Bob (B)**: The party Alice wants to communicate with
- **Server (S)**: A trusted third party that helps establish a session key

The protocol uses **symmetric encryption** and assumes that Alice and Server share a long-term key `KAS`, and Bob and Server share a long-term key `KBS`.

**Protocol flow:**

1. **Alice → Server**: `A, B, NA` - Alice sends her identity, Bob's identity, and a fresh nonce to the server
2. **Server → Alice**: `{NA, B, KAB, {KAB, A}KBS}KAS` - Server generates a session key `KAB` and creates a ticket `{KAB, A}KBS` for Bob
3. **Alice → Bob**: `{KAB, A}KBS` - Alice forwards the ticket to Bob
4. **Bob → Alice**: `{NB}KAB` - Bob challenges Alice with a fresh nonce
5. **Alice → Bob**: `{f(NB)}KAB` - Alice responds by transforming the nonce with function `f`

At the end of this protocol, Bob should be authenticated to Alice, and Alice should be authenticated to Bob.

## Step 1: Setup Long-Term Keys

The model starts with a `LongTermKeyGen` rule that generates long-term keys between parties and the server. Verify that the rule is correct by loading the model in Tamarin.

## Step 2: Implement Alice_Init

Implement the rule `Alice_Init` where Alice:
- Accesses her long-term key with the server
- Generates a fresh nonce `~nA`
- Sends a tuple `<A, B, NA>` to the server
- Stores the nonce in a state fact `St_AliceRequest` for later verification
- Records that she initiated using the action fact `AliceRequested`

Uncomment the `AliceRequested` fact and check the `Executability` lemma.

## Step 3: Implement Server_Response

Implement the rule `Server_Response` where the server:
- Receives Alice's request `<A, B, NA>`
- Accesses both long-term keys `KAS` and `KBS`
- Generates a fresh session key `~kAB`
- Creates the ticket `{KAB, A}KBS` (encrypted with Bob's key)
- Sends the response `{NA, B, KAB, {KAB, A}KBS}KAS` to Alice

**Hint**: Use `senc(<~nA, $B, ~kAB, senc(<~kAB, $A>, ~kBS)>, ~kAS)`. Uncomment `ServerGeneratedSessionKey` and check the `Executability` lemma.

## Step 4: Implement Alice_Forward

Implement the rule `Alice_Forward` where Alice:
- Receives the server's response
- Decrypts it using her key `KAS` to extract the ticket
- Forwards the ticket `{KAB, A}KBS` to Bob
- Stores the session key `KAB` in `St_AliceSession` for later use
- Records that she forwarded the ticket using `AliceForwardedTicket` and `AliceEstablishSession`

You'll need to use a `let` statement to decrypt the server's message. Check the `Executability` lemma again.

## Step 5: Implement Bob_Challenge

Implement the rule `Bob_Challenge` where Bob:
- Receives the ticket from Alice
- Decrypts it using his key `KBS` to extract the session key `KAB` and Alice's identity
- Generates a fresh nonce `~nB`
- Sends the challenge `{NB}KAB` to Alice
- Stores the nonce and session key in `St_BobChallenge` for verification
- Records that he challenged Alice using `BobChallenged`

Check the `Executability` lemma again.

## Step 6: Implement Alice_Response

Implement the rule `Alice_Response` where Alice:
- Receives Bob's challenge `{NB}KAB`
- Decrypts it using the session key `KAB` (stored in `St_AliceSession`)
- Sends the response `{f(NB)}KAB` back to Bob (using function `f` to transform the nonce)
- Records that she responded using `AliceResponded`

Check the `Executability` lemma again.

## Step 7: Implement Bob_Verify

Implement the rule `Bob_Verify` where Bob:
- Receives Alice's response
- Decrypts it using the session key `KAB`
- Verifies that the response matches `f(NB)` (stored in `St_BobChallenge`)
- Records that he authenticated Alice using `BobAuthenticatedAlice` and `BobEstablishSession`

After implementing this rule, verify the `Executability` lemma. It should now prove successfully!

## Step 8: Analyze Authentication Properties

Uncomment the `Authentication` lemma and try to prove it:

> Whenever Bob authenticates Alice, Alice must have initiated a request to the server.

Does it hold? What would you expect?

Uncomment the `SessionKeySecrecy` lemma and try to prove it:

> The adversary cannot learn the session key `KAB`.

## Step 9: Discover the Vulnerability

The Needham-Schroeder protocol has a well-known vulnerability discovered by Gavin Lowe. The vulnerability involves Bob not properly verifying that the ticket was intended for communication with him. An attacker can replay a ticket from a previous session to impersonate Alice.

Try to construct an attack scenario by:
- Adding rules that allow the adversary to leak old session keys and replay tickets
- Checking if the authentication properties still hold
- Looking at the counterexamples Tamarin provides when properties fail

The skeleton file includes commented hints for attack rules (`Leak_Old_SessionKey`, `Adversary_Replay_Ticket`, `Adversary_Response`) and additional lemmas that model the vulnerability.

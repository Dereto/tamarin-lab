# Mutual Authentication Exercise

In this exercise, you will extend the basic authentication protocol to achieve **mutual authentication**.
That is, both parties will authenticate each other, not just one party authenticating the other.

The file `exMutualAuth.spthy` provides you with a skeleton model.

## Protocol Description

We model a mutual authentication protocol where both Alice and Bob authenticate each other:

1. Alice generates a fresh challenge `~nA`, encrypts it with the shared key, and sends the encrypted challenge to Bob.
2. Bob receives Alice's encrypted challenge, decrypts it to obtain `~nA`, generates his own challenge `~nB`, and sends back an encrypted tuple containing both challenges (encrypted with the shared key).
3. Alice receives Bob's encrypted tuple, decrypts it to verify that it contains her challenge `~nA` and Bob's challenge `~nB`, and sends her encrypted response to Bob's challenge.
4. Bob receives Alice's encrypted response, decrypts it to verify that it matches his challenge `~nB`.

At the end of this protocol, both Alice and Bob should be authenticated to each other.

## Step 1

Implement the rule `Alice_Init` where Alice:
- Has access to the shared key with Bob
- Generates a fresh challenge `~nA`
- Encrypts the challenge with the shared key
- Sends the encrypted challenge to Bob
- Records that she initiated authentication using the action fact `AliceInitiated`

Uncomment the `AliceInitiated` fact and check the `Executability` lemma.

## Step 2

Implement the rule `Bob_Respond` where Bob:
- Receives Alice's encrypted challenge
- Decrypts it to obtain `~nA`
- Has access to the shared key with Alice
- Generates his own fresh challenge `~nB`
- Encrypts a tuple containing both challenges (`<~nA, ~nB>`) with the shared key
- Sends the encrypted tuple to Alice
- Records that he responded using the action fact `BobResponded`

You will need to use a `let` statement to decrypt Alice's challenge. Check the `Executability` lemma again.

## Step 3

Implement the rule `Alice_VerifyAndRespond` where Alice:
- Receives Bob's encrypted tuple
- Decrypts it to obtain both challenges
- Verifies that the decrypted tuple contains her challenge `~nA` (to authenticate Bob)
- Encrypts Bob's challenge `~nB` with the shared key as her response
- Sends the encrypted response to Bob
- Records that she authenticated Bob using the action fact `AliceAuthenticatedBob`

You will need to use a `let` statement to decrypt Bob's encrypted tuple. Check the `Executability` lemma again.

## Step 4

Implement the rule `Bob_Verify` where Bob:
- Receives Alice's encrypted response
- Decrypts the response to obtain the challenge
- Verifies that the decrypted challenge matches his challenge `~nB` (to authenticate Alice)
- Records that he authenticated Alice using the action fact `BobAuthenticatedAlice`

You will need to use a `let` statement to decrypt Alice's encrypted response. Verify the `Executability` lemma.

## Step 5

Uncomment the `MutualAuthentication` lemma and try to prove it. The lemma expresses:

> Whenever Bob authenticates Alice, Alice must have authenticated Bob (and vice versa).

## Step 6

Uncomment the `AuthenticationOrdering` lemma and try to prove it. The lemma expresses:

> When mutual authentication completes, the authentication events must occur in the correct order: Alice initiates, Bob responds, Alice authenticates Bob, Bob authenticates Alice.

## Step 7

Add a `Leak` rule that leaks a shared key to the adversary. Add a `ParticipantWasCompromised` fact to document the compromise.

Then write a `MutualAuthenticationWeakened` lemma expressing:

> Whenever Bob authenticates Alice, Alice must have authenticated Bob (and vice versa), or the shared key was compromised.

Try verifying this lemma.

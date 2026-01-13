# Basic Authentication Exercise

In this exercise, you will model a simple challenge-response authentication protocol in Tamarin.
The file `exAuth.spthy` provides you with a skeleton model.

## Protocol Description

We model a challenge-response authentication protocol:

1. A **verifier** (Bob) generates a fresh challenge (nonce) and sends it to a **prover** (Alice).
2. Alice receives the challenge and computes a response using a shared secret key.
3. Alice sends the response back to Bob.
4. Bob verifies the response using the shared secret key.

This protocol allows Bob to authenticate Alice (verify that Alice knows the shared secret).

## Step 1

Fill the rule `Verifier_Challenge` so that verifier `$B`:
- Generates a fresh challenge (nonce) `~n`
- Sends the challenge to prover `$A`
- Records that a challenge was sent using the action fact `ChallengeSent`

Uncomment the `ChallengeSent` fact in the rule's label. Then verify the `Executability` lemma.

## Step 2

Fill the rule `Prover_Response` so that prover `$A`:
- Receives the challenge `~n` from verifier `$B`
- Computes a response by encrypting the challenge with the shared key `~k`
- Sends the response back to `$B`
- Records that a response was sent using the action fact `ResponseSent`

Uncomment the `ResponseSent` fact and check the `Executability` lemma again.

## Step 3

Fill the rule `Verifier_Verify` so that verifier `$B`:
- Receives the response from prover `$A`
- Verifies the response by decrypting it and checking that it matches the original challenge
- Records that authentication was successful using the action fact `Authenticated`

You will need to use a `let` statement to decrypt the response. Verify the `Executability` lemma again.

## Step 4

Uncomment the `Authentication` lemma and try to prove it. The lemma expresses:

> Whenever verifier `$B` authenticates prover `$A`, there must have been a point in time when `$A` sent a response to `$B`'s challenge.

Does it hold?

## Step 5

Add a rule `Leak` that leaks a previously established shared key to the adversary.

Verify the `Authentication` lemma again. Given that the shared key leaked, the adversary should now be able to impersonate Alice.

## Step 6

Add a `ParticipantWasCompromised(p)` fact to the `Leak` rule. Then write an `AuthenticationWeakened` lemma expressing:

> Whenever verifier `$B` authenticates prover `$A`, there must have been a point in time when `$A` sent a response to `$B`'s challenge, or the shared key between `$A` and `$B` was compromised.

Try verifying this lemma. Should you see an error involving "guardedness," be more explicit about your parentheses or read the [full documentation on guardedness](https://tamarin-prover.github.io/manual/master/book/007_property-specification.html#guardedness).

# Tamarin Basics Exercise

In this exercise, you will familiarize yourself with the adversary in Tamarin and basic Tamarin syntax.
The file `exBasics.spthy` provides you with a skeleton model.

The model imports the `symmetric-encryption` message theory, which defines `senc/2` and `sdec/2` with the equation `sdec(senc(m, k), k) = m`.

In the top-level folder, you will find a `cheatsheet.md` file that serves as a quick reference for Tamarin syntax.

## Step 1

Fill the rule `SendMsg` so that participant `$A` sends message `~msg` symmetrically encrypted under their previously generated key.

Uncomment the `MessageWasSentBy` fact in the rule's label. Then verify the `Secrecy` lemma. Does it hold?

## Step 2

Add a rule `Leak` that leaks a previously generated key to the adversary.

Verify the `Secrecy` lemma again. Given that the participant's key leaked, the adversary should now be able to learn the previously sent message.

## Step 3

Add a `ParticipantWasCompromised(p)` fact to the `Leak` rule. Then write a `SecrecyWeakened` lemma expressing:

> Whenever participant `p` sends message `m`, there exists no point in time at which the adversary can learn `m` or there exists a point in time at which `p`'s key leaked.

Try verifying this lemma. Should you see an error involving "guardedness," be more explicit about your parentheses or read the [full documentation on guardedness](https://tamarin-prover.github.io/manual/master/book/007_property-specification.html#guardedness).

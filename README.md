<!-- regenerate: off (set to off if you edit this file) -->

# OAuth Actor-Signed Hop Proofs

This is the working area for the individual Internet-Draft, "OAuth Actor-Signed Hop Proofs".

Companion profile for actor-signed evidence.  The actor added at each hop signs a proof of its own participation and the target binding it authorizes (audience and resources, extensible to scopes), submitted with the token request via the `actor_proof` parameter and carried in the token's `actor_proofs` array.  Because the signature belongs to the actor rather than any issuer, a compromised authorization server cannot fabricate actor participation at proof-covered hops, and recipients verify that evidence directly.  Composes with receipts through sibling references for outer-token instance binding.

* [Editor's Copy](https://mcguinness.github.io/draft-mcguinness-oauth-actor-proofs/#go.draft-mcguinness-oauth-actor-proofs.html)
* [Datatracker Page](https://datatracker.ietf.org/doc/draft-mcguinness-oauth-actor-proofs)
* [Individual Draft](https://datatracker.ietf.org/doc/html/draft-mcguinness-oauth-actor-proofs)
* [Compare Editor's Copy to Individual Draft](https://mcguinness.github.io/draft-mcguinness-oauth-actor-proofs/#go.draft-mcguinness-oauth-actor-proofs.diff)

It builds on the [OAuth Actor Profile for Delegation](https://github.com/mcguinness/draft-mcguinness-oauth-actor-profile), which the OAuth Working Group has adopted.  This draft's history was moved here from that repository.

## Contributing

See the
[guidelines for contributions](https://github.com/mcguinness/draft-mcguinness-oauth-actor-proofs/blob/main/CONTRIBUTING.md).

The contributing file also has tips on how to make contributions, if you
don't already know how to do that.

## Command Line Usage

Formatted text and HTML versions of the draft can be built using `make`.

```sh
$ make
```

Command line usage requires that you have the necessary software installed.  See
[the instructions](https://github.com/martinthomson/i-d-template/blob/main/doc/SETUP.md).

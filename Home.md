# Welcome to the identity-trust wiki!

## FAQ

### Can I serve multiple connectors with one CredentialService ("wallet")?

Yes, this is possible. While the IATP specification doesn't explicitly state anything about that, it is a key aspect of a _decentralized_ infrastructure.
This could be particularly useful when companies operate multiple connectors, but want to limit the exposure of a Credential Service to the internet.
In that scenario, a single CredentialService would simply serve multiple holders (=connectors). It should be noted, that every connector is still identified through its own participant-ID.
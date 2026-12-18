# Consuming provenance and verification summaries

Start with an authenticated in-toto statement whose subject digest matches the
artifact being evaluated. Select the expected provenance predicate version
according to your policy, then parse it with the corresponding `Provenance` class.

For a v1 provenance statement, compare the parsed fields against independently
configured expectations:

- `runDetails->builder->id` identifies the declared builder. Establish trust in
  that builder through the authenticated signing identity and verification policy.
- `buildDefinition->buildType` determines how to interpret the external parameters.
- `buildDefinition->externalParameters` contains the parameters supplied to the
  build. Check the source repository and requested revision when the build type
  defines these fields.
- `buildDefinition->resolvedDependencies` describes resolved build inputs. Check
  the digests of the inputs required by the policy.

Provenance describes how the artifact was built. A Verification Summary
Attestation records the result of applying a verification policy. For a summary,
also authenticate the verifier identity and check the subject, policy and result
against the intended use. See the [VSA example](../README.md#verification-summary-vsa).

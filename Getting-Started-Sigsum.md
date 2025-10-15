Getting started - Sigsum engine
-------------------------------

This document illustrates the steps to create a boot bundle, and the bootloader
configuration, assuming that Sigsum is being used as transparency engine.

The following steps are required to prepare a boot bundle:

1. sign of the claims (i.e. statement) for the given bundle of artifacts
2. submit of the signed statement to the transparency log
3. creation of the boot bundle by attaching to the bundle of artifacts,
   the signed statement and the transparency proof returned by the log.

The bundle verification and authorization implemented by `boot-transaparency`
library assumes that the booloader incorporates, or has access to:

* the list of trusted log, submit, cosigners public keys to verify the proof of logging
* the transparency witness policy
* the boot policy
* the list of trusted statement signer public keys to verify the statement signatures,
  if required by the boot policy.

The same material should be configured in the library also when it is used
by a user-space tool.

The document also illustrates how to:

* verify the transparency proof for the given statement, using a user-space
  tool.
* check if the submitted statement is matching, or not, a given boot-transparency
  policy using a user-space tool. Such a tool is useful to replicate the policy
  check performed by the bootloader (including quorum verification of the statement
  signatures).

Sign a statement
----------------

To sign and verify the claims (i.e. statement) for a given bundle of artifacts,
`boot-transparency` uses the same key format adopted by Sigsum (i.e. Ed25519 keypair
in OpenSSH format - [the-sigsum-key-tool](https://git.glasklar.is/sigsum/core/sigsum-go/-/blob/main/doc/tools.md#the-sigsum-key-tool)).

The signing keys can be generated following the Sigsum [getting started](https://www.sigsum.org/getting-started/) documentation.

Prior to the signing, the user can check the statement format using
the `bt-statement` `parse` command:

```
$ ./cmd/bt-statement/bt-statement parse --statement=./testdata/statement/statement.json
{
	"description": "Linux bundle",
	"version": "v1",
	"artifacts": [
		{
			"category": 1,
			"claims": {
				"file_name": "vmlinuz-6.14.0-29-generic",
				"hash": "8ba6bc3d9ccfe9c17ad7482d6c0160150c7d1da4b4a4f464744ce069291d6174ea9949574002f022e18585df04f57c192431794f36f40659930bd5c0b470eb59",
				"version": "v6.14.0-29-generic",
				"architecture": "x64",
				"tainted": false,
				"license": [
					"GPL-2"
				],
				"metadata": "CONFIG_STACKPROTECTOR_STRONG=y"
			}
		},
		{
			"category": 2,
			"claims": {
				"file_name": "initrd.img-6.14.0-29-generic",
				"hash": "9f5db8bc106c426a6654aa53ada75db307adb6dcb59291aa0a874898bc197b3dad8d2ebef985936bba94e9ae34b52a79e8f9045346cde2326baf4feba73ab66c",
				"architecture": "x64",
				"tainted": false
			}
		}
	]
}
```

The `bt-statement` `sign` command allows to append a new signature to a
given statement:

```
$ ./cmd/bt-statement/bt-statement sign \
--statement=./testdata/statement/statement.json \
--signed-statement=./testdata/statement/signed-statement.json
--private-key=./testdata/keys/dist1-key

$ ./cmd/bt-statement/bt-statement sign \
--statement=./testdate/statement/signed-statement.json \
--signed-statement=./testdata/statement/signed-statement.json \
--private-key=./testdata/keys/dist2-key
```

The signatures can be verified using:

```
$ ./cmd/bt-statement/bt-statement verify \
--signed-statement=./testdata/statement/signed-statement.json \
--public-key=./testdata/keys/dist1-key.pub
signature is valid

$ ./cmd/bt-statement/bt-statement verify \
--signed-statement=./testdata/statement/signed-statement.json \
--public-key=./testdata/keys/dist2-key.pub
signature is valid
```

Before proceeding and submitting the statement to the public log, it could be useful to
check if the signed statement is matching, or not, a given test policy. This check can
be done as illustrated in [Boot bundle policy verification](#boot-bundle-policy-verification).

Submit a statement
------------------

The submit of the signed statement to the transparency log can be performed
using `sigsum-submit`:

```
$ ./sigsum-submit -p ~/.config/sigsum/trust_policy -k ../sigsum-key/submit-key ./boot-transparency/testdata/statement/signed-statement.json
```

This command requires the presence of a submitter key and a trust policy for the
transparency log.

For further details on submitter key generation and trust policy configuration,
refer to [Sigsum - getting started](https://www.sigsum.org/getting-started/)
documentation.

Proof verification
------------------

Boot-transparency authorize the boot of a given bundle of artifacts,
only if both verification of the transparency proof and matching of the
claims against the boot policy are successful.

These two layers are independent and can be verified separately.
When Sigsum is used as transparency engine, the proof verification
in `boot-transparency` is the same one implemented by `sigsum-verify`.

This command can be used to ensure that the proof, that will be included in the
boot bundle, will pass the verification:

```
$ ./sigsum-verify -k ../sigsum-key/submit-key.pub -p ~/.config/sigsum/trust_policy ./boot-transparency/testdata/statement/signed-statement.json.proof < ./boot-transparency/testdata/statement/signed-statement.json

$ echo $?
0
```

In this example the `signed-statement.json.proof` contains the transparency proof
of logging returned by the log at submit time.

Refer to [Sigsum - Verify the proof of logging](https://www.sigsum.org/getting-started/)
for further details on Sigsum proof verification.

Boot policy verification
------------------------

The `bt-policy` tool allows to verify the matching of a given statement
with a given `boot-transparency` policy.

The tool can be used to verify the policy format via the `parse` command:

```
$ ./cmd/bt-policy/bt-policy parse --policy-file=./testdata/policy/policy.json
[
	{
		"artifacts": [
			{
				"category": 1,
				"requirements": {
					"min_version": "v6.14.0-29",
					"tainted": false,
					"architecture": "x64",
					"license": [
						"GPL"
					]
				}
			},
			{
				"category": 2,
				"requirements": {
					"architecture": "x64",
					"tainted": false
				}
			}
		],
		"signatures": {
			"signers": [
				{
					"name": "signatory I",
					"pub_key": "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIP5rbNcIOcwqBHzLOhJEfdKFHa+pIs10idfTm8c+HDnK"
				},
				{
					"name": "signatory II",
					"pub_key": "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIL0zV5fSWzzXa4R7Kpk6RAXkvWsJGpvkQ+9/xxpHC49J"
				}
			],
			"quorum": 2
		}
	}
]
```

The check of the matching of the logged statement with the policy can be performed as follow:

```
$ ./cmd/bt-policy/bt-policy check --policy-file=./testdata/policy/policy.json --signed-statement=./testdata/statement/signed-statement.json
signed statement is matching the policy
```

Create the boot bundle
-----------------------

Defining "how" the data should be stored within the boot bundle
is outside the scope of this document. Nevertheless, it is expected
that such bundle always includes:

* artifacts in their binary format, or more in general, in the format
  expected from the bootloader for their loading
  e.g. `vmlinuz-6.14.0-29-generic`, `initrd.img-6.14.0-29-generic`, ...

* `boot-transparency` proof bundle file (e.g. `bt-proof-bundle.json`).
  This file includes everything that is needed by the library to verify
  both the transparency layer and the matching between the logged
  claims and the policy requirements. Specifically, it includes:

     - the signed statement which has been submitted to the log
     - the inclusion proof of logging that has been returned by the log at submit time
     - the probe data that is required to fetch the inclusion proof for the log.
       Such probing data is optional and not required to perform the off-line
       inclusion proof verification. The probe data is required to fetch a fresh
       inclusion proof directly from the log.

The `boot-transparency` proof bundle can be created using the following command:

```
$ ./bt-proof-bundle create
Usage: ./bt-proof-bundle create [-h] [-e transparency-engine] [-i inclusion-proof-file] [-p probe-file] [-s signed-statement-file] [parameters ...]
 -e, --engine=transparency-engine
             Transparency engine (i.e. 1: Sigsum or 2: Tessera)
             (required)
 -h, --help  Show usage message and exit
 -i, --inclusion-proof=inclusion-proof-file
             Inclusion proof file (required)
 -p, --probe=probe-file
             Proof probe file, contains data to request the inclusion
             proof to the log (required)
 -s, --signed-statement=signed-statement-file
             Signed statement file (required)

$ ./cmd/bt-proof-bundle/bt-proof-bundle create \
--engine=1 \
--inclusion-proof=./testdata/sigsum/signed-statement.json.proof \
--probe=./testdata/sigsum/probe.json \
--signed-statement=./testdata/statement/signed-statement.json  > ./testdata/sigsum/bt-proof-bundle.json
```

The same tool can be used to parse a given proof bundle and thus verify its
consistency. This allows to verify the formatting of the proof bundle before
the publishing.

```
./bt-proof-bundle parse --bundle=./testdata/sigsum/bt-proof-bundle.json
```

Along with the proof bundle file, the bootloader, or any user-space tool
using the `boot-transparency` library, should have access to:

* the public keys required to verify the quorum on the artifact signatures
* the public keys required to verify signatures in the inclusion proof
  (i.e. log public key and submitter public key)
* the witness policy required to verify the quorum on the inclusion proof
  co-signers. The witness policy includes the trusted public keys to verify
  co-signatures on the tree head present in the inclusion proof.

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
$ ./cmd/bt-statement/bt-statement parse --statement=./example/statement.json
{
    "Description": "Linux bundle",
    "Version": "v1",
    "Artifacts": [
        { 
            "Category": 1,
            "Version": "v6.14.0-29-generic",
            "FileName": "vmlinuz-6.14.0-29-generic",
            "Hash": "8ba6bc3d9ccfe9c17ad7482d6c0160150c7d1da4b4a4f464744ce069291d6174ea9949574002f022e18585df04f57c192431794f36f40659930bd5c0b470eb59",
            "Architecture": "x64",
            "Tainted": false,
            "OpenSource": true,
            "BuildTimestamp": "2025-10-12T23:20:50.52Z",
            "BuildArgs": "build args example kernel",
            "SourceURLs": [
                "http://source-code-url-1.com",
                "http://source-code-url-2.com"
            ]
        },
        {
            "Category": 2,
            "Version": "",
            "FileName": "initrd.img-6.14.0-29-generic",
            "Hash": "9f5db8bc106c426a6654aa53ada75db307adb6dcb59291aa0a874898bc197b3dad8d2ebef985936bba94e9ae34b52a79e8f9045346cde2326baf4feba73ab66c",
            "Architecture": "x64",
            "Tainted": false,
            "OpenSource": true,
            "BuildTimestamp": "2025-10-12T23:20:50.52Z",
            "BuildArgs": "/usr/bin/dracut --kver 6.14.0-29-generic",
            "SourceURLs": [
                "http://source-code-url-1.com"
            ]
        }
    ],
    "Signatures": null
}
```

The `bt-statement` `sign` command allows to append a new signature to a
given statement:

```
$ ./cmd/bt-statement/bt-statement sign --statement=./example/statement.json --signed-statement=./example/signed-statement.json --private-key=./example/keys/key-1
$ ./cmd/bt-statement/bt-statement sign --statement=./example/signed-statement.json --signed-statement=./example/signed-statement.json --private-key=./example/keys/key-2
```

The validity of the signatures can be verified using:

```
$ ./cmd/bt-statement/bt-statement verify --signed-statement=./example/signed-statement.json --public-key=./example/keys/key-1.pub
signature is valid
$ ./cmd/bt-statement/bt-statement verify --signed-statement=./example/signed-statement.json --public-key=./example/keys/key-2.pub
signature is valid
```

It could be useful to check if the signed statement is matching, or not, a given
test policy. This check can be done before submitting the statement to the public
log, as illustrated in [Boot bundle policy verification](#boot-bundle-policy-verification).

Submit a statement
------------------

The submit of the signed statement to the transparency log can be performed
using `sigsum-submit`:

```
$ ./sigsum-submit -p ~/.config/sigsum/trust_policy -k ../sigsum-key/submit-key ./boot-transparency/example/signed-statement.json
```

This command requires the presence of a submitter key and a trust policy for the
transparency log.

For further details on submitter key generation and trust policy configuration,
refer to [Sigsum - getting started](https://www.sigsum.org/getting-started/)
documentation.

Create the boot bundle
-----------------------

Defining "how" the data should be stored within the boot bundle
is outside the scope of this document, nevertheless, it is expected
that such bundle always includes:

* artifacts in their binary format, or more in general, in the format
  expected from the bootloader for their loading
  e.g. `vmlinuz-6.14.0-29-generic`, `initrd.img-6.14.0-29-generic`, ...

* signed statement in `JSON` format
  e.g. `signed-statement.json`

* transparency proof of logging that is returned by the log at submit time
  e.g. `signed-statement.json.proof`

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
$ ./sigsum-verify -k ../sigsum-key/submit-key.pub -p ~/.config/sigsum/trust_policy ./boot-transparency/example/signed-statement.json.proof < ./boot-transparency/example/signed-statement.json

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
$ ./cmd/bt-policy/bt-policy parse --policy-file=./example/policy.json 
{
	"ArtifactRules": [
		{
			"Category": 1,
			"MinVersion": "v6.16",
			"MaxVersion": "",
			"Architecture": "x64",
			"Tainted": false,
			"OpenSource": true,
			"MinBuildTimestap": "",
			"BuildArgs": "",
			"SourceURL": ""
		},
		{
			"Category": 2,
			"MinVersion": "",
			"MaxVersion": "",
			"Architecture": "x64",
			"Tainted": false,
			"OpenSource": true,
			"MinBuildTimestap": "",
			"BuildArgs": "/usr/bin/dracut --kver 6.14.0-29-generic",
			"SourceURL": ""
		}
	],
	"SigningQuorum": {
		"Signers": [
			{
				"Name": "Linux signatory A",
				"PubKey": "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIP5rbNcIOcwqBHzLOhJEfdKFHa+pIs10idfTm8c+HDnK"
			},
			{
				"Name": "Linux signatory B",
				"PubKey": "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIL0zV5fSWzzXa4R7Kpk6RAXkvWsJGpvkQ+9/xxpHC49J"
			}
		],
		"MinSignatures": 2
	}
}
```

The check of the matching of the logged statement with the policy can be performed as follow:

```
$ ./cmd/bt-policy/bt-policy check --policy-file=./example/policy.json --signed-statement=./example/signed-statement.json 
signed statement is matching the policy
```

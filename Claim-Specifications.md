The content of a bootloader transparency claims is defined following the
[Claimant Model Tutorial](https://transparency.dev/pdfs/claimant-model-tutorial.pdf).

The formal framework is applied to describe what is important to log,
based on the assumption that the bootloader will act as believer while taking
the booting decisions based on claimed information. Moreover, the data included
in the claims must be formalized to also ease the continuous analysis by external
monitors of the logs, as it is expected in a typical transparency ecosystem
[Certificate Transparency](https://www.rfc-editor.org/rfc/rfc6962.txt).

**boot-transparency Claimant Model - System BOOT-BUNDLE**

(Refers "only" to claims inherent in the signature over the boot binaries made by the OS vendor/developer)

**Claim**:    OS vendor or developer claim the boot binaries are described by their manifest.
              The manifests contain a representative set of properties of the artifacts
              including a cryptographic hash of the binaries.
              The boot bundle includes one, or more artifacts. The artifacts are divided
              by category, as for example: `LinuxKernel`, `Initrd`, `Dtb`, `UEFIBinary`.

**Statement**: signed manifest including the claims for the boot bundle.

**Claimant**: the entity releasing the boot bundle, or target binary (i.e. OS or UEFI binary
              vendor or developer).

**Believer**: the bootloader, or any user-space tool, interacting with the `boot-transparency`
          library to check transparency inclusion and validate matching between claims and requirements
          enforced by the boot policy. Based on such evaluations, the believers decide whether, or not,
          perform their **Action**.

**Action**:   the bootloader will decide whether, or not, authorize the boot the artifact bundle.
              The user-space tools will decide whether, or not, install the kernel/OS update.

**Verifier**: any entity that would check for any invalidation of the claims above, e.g.:
* OS vendors / developers ("has my identity been compromised?")
* other OS vendors
* AV/analysis companies/organisations with large security teams
* independent security researchers
* large organisations who already regularly look at software components for their fleet governments
* governments

**Arbiters**: there's no official body, but invalidated claims would affect
            reputation, possibly draw to further consequences not defined by
            this document.

**boot-transparency Claimant Model - System (BOOT-BUNDLE-LOG)**

(Refers "only" to claims made by the log operator(s), and is the basis for providing
discoverability into System BOOT-BUNDLE above)

**Claim**: log operator guaranteeing that:
* the signed manifest(s) are appended-only to the log via a globally consistent mechanism
* all binaries images correspond to the signed manifests stored in the log.

**Statement**: log checkpoint (e.g. signed tree head)

**Claimant**: log operator. Possible operators might be:
* OS vendors or developers
* system integrators
* members of relevant consortia

**Believer**: see **System BOOT-BUNDLE** **Believer** and **Verifier**

**Verifier**: any entity that would check for any invalidation of the claims above, e.g.:
* entities included in the **Claimant** list
* other log operators
* independent security researchers
* log verifiers from other Transparency ecosystems (e.g. CT, golang, etc.)

The next section illustrates an example for the **System BOOT-BUNDLE** Statement
in JSON format:

```json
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
    ],
    "signatures": [
        {
            "pub_key":"ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIP5rbNcIOcwqBHzLOhJEfdKFHa+pIs10idfTm8c+HDnK",
            "signature":"1ebda694a4517486b4681c4c61db944a13b67d98667771ab06e2f7b1d97def682feeeb356737c39b6aeb528c8a0a15844597c50ffc4337b6167fb8af3108f101"
        },
        {
            "pub_key":"ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIL0zV5fSWzzXa4R7Kpk6RAXkvWsJGpvkQ+9/xxpHC49J",
            "signature":"42de0420040e8d4e742004b0a99c43d8fb8d0b0c817bddb96e3ca26b390d874c8e665e0b0ee860a360f27f9d1a8f306c56923e55febb9e38a36e8a2481a1dd02"
        }
    ]
}
```

By signing and putting this statement data into the log, the **Claimant** is
making the following **Claims** on the boot bundle and its artifacts:

* `description` is a human-readable description of the entire bundle
* The artifacts that are loaded by the bootloader during the boot process corresponds
  to their `SHA-512` hashes.
* Depending by the artifact category UID (e.g `0x0001:LinuxKernel`, `0x0002:Initrd`, `0x0003:Dtb`,
  `0x0004:UEFIBinary`, `0x0005:WindowsBootmgr`, ...) the submitter can include multiple claims
  describing the artifact binary or share information on its building process.
  This would allow advanced gossiping to spot out any inconsistency between the
  output obtained by two, or more, independent builders that are applying the claimed
  building procedure to the same source code.

The following are common examples for properties associated, for example, to a given
`LinuxKernel` artifact:

* `version` is the version of the OS release / binary expressed using semantic
   versioning
* The binary `architecture` identifier using the vocabulary defined by the EFI specification
  (i.e. `IA32`, `x64`, `IA64`, `ARM`, `AA64`, ...).
* `license` indicates the artifact is the result of compilation of components
  under terms of a given license(s).
* The `tainted` flag indicates if the kernel is a [Tainted kernel](https://docs.kernel.org/admin-guide/tainted-kernels.html).
* `metadata` claim indicates that the kernel has been compiled with the "CONFIG_STACKPROTECTOR_STRONG=y"
  configuration option

The `Signature` array contains the list of `Ed25519` signatures in raw format
for the given bundle of artifacts.

The **System TARGET-BINARY** Statement corresponds to the Go types
documented in [boot-transparency/README](https://github.com/usbarmory/boot-transparency/README)

> **IMPORTANT**: while picturing the claimant model for the bootloader transparency
> use-case, it is safe to assume that in the majority of cases the **Claimant** and
> the **Log** operator could be the same entity. This simplified architecture reduces
> complexity around any potential partial availability of the logged artifacts, and
> as it is avoiding multiple potential lifecycle concerns it represent an incentive
> to operate the log.
> The drawback is that any "split-view" attack scenario becomes more relevant, as
> the probability of having the log key compromised at the same moment the firmware
> releasing key (i.e. submitter's key) is compromised is higher compared to the
> situation where the log and the submitter are two distinct entities.
> A feasible solution to mitigate this residual risk is represented by witnessing
> support, that in case of the off-line nature of `boot-transparency` verification
> became a requirement.

> **IMPORTANT**: the manifest signatures are not related to the log
> transparency signatures. These signatures are applied from the entities that
> release the target binary.
>
> Any check on the claimed data is operating at a different layer from the
> transparency verification (inclusion and consistency of the log).
> In general, it is not required that the claimant is the same entity which
> is submitting to the log.

> **IMPORTANT**: Every value associated with a claim key that is
> not supported by `boot-transparency` will be ignored.

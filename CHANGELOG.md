# v1.0.4 Release 2026-12-20

## What's Changed
### Maintenance
* build(deps): bump github.com/Azure/azure-sdk-for-go/sdk/azcore from 1.24.0 to 1.24.1: https://github.com/osscontainertools/docker-credential-acr/pull/86
* build(deps): bump github.com/docker/docker-credential-helpers from 0.9.13 to 0.9.14: https://github.com/osscontainertools/docker-credential-acr/pull/86
* build(deps): bump github.com/Azure/azure-sdk-for-go/sdk/internal from 1.13.0 to 1.13.1: https://github.com/osscontainertools/docker-credential-acr/pull/86
* build(deps): bump github.com/docker/cli from 29.10.1 to 29.10.2: https://github.com/osscontainertools/docker-credential-acr/pull/86
* build(deps): bump golang.org/x/crypto from 0.60.0 to 0.62.0: https://github.com/osscontainertools/docker-credential-acr/pull/90
* build(deps): bump golang.org/x/sys from 0.50.0 to 0.51.0: https://github.com/osscontainertools/docker-credential-acr/pull/90
* build(deps): bump github.com/klauspost/compress from 1.20.5 to 1.21.0: https://github.com/osscontainertools/docker-credential-acr/pull/89
* build(deps): bump step-security/harden-runner from 2.24.0 to 2.24.1: https://github.com/osscontainertools/docker-credential-acr/pull/91
* build(deps): bump golangci/golangci-lint-action from 9.3.0 to 10.0.0: https://github.com/osscontainertools/docker-credential-acr/pull/92


# v1.0.3 Release 2026-12-06

## What's Changed
### Bugfixes
* `FF_DOCKER_ACR_SKIP_MCR=false` `mcr.microsoft.com` and other non-ACR hosts fail with a plain error instead of credentials not found: https://github.com/osscontainertools/docker-credential-acr/pull/78

### Maintenance
* build(deps): bump github.com/docker/cli from 29.10.0 to 29.10.1: https://github.com/osscontainertools/docker-credential-acr/pull/79
* build(deps): bump github.com/golang-jwt/jwt/v5 from 5.3.1 to 5.4.0: https://github.com/osscontainertools/docker-credential-acr/pull/80
* build(deps): bump step-security/harden-runner from 2.23.0 to 2.24.0: https://github.com/osscontainertools/docker-credential-acr/pull/81
* build(deps): bump golang.org/x/crypto from 0.59.0 to 0.60.0: https://github.com/osscontainertools/docker-credential-acr/pull/82


# v1.0.2 Release 2026-11-22

## What's Changed
### Security
* go stdlib v1.27.3: CVE-2026-97054
* golang.org/x/crypto v0.58.0: GO-2026-5932

### Performance
* 🔗 `FF_DOCKER_ACR_SKIP_MCR=false` skip the token request for mcr.microsoft.com: by @8none1 in https://github.com/osscontainertools/docker-credential-acr/pull/72

### Maintenance
* build(deps): bump github.com/klauspost/compress from 1.20.3 to 1.20.5: https://github.com/osscontainertools/docker-credential-acr/pull/63 https://github.com/osscontainertools/docker-credential-acr/pull/75
* build(deps): bump golang.org/x/sync from 0.24.0 to 0.25.0: https://github.com/osscontainertools/docker-credential-acr/pull/64
* build(deps): bump golang.org/x/text from 0.43.0 to 0.44.0: https://github.com/osscontainertools/docker-credential-acr/pull/66
* build(deps): bump golang.org/x/sys from 0.49.0 to 0.50.0: https://github.com/osscontainertools/docker-credential-acr/pull/65
* build(deps): bump github.com/docker/docker-credential-helpers from 0.9.12 to 0.9.13: https://github.com/osscontainertools/docker-credential-acr/pull/67
* build(deps): bump golang.org/x/crypto from 0.58.0 to 0.59.0: https://github.com/osscontainertools/docker-credential-acr/pull/68
* build(deps): bump github.com/docker/cli from 29.9.3 to 29.10.0: https://github.com/osscontainertools/docker-credential-acr/pull/71
* build(deps): bump actions/setup-go from 7.0.0 to 7.1.0: https://github.com/osscontainertools/docker-credential-acr/pull/70
* build(deps): bump golang.org/x/net from 0.62.0 to 0.63.0: https://github.com/osscontainertools/docker-credential-acr/pull/73
* build(deps): bump step-security/harden-runner from 2.22.4 to 2.23.0: https://github.com/osscontainertools/docker-credential-acr/pull/74
* build(deps): bump go toolchain from 1.27.3 to 1.27.4: https://github.com/osscontainertools/docker-credential-acr/pull/76

### Fork Related
* lock workflow actions in actions.lock: https://github.com/osscontainertools/docker-credential-acr/pull/69


# v1.0.1 Release 2026-11-08

## What's Changed
### Security
* golang.org/x/net v0.61.0: CVE-2026-78661 CVE-2026-97045
* 🔗 stricter acr host check: by @8none1 in https://github.com/osscontainertools/docker-credential-acr/pull/56

### Maintenance
* build(deps): bump golang.org/x/net from 0.61.0 to 0.62.0: https://github.com/osscontainertools/docker-credential-acr/pull/55
* build(deps): bump step-security/harden-runner from 2.22.2 to 2.22.4: https://github.com/osscontainertools/docker-credential-acr/pull/54 https://github.com/osscontainertools/docker-credential-acr/pull/60
* build(deps): bump github.com/Azure/azure-sdk-for-go/sdk/azcore from 1.23.3 to 1.24.0: https://github.com/osscontainertools/docker-credential-acr/pull/57
* build(deps): bump github.com/docker/cli from 29.9.2 to 29.9.3: https://github.com/osscontainertools/docker-credential-acr/pull/59
* build(deps): bump github.com/spf13/pflag from 1.0.10 to 1.1.0: https://github.com/osscontainertools/docker-credential-acr/pull/61

### Fork Related
* lower the go directive to 1.26.0: https://github.com/osscontainertools/docker-credential-acr/pull/58


# v1.0.0 Release 2026-10-25

## Update Notice
In this Release we activated this feature-flag:
* [FF_DOCKER_ACR_AZIDENTITY](https://github.com/osscontainertools/docker-credential-acr#flag-ff_docker_acr_azidentity)

`FF_DOCKER_ACR_AZIDENTITY` acquires the token through azidentity instead of go-autorest, which Microsoft retired. The credential sources are the same, environment variables, workload identity and managed identity, so no migration is needed.

You can roll-back this change by overriding it in the environment ie.
```yaml
job:
  variables:
    FF_DOCKER_ACR_AZIDENTITY: "0"
```
Please also notify us by [filing a new issue](https://github.com/osscontainertools/docker-credential-acr/issues/new/choose).

We further removed this feature-flag:
* `FF_DOCKER_ACR_REGISTRY_SCOPED_TOKEN`

The access token is now always requested for the registry instead of Azure Resource Manager, so a token that reaches the wrong host is useless outside ACR. The flag has no effect and can be removed.

## What's Changed
### Security
* go stdlib v1.26.9: CVE-2026-111943 (eMudhra)

### Usability
* graduate feature flags for v1.0.0 release: https://github.com/osscontainertools/docker-credential-acr/pull/42

### Maintenance
* build(deps): bump goreleaser/goreleaser-action from 7.2.3 to 7.3.0: https://github.com/osscontainertools/docker-credential-acr/pull/40
* build(deps): bump github.com/docker/cli from 29.8.2 to 29.9.2: https://github.com/osscontainertools/docker-credential-acr/pull/39 https://github.com/osscontainertools/docker-credential-acr/pull/43 https://github.com/osscontainertools/docker-credential-acr/pull/46
* build(deps): bump go from 1.26.9 to 1.27.3: https://github.com/osscontainertools/docker-credential-acr/pull/13 https://github.com/osscontainertools/docker-credential-acr/pull/47
* build(deps): bump github.com/docker/docker-credential-helpers from 0.9.9 to 0.9.12: https://github.com/osscontainertools/docker-credential-acr/pull/43 https://github.com/osscontainertools/docker-credential-acr/pull/46
* build(deps): bump github.com/klauspost/compress from 1.20.1 to 1.20.3: https://github.com/osscontainertools/docker-credential-acr/pull/43
* build(deps): bump github.com/Azure/azure-sdk-for-go/sdk/azidentity from 1.14.1 to 1.15.0: https://github.com/osscontainertools/docker-credential-acr/pull/44
* build(deps): bump step-security/harden-runner from 2.22.1 to 2.22.2: https://github.com/osscontainertools/docker-credential-acr/pull/45
* build(deps): bump github.com/dimchansky/utfbom from 1.1.1 to 1.2.0: https://github.com/osscontainertools/docker-credential-acr/pull/49
* build(deps): bump the runner image from ubuntu-24.04 to ubuntu-26.04: https://github.com/osscontainertools/docker-credential-acr/pull/51
* build(deps): bump golang.org/x/vuln/cmd/govulncheck from 1.6.0 to 1.9.0: https://github.com/osscontainertools/docker-credential-acr/pull/50

### Fork Related
* stop dependabot from holding back updates with a cooldown: https://github.com/osscontainertools/docker-credential-acr/pull/48


# v0.9.2 Release 2026-10-11

## What's Changed
### Security
* go stdlib v1.26.8: CVE-2026-56866 CVE-2026-78659 CVE-2026-78660 CVE-2026-78663 CVE-2026-78669 CVE-2026-94439 CVE-2026-94440 CVE-2026-97031 CVE-2026-97032
* golang.org/x/net v0.58.0: CVE-2026-78659 CVE-2026-78660 CVE-2026-78663 CVE-2026-78669 CVE-2026-97032
* golang.org/x/crypto v0.55.0: CVE-2026-56855 CVE-2026-78662

### Maintenance
* build(deps): bump github.com/Azure/azure-sdk-for-go/sdk/azcore from 1.23.1 to 1.23.3: https://github.com/osscontainertools/docker-credential-acr/pull/20 https://github.com/osscontainertools/docker-credential-acr/pull/22
* build(deps): bump step-security/harden-runner from 2.21.1 to 2.22.1: https://github.com/osscontainertools/docker-credential-acr/pull/21 https://github.com/osscontainertools/docker-credential-acr/pull/23
* build(deps): bump go from 1.26.8 to 1.26.9: https://github.com/osscontainertools/docker-credential-acr/pull/24
* build(deps): bump golang.org/x/sync from 0.22.0 to 0.24.0: https://github.com/osscontainertools/docker-credential-acr/pull/27
* build(deps): bump github.com/docker/cli from 29.7.2 to 29.8.2: https://github.com/osscontainertools/docker-credential-acr/pull/28
* build(deps): bump github.com/klauspost/compress from 1.19.2 to 1.20.1: https://github.com/osscontainertools/docker-credential-acr/pull/29
* build(deps): bump golang.org/x/net from 0.58.0 to 0.61.0: https://github.com/osscontainertools/docker-credential-acr/pull/35 https://github.com/osscontainertools/docker-credential-acr/pull/37
* build(deps): bump github.com/sirupsen/logrus from 1.9.4 to 1.10.2: https://github.com/osscontainertools/docker-credential-acr/pull/34
* build(deps): bump github.com/AzureAD/microsoft-authentication-library-for-go from 1.8.0 to 1.10.1: https://github.com/osscontainertools/docker-credential-acr/pull/36
* build(deps): bump golang.org/x/sys from 0.47.0 to 0.49.0: https://github.com/osscontainertools/docker-credential-acr/pull/30

### Fork Related
* let dependabot bump indirect dependencies: https://github.com/osscontainertools/docker-credential-acr/pull/26
* lower the go directive to 1.26.0 and pin the toolchain to go 1.26.9: https://github.com/osscontainertools/docker-credential-acr/pull/32


# v0.9.1 Release 2026-09-19

## What's Changed
### Usability
* release binaries for riscv64, ppc64le, s390x and 32 bit arm: https://github.com/osscontainertools/docker-credential-acr/pull/15

### Maintenance
* build(deps): bump step-security/harden-runner from 2.21.0 to 2.21.1: https://github.com/osscontainertools/docker-credential-acr/pull/16
* build(deps): bump github.com/google/go-containerregistry from 0.22.0 to 0.22.1: https://github.com/osscontainertools/docker-credential-acr/pull/17
* build(deps): bump go from 1.26.7 to 1.26.8: https://github.com/osscontainertools/docker-credential-acr/pull/18


# v0.9.0 Release 2026-08-31
## Update Notice
In this Release we activated these feature-flags:
* [FF_DOCKER_ACR_REGISTRY_SCOPED_TOKEN](https://github.com/osscontainertools/docker-credential-acr#flag-ff_docker_acr_registry_scoped_token)

> ⚠️ `AZURE_AD_RESOURCE` no longer has any effect while this flag is on. It only ever widened the audience, which is the opposite of what the flag is for.

`FF_DOCKER_ACR_REGISTRY_SCOPED_TOKEN` asks AAD for a token scoped to `https://containerregistry.azure.net` instead of `https://management.azure.com/`. The token is handed to whatever host came out of the image reference, as a `Bearer` header and as an `access_token` form field, so until now a host that got the token by mistake held one good for the whole subscription. It is now good for ACR and nothing else. No migration needed, the service principal or managed identity needs no extra role, the exchange the helper performs is the same one.

You can roll-back this change by overriding it in the environment ie.
```yaml
job:
  variables:
    FF_DOCKER_ACR_REGISTRY_SCOPED_TOKEN: "0"
```
Please also notify us by [filing a new issue](https://github.com/osscontainertools/docker-credential-acr/issues/new).

## What's Changed
### Security
* `FF_DOCKER_ACR_REGISTRY_SCOPED_TOKEN=true` an ARM scoped token good for the whole subscription is handed to a host that came out of an image reference: https://github.com/osscontainertools/docker-credential-acr/pull/12
* go stdlib v1.26.5: CVE-2026-33818 CVE-2026-46600 CVE-2026-56853 CVE-2026-56858 CVE-2026-56859 CVE-2026-56860 CVE-2026-56862
* golang.org/x/crypto v0.54.0: CVE-2026-56854

### Maintenance
* build(deps): bump step-security/harden-runner from 2.20.0 to 2.21.0: https://github.com/osscontainertools/docker-credential-acr/pull/5 https://github.com/osscontainertools/docker-credential-acr/pull/8
* build(deps): bump github.com/google/go-containerregistry from 0.21.9 to 0.22.0: https://github.com/osscontainertools/docker-credential-acr/pull/10
* build(deps): bump go from 1.26.5 to 1.26.7: https://github.com/osscontainertools/docker-credential-acr/pull/9
* build(deps): bump github.com/docker/docker-credential-helpers from 0.9.8 to 0.9.9: https://github.com/osscontainertools/docker-credential-acr/pull/11

### Fork Related
* add a dependabot config: https://github.com/osscontainertools/docker-credential-acr/pull/4
* add a funding config: https://github.com/osscontainertools/docker-credential-acr/pull/6
* the nightly vulnerability scan swallows its exit code: https://github.com/osscontainertools/docker-credential-acr/pull/7

### Refactorings
* `FF_DOCKER_ACR_AZIDENTITY=false` acquire the token and exchange it through azidentity and azcontainerregistry instead of the retired go-autorest stack: https://github.com/osscontainertools/docker-credential-acr/pull/1


# v0.8.0 Release 2026-08-13

## Community Update
Many thanks to @chrismellard for maintaining [`docker-credential-acr-env`](https://github.com/chrismellard/docker-credential-acr-env) over all those years. We are happy to continue his work and will honour his contributions. This helper is used inside our [kaniko](https://github.com/osscontainertools/kaniko) executor image, and we promise to maintain it to the same standard.

## What's Changed
### Security
* the ACR host pattern was unanchored, so any hostname that contained `azurecr.io` was treated as ACR and handed an Azure access token: https://github.com/osscontainertools/docker-credential-acr/commit/5ce8219311b6db99855036fbf27bedd35f38d250
* golang.org/x/crypto v0.0.0-20220722155217-630584e8d5aa: CVE-2023-48795 CVE-2024-45337 CVE-2025-22869 CVE-2025-47913 CVE-2025-47914 CVE-2025-58181 CVE-2026-39827 CVE-2026-39828 CVE-2026-39829 CVE-2026-39830 CVE-2026-39831 CVE-2026-39832 CVE-2026-39833 CVE-2026-39834 CVE-2026-39835 CVE-2026-42508 CVE-2026-46595 CVE-2026-46597 CVE-2026-46598
* golang.org/x/text v0.3.6: CVE-2021-38561 CVE-2022-32149 CVE-2026-56852
* golang.org/x/sys v0.0.0-20220325203850-36772127a21f: CVE-2022-29526 CVE-2026-39824
* github.com/golang-jwt/jwt/v4 v4.2.0: CVE-2024-51744 CVE-2025-30204
* the toolchain is pinned to go1.26.5, so released binaries carry a current standard library

### Usability
* Add `--version`: https://github.com/osscontainertools/docker-credential-acr/commit/93ea027980dd6b785b6217dae866a09c9a99bdc5

### Maintenance
* bump go from 1.18 to 1.26
* bump github.com/Azure/azure-sdk-for-go from v46.4.0 to v68.0.0
* bump github.com/Azure/go-autorest/autorest from v0.11.28 to v0.11.30
* bump github.com/Azure/go-autorest/autorest/adal from v0.9.21 to v0.9.24
* bump github.com/Azure/go-autorest/autorest/azure/auth from v0.5.11 to v0.5.13
* bump github.com/docker/docker-credential-helpers from v0.6.3 to v0.9.8
* bump github.com/golang-jwt/jwt/v4 from v4.2.0 to v4.5.2
* bump github.com/spf13/cobra from v1.2.0 to v1.10.2
* bump github.com/google/go-containerregistry to v0.21.9: https://github.com/osscontainertools/docker-credential-acr/pull/3

### Fork Related
* Rename the module and the binary to `docker-credential-acr`: https://github.com/osscontainertools/docker-credential-acr/commit/5164fb52536071cafb629a7487899291807ad46e
* Add integration tests against a live ACR, covering the federated and the managed identity route: https://github.com/osscontainertools/docker-credential-acr/commit/5cf9c6fafd9265d7dd5b15379b3f04eaf1003b6d https://github.com/osscontainertools/docker-credential-acr/commit/dc685b2c672eedef7f7053fbd4e4443e6fc6a1ad
* Drop viper and the config file parsers it pulled in: https://github.com/osscontainertools/docker-credential-acr/commit/7f1ea5845809990e0af6ac06ccbbce57f7146224
* Vendor the dependencies: https://github.com/osscontainertools/docker-credential-acr/commit/ca08f865237ebf2764e6863bab0c35d4c5f7082d
* Harden the CI, add a nightly vulnerability scan, publish releases as drafts: https://github.com/osscontainertools/docker-credential-acr/commit/c2658c8e1c343423c8297a31b93fba5ff1f0d9d7 https://github.com/osscontainertools/docker-credential-acr/commit/a515e18141395948516b6b44e21df4bac20c332a
* Add a security policy: https://github.com/osscontainertools/docker-credential-acr/commit/37f465e7c17e225295616886499ec8dd4e1f8413
* Clean up the repo tooling: https://github.com/osscontainertools/docker-credential-acr/commit/40029769205903b13b6de20e6af1e1ed34b6a05f https://github.com/osscontainertools/docker-credential-acr/commit/f3bd06692ddc84f8c45759b0f4d67ed0040032ea

### Refactorings
* adal: NewServicePrincipalTokenFromFederatedToken is deprecated: https://github.com/osscontainertools/docker-credential-acr/commit/698a07d4ad4309f7b16af88a148eef05435ecbfd
* Linter pass: https://github.com/osscontainertools/docker-credential-acr/commit/236ca560acc5e0d24376c35477fd18aa8fe07cc1

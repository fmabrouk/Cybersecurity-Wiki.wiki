# YubiKey — Hardware Authentication

## 1. Overview
A YubiKey is a hardware authenticator. Supported protocols vary by model: Security Key series primarily supports FIDO, while YubiKey 5 series supports additional protocols. Check the exact model before purchase or deployment.

## 2. FIDO2 and WebAuthn
WebAuthn is the browser-facing authentication standard; CTAP enables communication with an external authenticator. FIDO2 uses asymmetric cryptography and relying-party binding to resist phishing. U2F is the earlier FIDO standard.
```mermaid
sequenceDiagram
 participant U as User
 participant S as Service
 participant K as Security key
 S->>U: Authentication challenge
 U->>K: Request signature
 K->>U: User presence or verification
 K-->>S: Signed assertion via client
 S->>S: Verify signature and challenge
```
The private key remains protected by the authenticator for hardware-bound credentials. Touch confirms presence; a PIN or supported biometric can provide user verification.

## 3. Protocols
| Protocol | Use |
|---|---|
| FIDO2/WebAuthn | Phishing-resistant web authentication |
| PIV | Certificate-based authentication |
| OpenPGP | Signing, encryption and authentication |
| OATH | Supported one-time password workflows |
| OTP | Legacy compatible authentication |

## 4. GitHub setup
In GitHub account settings, locate Password and authentication. Register a supported security key or passkey according to the desired sign-in workflow. Register a second key independently and test it before relying on the first. Store recovery codes securely offline or in a protected password manager.

## 5. SSH with FIDO2
On a compatible OpenSSH client and authenticator, generate a hardware-backed SSH key:
```bash
ssh-keygen -t ed25519-sk -C "github-security-key"
```
If unsupported, check whether `ecdsa-sk` is compatible. Add only the generated `.pub` file to GitHub SSH keys, then test:
```bash
ssh -T git@github.com
```
The local private-key file contains a key handle for a typical nonresident FIDO SSH key; it is not sufficient without the authenticator. Generate and register a separate SSH key with the backup authenticator. SSH authentication and web login registration are separate.

## 6. PIN and recovery
FIDO2 PINs are local to the authenticator. Different applications such as PIV and OpenPGP have separate PIN mechanisms. Keep PINs in a protected password manager if needed. Avoid repeated guesses: retry limits can block access. A FIDO reset can erase FIDO credentials on the device; it is not a way to recover existing credentials.

| Incident | Response |
|---|---|
| Lost primary key | Use registered backup, revoke lost key |
| Forgotten PIN | Use backup or account recovery; review reset consequences |
| Both keys unavailable | Use service-specific recovery procedure |

## 7. Enterprise deployment
Inventory keys, define enrollment and identity verification, issue backup methods, enforce phishing-resistant authentication where supported, train users and document lost-key revocation and offboarding. Test break-glass access under controlled conditions.

## 8. Lab checklist
Register two keys on a test account, verify both, configure a hardware-backed SSH key, verify access, and simulate loss by using the backup. Do not remove your only working authentication method or reset a production key during a lab.

## 9. Interview questions
**Why is FIDO2 phishing-resistant?** Credentials are bound to the relying party, preventing ordinary credential replay on a different origin.

**Does touching the key prove identity?** Touch alone proves user presence, not biometric identity.

**Can a backup key recover the first key's private credentials?** No. Register independent credentials on each key before loss.

## References
- [Yubico documentation](https://docs.yubico.com/)
- [GitHub authentication documentation](https://docs.github.com/en/authentication)
- [FIDO Alliance](https://fidoalliance.org/)

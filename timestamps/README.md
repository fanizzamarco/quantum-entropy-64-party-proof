# Verify the posting time

GitHub recorded the PDF upload on 14 December 2026 at 07:29:03 UTC in [commit e367581](https://github.com/fanizzamarco/quantum-entropy-64-party-proof/commit/e3675812ba1ffcd377b25c31a8718ccca38469da). The file’s SHA-256 digest is `999fac58df62c871f0e284f359062b27283aa99a753b392fc23b040a914b540e`.

| Signed response | UTC on 14 December 2026 | What DigiCert timestamped |
| --- | --- | --- |
| `pdf.tsr` | 07:29:32 | The SHA-256 digest of the original PDF |
| `github-posting.tsr` | 07:29:54 | The SHA-256 digest of `github-posting.json`, which records the PDF digest, GitHub activity ID, event time and commit |

The first response proves that the PDF existed by 07:29:32 UTC. The posting time comes from GitHub’s repository activity record. The second response proves that the saved record existed by 07:29:54 UTC.

## Verify with OpenSSL

Run these commands from the repository root. The included DigiCert Trusted Root G4 was copied from the local trust store. Its SHA-256 certificate fingerprint is `552F7BDCF1A7AF9E6CE672017F4F12ABF77240C78E761AC203D1D9D20AC89988`. Compare it with [DigiCert’s published root certificates](https://knowledge.digicert.com/general-information/digicert-trusted-root-authority-certificates).

```sh
root=timestamps/DigiCert-Trusted-Root-G4.pem
openssl x509 -in "$root" -noout -fingerprint -sha256
openssl ts -verify -CAfile "$root" -in timestamps/pdf.tsr -data Quantum-entropy-64-party-proof.pdf
openssl ts -verify -CAfile "$root" -in timestamps/github-posting.tsr -data timestamps/github-posting.json
```

Each `ts -verify` command should print `Verification: OK`. To inspect the signed time and serial number for each response, or to check the original requests including their nonces, run the following commands.

```sh
for item in pdf github-posting; do
  openssl ts -reply -in "timestamps/$item.tsr" -text
  openssl ts -verify -CAfile "$root" -in "timestamps/$item.tsr" -queryfile "timestamps/$item.tsq"
done
```

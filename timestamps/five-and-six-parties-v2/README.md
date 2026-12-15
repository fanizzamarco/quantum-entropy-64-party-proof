# Verification of the corrected paper (paper-v2)

**The quantum entropy cone beyond strong sub-additivity**

Mario Berta, Marco Fanizza and Thomas C. Fraser

DigiCert signed the SHA-256 digests below using RFC 3161. Each timestamp establishes that the corresponding data existed by the indicated time.

| Data | Date and time (UTC) | Signed response |
| --- | --- | --- |
| Compiled paper | 2026-12-15 22:47:23 | [PDF](pdf.tsr) |
| Complete source and supplement archive | 2026-12-15 22:47:23 | [Archive](archive.tsr) |
| LaTeX manuscript inside the archive | 2026-12-15 22:47:24 | [Source](source.tsr) |

## Check the timestamps

Run the following commands from the repository root with OpenSSL 3 and `unzip`. The trusted root is the same DigiCert Trusted Root G4 used for the earlier 64-party example. Its SHA-256 certificate fingerprint is `552F7BDCF1A7AF9E6CE672017F4F12ABF77240C78E761AC203D1D9D20AC89988`. Check the fingerprint against [DigiCert’s published root certificates](https://knowledge.digicert.com/general-information/digicert-trusted-root-authority-certificates).

```sh
dir=timestamps/five-and-six-parties-v2
root=timestamps/DigiCert-Trusted-Root-G4.pem
archive=five-party-postselection-source.zip
openssl x509 -in "$root" -noout -fingerprint -sha256
openssl ts -verify -CAfile "$root" -in "$dir/pdf.tsr" -data five-party-postselection.pdf
openssl ts -verify -CAfile "$root" -in "$dir/archive.tsr" -data "$archive"
source_digest=$(unzip -p "$archive" five-party-postselection.tex | openssl dgst -sha256 -r | cut -d ' ' -f 1)
openssl ts -verify -CAfile "$root" -in "$dir/source.tsr" -digest "$source_digest"
```

Each verification should print `Verification: OK`. To inspect the time and serial number and check each original request, including its nonce, continue in the same shell.

```sh
for item in pdf archive source; do
  openssl ts -reply -in "$dir/$item.tsr" -text
  openssl ts -verify -CAfile "$root" -in "$dir/$item.tsr" -queryfile "$dir/$item.tsq"
done
```

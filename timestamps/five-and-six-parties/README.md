# Verification of the five- and six-party paper

**The quantum entropy cone beyond strong sub-additivity**  
Mario Berta, Marco Fanizza and Thomas C. Fraser

GitHub recorded the [upload of the PDF and source archive](https://github.com/fanizzamarco/quantum-entropy-cone/commit/933f46e0ba95588d64209f7df2feeeb4847cc5ee) on 15 December 2026 at **19:10:22 UTC**. The [saved posting record](github-posting.json) contains the repository ID, the GitHub push activity, the commit hash, and the SHA-256 digests and Git blob identifiers of both files.

DigiCert signed the following SHA-256 digests using RFC 3161. Each timestamp establishes that the corresponding data existed by the indicated time. The upload time comes from GitHub. The last timestamp covers the saved record of that event.

| Data | UTC on 15 December 2026 | Signed response |
| --- | --- | --- |
| LaTeX manuscript inside the archive | 19:06:17 | [Source](source.tsr) |
| Complete source and supplement archive | 19:06:18 | [Archive](archive.tsr) |
| Compiled paper | 19:09:39 | [PDF](pdf.tsr) |
| GitHub posting record | 19:10:44 | [Posting](github-posting.tsr) |

## Check the timestamps

Run the following commands from the repository root with OpenSSL 3 and `unzip`. The trusted root is the same DigiCert Trusted Root G4 used for the earlier 64-party example. Its SHA-256 certificate fingerprint is `552F7BDCF1A7AF9E6CE672017F4F12ABF77240C78E761AC203D1D9D20AC89988`. Check the fingerprint against [DigiCert’s published root certificates](https://knowledge.digicert.com/general-information/digicert-trusted-root-authority-certificates).

```sh
dir=timestamps/five-and-six-parties
root=timestamps/DigiCert-Trusted-Root-G4.pem
archive=five-party-postselection-source.zip
openssl x509 -in "$root" -noout -fingerprint -sha256
openssl ts -verify -CAfile "$root" -in "$dir/pdf.tsr" -data five-party-postselection.pdf
openssl ts -verify -CAfile "$root" -in "$dir/archive.tsr" -data "$archive"
source_digest=$(unzip -p "$archive" five-party-postselection.tex | openssl dgst -sha256 -r | cut -d ' ' -f 1)
openssl ts -verify -CAfile "$root" -in "$dir/source.tsr" -digest "$source_digest"
openssl ts -verify -CAfile "$root" -in "$dir/github-posting.tsr" -data "$dir/github-posting.json"
```

Each verification should print `Verification: OK`. To inspect the time and serial number and check each original request, including its nonce, continue in the same shell.

```sh
for item in pdf archive source github-posting; do
  openssl ts -reply -in "$dir/$item.tsr" -text
  openssl ts -verify -CAfile "$root" -in "$dir/$item.tsr" -queryfile "$dir/$item.tsq"
done
```

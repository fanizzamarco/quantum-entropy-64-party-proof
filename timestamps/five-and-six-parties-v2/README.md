# Verification of the corrected paper (paper-v2)

**The quantum entropy cone beyond strong sub-additivity**

Mario Berta, Marco Fanizza and Thomas C. Fraser

GitHub recorded the [upload of the corrected PDF and archive](https://github.com/fanizzamarco/quantum-entropy-cone/commit/5d842389d682219f769d23e7864389bfb13980a5) on **15 December 2026 at 22:48:00 UTC**. The [posting record](github-posting.json) identifies the push to `main`, the tagged commit, the Git blobs and the SHA-256 digests of the files. The upload time comes from GitHub. The last timestamp covers the saved record of that event.

DigiCert signed the SHA-256 digests below using RFC 3161. Each timestamp establishes that the corresponding data existed by the indicated time.

| Data | Date and time (UTC) | Signed response |
| --- | --- | --- |
| Compiled paper | 2026-12-15 22:47:23 | [PDF](pdf.tsr) |
| Complete source and supplement archive | 2026-12-15 22:47:23 | [Archive](archive.tsr) |
| LaTeX manuscript inside the archive | 2026-12-15 22:47:24 | [Source](source.tsr) |
| GitHub posting record | 2026-12-15 22:48:31 | [Posting](github-posting.tsr) |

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
openssl ts -verify -CAfile "$root" -in "$dir/github-posting.tsr" -data "$dir/github-posting.json"
```

Each verification should print `Verification: OK`. To inspect the time and serial number and check each original request, including its nonce, continue in the same shell.

```sh
for item in pdf archive source github-posting; do
  openssl ts -reply -in "$dir/$item.tsr" -text
  openssl ts -verify -CAfile "$root" -in "$dir/$item.tsr" -queryfile "$dir/$item.tsq"
done
```

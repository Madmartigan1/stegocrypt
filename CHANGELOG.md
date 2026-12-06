# Changelog

Notable changes to StegoCrypt. Dates are when the change landed on `main`.

## v1.0.8 (2026-12-06)

> ⚠️ **ECC compatibility:** stego files embedded **with ECC** by v1.0.8 cannot be extracted by v1.0.7 or earlier. v1.0.8 still extracts ECC files made by older versions. Files without ECC are compatible both ways.

### Fixed
- **Reed-Solomon ECC now actually corrects errors (2026-11-24, #19).** ECC used to be applied to the secret *inside* the AES-GCM envelope, so a single flipped bit failed the authentication tag before RS ever ran. RS now wraps the encrypted data (encrypt-then-ECC), and bit errors are corrected before decryption. Example: with `--rs-nsym 32` on a 3 KB payload, 100 random flipped LSBs are recovered.
  - Stego files with ECC made by v1.0.7 and earlier still extract: the extractor tries the old layout if the new one fails.
  - Stego files with ECC made by this version **cannot** be extracted by v1.0.7 or earlier. Files without ECC are unchanged and compatible both ways.
  - The magic header and salt (first 32 bytes) are still unprotected. ECC handles scattered bit flips, not lossy re-encoding.
- **Video output keeps its full length and audio (2026-11-25, #20).** Embedding used to stop writing frames once the payload was in, so a 13 s clip came out at 3 s with no sound. The remaining frames are now copied through and the source audio is added to the output. Existing stego videos still extract.
- With h264rgb and an output name other than `.mkv`, the post-embed check opened the wrong file, because the output had been renamed to `.mkv`.
- Image embedding no longer passes the `mode` argument that Pillow 13 removes from `Image.fromarray`.
- **CLI keeps filenames (2026-12-04, #21).** `embed -f` now stores the file's name (as the GUI always did), and `extract` saves an embedded file under that name instead of printing it when it happens to be text. The stored name is reduced to a bare filename, and existing files are never overwritten (`name (1).ext`). `-o` is now always honoured, including for text. Messages printed to a redirected stdout are written as UTF-8.
- ECC parity bytes are now checked to be in the 1–254 range.
- When extraction fails, the error message now names the likely causes (wrong password, a mismatched ECC/stealth setting, or too much damage).

### Other
- `.gitignore`: ignore the local `media/` test folder.

## v1.0.7 (2026-09-27)

### Fixed
- Image embedding, which failed in v1.0.6 because of a missing import (#16).
- Image extraction now auto-detects LSB 2/3 without `--lsb` (#16).

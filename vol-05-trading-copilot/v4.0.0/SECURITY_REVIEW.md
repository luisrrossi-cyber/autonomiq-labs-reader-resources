# Companion Release Security Review

Date: 2026-12-05
Release: Volume 5 companion kit v4.0.0

## Scope and method

Reviewed the exact Starter and Reference ZIPs intended for public release. Verified ZIP integrity, extracted file manifests and SHA-256 checks, inspected archive entry names for hidden files and credential-like names, and scanned UTF-8 text files for common token/private-key patterns and assignments that resemble embedded credentials.

## Results

- Starter Kit: 22 ZIP entries; `verify_starter_kit.py` checked 20 manifested files — PASS.
- Reference Kit: 33 ZIP entries; `verify_reference_kit.py` checked 31 manifested files — PASS.
- Both ZIP CRC checks — PASS.
- No credential-like filenames, private-key blocks, common GitHub/AWS/Google token shapes, or credential assignments were found in the archived text.
- The reference project is offline and uses synthetic fixtures. Its public safety boundary is stated in the README and book.
- Python 3.10.11 full suite: 34/34 PASS. Python 3.11.3 full suite: 34/34 PASS. Python 3.12 execution remains pending.

This is a scoped release-content check, not a general security certification. No KDP upload or cover approval is included.

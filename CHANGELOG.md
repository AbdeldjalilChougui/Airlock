# Changelog

## 1.0.1 (2026-12-26)

### Fixed

- Passwords with a prefixed name (`dbPassword`, `MYSQL_ROOT_PASSWORD`) and quoted passwords with spaces, commas or `;` are now hidden (#1).
- Passwords in URLs without a user name, such as `redis://:password@host`, are now hidden, and a password equal to the user name is replaced in the right place (#2).
- Other copies of a hidden value are hidden too, so a repeated password no longer blocks the request. Ids, hosts and addresses count as whole words in the egress guard (#3).
- An answer is restored and saved with the redactions it was sent with, also when the review was changed afterwards (#4).
- A term you added and turned off stays off when the text is scanned again.

## 1.0.0 (2026-11-27)

First version, made for the #BuildHybridAI hackathon.

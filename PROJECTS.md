[← Sargis Toneyan](README.md)

# Olympus projects

| I want to… | Start here | What you need |
| --- | --- | --- |
| See how a private bug bounty works | [Olympus](#olympus) | A browser |
| Investigate a sample sign-in | [BLINDSPOT](#blindspot) | A browser and a minute |
| Try folder protection and recovery | [LIMIT](#limit) | Windows x64 and a disposable test folder |

## Olympus

**Who gets to test a company’s systems?** The company chooses the scope and participants before work begins.

| Program | Who can participate |
| --- | --- |
| Public | Researchers who meet the published requirements |
| Invite-only | Researchers invited by the organization |
| Olympus Team Only | Invited members of the Olympus team agreed with the organization |

For a first walkthrough, open the platform demo. Follow a sample report from submission through review, remediation and retesting. A demo never grants permission to test an external system.

[**Open Olympus →**](https://olympus-am.pages.dev/en/) · [Հայերեն](https://olympus-am.pages.dev/hy/) · [Русский](https://olympus-am.pages.dev/)

## BLINDSPOT

**Did that remote sign-in lead to activity on another PC?** Open the synthetic case, select **Investigate 47 failed sign-ins** and look for matching session IDs. Rewind the timeline to see when the evidence first appears.

[![BLINDSPOT case view with a possible link between PC-03 and SERVER-01](https://raw.githubusercontent.com/toneyan001-svg/OLYMPUS-BLINDSPOT/main/docs/images/investigation.png)](https://toneyan001-svg.github.io/OLYMPUS-BLINDSPOT/?lang=en)

The browser demo uses sample events. The Windows desktop app is in public beta. Its test builds are unsigned. Review the [verification instructions](https://github.com/toneyan001-svg/OLYMPUS-BLINDSPOT/blob/main/docs/SIGNING.md) before trying them.

[**Replay the case →**](https://toneyan001-svg.github.io/OLYMPUS-BLINDSPOT/?lang=en) · [Հայերեն](https://toneyan001-svg.github.io/OLYMPUS-BLINDSPOT/?lang=hy) · [Русский](https://toneyan001-svg.github.io/OLYMPUS-BLINDSPOT/?lang=ru) · [Windows builds](https://github.com/toneyan001-svg/OLYMPUS-BLINDSPOT/releases)

## LIMIT

**Can I recover the version I meant to keep?** Start with a copy of a sample document. Save a version, make a change and restore the earlier version to an empty folder. Compare both files before protecting working data.

[![LIMIT protection center showing a sample folder and backup status](https://raw.githubusercontent.com/toneyan001-svg/OLYMPUS-LIMIT/main/docs/center.png)](https://github.com/toneyan001-svg/OLYMPUS-LIMIT)

Folder rules control writes. Encrypted versions help with recovery. Keep a separate offline backup and test that you can restore it.

[**Windows release →**](https://github.com/toneyan001-svg/OLYMPUS-LIMIT/releases/latest) · [Security model](https://github.com/toneyan001-svg/OLYMPUS-LIMIT/blob/main/SECURITY.md) · [Test results](https://github.com/toneyan001-svg/OLYMPUS-LIMIT/blob/main/TESTS.md)

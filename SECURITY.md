# Security

CognoKratos laboratories are educational reference architectures. They are not audited or certified products. A document that describes a control is describing what that laboratory implements and how to inspect it. That description is not a warranty that the control is complete, that the dependency tree is clean, or that the system is safe to run against real secrets, real funds, production data, or real customers.

Nothing in these repositories is a bug bounty, a penetration test, or a promise that a report will be fixed. A maintainer may repair the behaviour, or may record it as an explicit limitation. Either outcome should leave the written claim no broader than the code.

A `SECURITY.md` or security chapter inside one laboratory describes that laboratory. Where it disagrees with this file about how to report a problem, the laboratory's own file is the one to follow. This file is the organization default for repositories that do not have their own.

## What is in scope

A report against the default branch of a laboratory is in scope when it shows that the code does not enforce a property the project claims, or that following the documented run instructions exposes something the documentation says is protected.

Other branches, and tags kept so a historical implementation can be reproduced, are not maintained. In [`simple-agent-template`](https://github.com/cognokratos/simple-agent-template), the NVIDIA NeMo Agent Toolkit tree at [`nat-1.9-final`](https://github.com/cognokratos/simple-agent-template/tree/nat-1.9-final) (and `legacy/nat`, which points at the same commit) is deprecated and receives no fixes, including security fixes.

A missing control that the laboratory already lists as a limitation, or a proposal for a stronger threat model, is a curriculum contribution. File it with the [Break it](https://github.com/cognokratos/.github/issues/new?template=break_it.yml) template or a [lab proposal](https://github.com/cognokratos/.github/issues/new?template=lab_proposal.yml), in public, and leave exploit detail out.

## Reporting

Do not open a public issue, pull request, or discussion that contains exploit detail, live secrets, or a working attack.

When the affected repository has GitHub private vulnerability reporting enabled, use it: the repository's Security tab, then **Report a vulnerability**.

That setting is not part of this repository's files, and a security policy cannot turn it on. If the repository has not enabled it, the form will not accept a report. In that case, open a public issue that names the repository and the commit and says that a vulnerability report is ready. Include no reproduction steps, payloads, secrets, or proof of concept. A maintainer can then enable private reporting on that repository, or name another private channel, before you send the detail.

Include, once you have a private channel:

- the repository and the commit, tag, or branch;
- the property you expected the code to enforce, and where the project states it;
- the steps and the output that show it does not;
- what an attacker could cause if the laboratory were run as documented.

There is no promised response time and no payment.

## What the laboratories are not

Do not deploy a CognoKratos laboratory as a production system that protects real keys, real money, or real customer data. Several of them say this in their own words: they are laboratories and blueprints, with documented limits, and some deliberately stop before signing, settlement, or multi-user authentication. Those limits are part of the curriculum.

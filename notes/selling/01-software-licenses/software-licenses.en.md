# Software licenses

[Português](software-licenses.pt-BR.md)

A license is the text that says what other people can do with a piece of software: use it, copy it, change it, sell it. I need this for two reasons: to choose a license for my own projects, and to know whether I can use other people's code in the sites I sell.

> These are study notes, not legal advice. For a contract with real money in it, a lawyer is worth paying for.

## The short version

- Code without a license isn't free to use. Without one, the author keeps all the rights.
- "Free of charge" and "free software" are different things. One is about price, the other is about what I can do with the code.
- Free software can be sold, and proprietary software can cost nothing.
- Open licenses are either **permissive** (MIT, Apache 2.0) or **copyleft** (GPL, AGPL, LGPL, MPL). Copyleft is what makes the code stay free.
- When I work for a client, the contract has to say who owns the code.

## Three different questions

A lot of the confusion comes from putting in one list things that answer different questions:

| Question | Options |
|---|---|
| What can I do with the code? | proprietary, source-available, open source / free software |
| How does the software make money? | freeware, shareware, adware, perpetual license, subscription |
| How does it reach me? | installed on my machine or over the internet (SaaS) |

The same program answers all three. WinRAR is proprietary, shareware and installed. Mastodon is open source (AGPL), free of charge, and can be used over the internet.

## What happens without a license

Code is protected by copyright from the start, with no registration needed. In Brazil this is covered by Law 9.609/1998 (the Software Law), and protection lasts 50 years, counted from January 1 of the year after publication.

If I leave a public repository on GitHub **without a license**:

- other people can view the code and fork it inside GitHub, because the site's terms allow that;
- beyond that, nobody gets permission to use, change or distribute it.

It works the other way too: if I find the perfect code in a repository with no license, I can't just put it in a client's site. I can ask the author to add a license, or look for something else.

## Commercial models

### Proprietary software

The owner keeps the rights and only allows what the license says. Copying, redistributing and modifying are usually forbidden, and the source code isn't included.

Not every copy is forbidden: Brazil's Software Law allows one backup copy of a legally acquired program.

Examples: Windows, Photoshop, WinRAR.

### Freeware

It costs nothing to use, but it still has an owner and restrictions. It may forbid commercial use, changes or redistribution.

Example: Discord. I use it without paying, but I don't get the code and can't distribute my own version.

### Shareware

It's given out for free so people can try it, and they have to pay to keep using it. The limit can be time (a trial) or features (a demo).

Example: WinRAR has a 40-day trial. The program still opens after that, but using it without buying breaks the license. Being able to use something isn't the same as having permission.

### Adware

It's software paid for by ads. Often I can pay to remove them, but that option doesn't always exist.

The word is also used for malicious programs that install ads without consent. An app with a banner and a paid ad-free version is a business model. A program that secretly changes the browser's home page is malware.

### Perpetual license

I pay once and can use that version forever, as long as I follow the contract. "Forever" covers **use**, and updates and support may cost extra.

Example: a WinRAR license is perpetual, but updates depend on a 12-month maintenance package.

### Subscription

I pay monthly or yearly, and the right to use it ends when I stop paying. Example: Adobe Creative Cloud.

### SaaS (Software as a Service)

The software runs on the company's server and I use it over the internet. I get access, not a copy of the program.

SaaS **isn't always paid**: Gmail and Notion have free plans. It also isn't a type of code license. It's a way to deliver software, so a SaaS can be built on open source code.

### EULA and terms of use

They look alike, but they aren't the same:

| Document | What it covers | Where it shows up |
|---|---|---|
| **EULA** (End User License Agreement) | using a copy of the program | the "I agree" screen in an installer |
| **Terms of use** | using a service: account, payment, cancellation, conduct | sites and SaaS |
| **Privacy policy** | what happens to personal data | sites, apps and SaaS |

For a booking system that I host, for example, terms of use and a privacy policy make more sense than a EULA.

## Free software and open source

**Free software** gives people four freedoms:

- **0:** run the program for any purpose
- **1:** study and change the code
- **2:** redistribute copies
- **3:** distribute my modified versions

**Open source** follows a list of 10 criteria from the Open Source Initiative (OSI). One of them is not restricting any field of use, so a license that says "no commercial use" isn't open source.

In practice, almost every license that is one is also the other. The focus is different: free software is about the user's freedom, and open source is more about the development model.

### Permissive or copyleft

Not all free software has to stay free. It depends on the group the license belongs to:

- **Permissive:** I can do almost anything, including using it in a closed product, as long as I keep the copyright and license notices.
- **Copyleft:** I can use, change and sell it, but whoever **distributes** it has to pass on the code under the same license.

Copyleft is stronger in some licenses than in others:

| License | Type | Can I use it in a closed product? | What it asks for |
|---|---|---|---|
| **MIT** | permissive | yes | keep the copyright notice and the license text |
| **BSD 3-Clause** | permissive | yes | same as MIT, plus not using the authors' names to promote my product |
| **Apache 2.0** | permissive | yes | keep the notices, mark the files I changed and pass on `NOTICE` if there is one. Includes a patent license |
| **MPL 2.0** | file-level copyleft | yes | if I distribute it, open the MPL files, with my changes to them. My own separate files can stay closed |
| **CDDL** | file-level copyleft | yes | similar to MPL, but incompatible with the GPL |
| **LGPL** | weak copyleft | yes, as a library | open the changes to the library and let users swap it for a modified version |
| **GPL** | strong copyleft | no, if I distribute it | a program that includes GPL code is released as a whole under the GPL, with source code |
| **AGPL** | network copyleft | no, if I distribute it or offer a modified version over a network | same as GPL, and people who use my modified version over the internet also have a right to the code |

**GNU** isn't a license. It's the project that created the GPL, LGPL and AGPL family.

### Examples I run into

| Project | License |
|---|---|
| React, Next.js, Tailwind CSS, Three.js, FastAPI | MIT |
| Flutter | BSD 3-Clause |
| Kubernetes, PDF.js | Apache 2.0 |
| Syncthing | MPL 2.0 |
| OpenZFS | CDDL (most of it) |
| FFmpeg | LGPL 2.1+, and it becomes GPL if I enable certain parts |
| Ansible, uBlock Origin | GPL 3.0 |
| Mastodon, Nextcloud, Grafana | AGPL 3.0 |

## Source-available isn't open source

Some licenses make the code public but restrict how it's used. These are called **source-available**. They usually stop someone from taking the code and selling a competing service.

- **BUSL 1.1 (Business Source License):** limits production use and turns into an open license after 4 years at most. Terraform has used it since version 1.6.
- **SSPL and RSAL:** Redis moved from BSD to these two in version 7.4. In 8.0 it added the AGPL as an option, so it has an open source license again.
- **Custom license:** GSAP is free of charge, even for commercial sites, but its license isn't open source. It forbids using GSAP in no-code visual animation tools that compete with Webflow.

What I take from this: seeing the code on GitHub says nothing about what I can do with it. The `LICENSE` file does. And since a project can change licenses between versions, I need to check the one for the version I use.

## Practical situations

**1. I built a site with React and Tailwind for a barbershop. Can I charge for it and keep the code closed?**
Yes. Both are MIT. I just need to keep the libraries' license notices in what I distribute.

**2. I changed a GPL program and only use it on my own computer. Do I have to publish it?**
No. The obligation starts when I distribute the program to someone.

**3. I run a modified GPL program on my server and clients use it in the browser. Do I have to open the code?**
Generally no, because they use the service and don't receive a copy of the program. If it were **AGPL**, I'd have to offer the modified version's code to its users.

But JavaScript sent to the browser is delivered to the visitor. So a GPL library in the **front end** is a different case from a GPL program on the server.

**4. Can I sell GPL software?**
Yes, at any price. But buyers get the code and can redistribute it, even for free.

**5. I wrote my code in a GPL editor. Does my code become GPL?**
No. The tool's license doesn't carry over to what I write with it.

**6. Can I put Apache 2.0 code in a GPL project?**
With GPLv3, yes. With GPLv2 only, no. Not every open license works with every other one, so I need to check before mixing them.

**7. I published under MIT and regret it. Can I close it?**
I can change the license for future versions if all the code is mine. Anyone who already has the MIT version keeps those rights. If other people contributed, I need their permission too.

## Which license do I put on my project?

| What I want | Choice |
|---|---|
| Anyone can use it, companies included, with as few rules as possible | **MIT** |
| The same, with patent protection in the text | **Apache 2.0** |
| Whoever distributes a modified version has to open the code too | **GPL 3.0** |
| The same, also covering people who offer it as SaaS | **AGPL 3.0** |
| A library that can go in closed projects, while improvements to it stay open | **MPL 2.0** or **LGPL** |
| To sell it and not let anyone reuse it | **proprietary**, in a private repository |
| Notes and texts, not code | **Creative Commons**, like CC BY 4.0 |

For my own cases:

- **Study repository with code:** MIT. It's simple, and other learners can reuse it.
- **Repository with only notes:** CC BY 4.0, which allows use with credit. Creative Commons itself recommends against its licenses for software, so code stays on MIT.
- **Product I want to sell:** proprietary. If the repository is public, anyone can read the code, even without permission to use it.
- **Product I want to sell and keep open:** AGPL, plus a paid commercial license for people who don't want to follow the AGPL. This is called **dual licensing**, and it only works if I hold the rights to all the code.

## How to add a license

1. Create a `LICENSE` file in the root of the repository. On GitHub: **Add file > Create new file**, type `LICENSE` and use the button to choose a template.
2. Copy the full text without changing it. In the MIT license, I only fill in the year and the name.
3. Mention the license in the README.
4. Fill in the `license` field in `package.json`, if the project has one.

GitHub recognizes common licenses and shows the name on the repository page.

**MIT in the README and in `package.json`:**

```markdown
## License

This project uses the MIT license. See the [LICENSE](LICENSE) file.
```

```json
{
  "license": "MIT"
}
```

**Proprietary project.** In the `LICENSE` file:

```text
Copyright (c) 2026 Your Name. All rights reserved.

No permission is granted to use, copy, modify or distribute this software
without written authorization from the copyright holder.
```

And in `package.json`:

```json
{
  "license": "UNLICENSED",
  "private": true
}
```

Careful with the name: `UNLICENSED` means "nobody has permission". The **Unlicense** is a license that does the opposite and allows everything.

## When the code is for a client

This is the part that affects me most. Under Brazil's Software Law (article 4), when someone is hired to develop a program, the rights belong to **whoever hired them**, unless the contract says otherwise.

So if I build a system for a bakery and we don't agree on anything, I may not have the right to reuse that code for the next client. There are two ways to set it up:

| | Assignment | License to use |
|---|---|---|
| Who keeps the code | the client | me |
| Can I reuse it for another client | only if the contract allows it | yes |
| Fits | custom projects at a higher price | the same system sold to several businesses |

What the contract has to answer:

- Does the client get the code or only the right to use it?
- Does the right to use it end if they stop paying the monthly fee?
- Can I reuse the generic parts in other projects?
- Who owns the domain, the texts, the photos and the brand?
- Do the open source libraries keep their own licenses?

A draft clause for a license to use, to take to a lawyer for review (the contract itself would be in Portuguese, and that version is in the [Portuguese note](software-licenses.pt-BR.md)):

```text
The system belongs to the CONTRACTOR, who grants the CLIENT a
non-exclusive, non-transferable license to use it, valid while this
contract is in force. Texts, images, brand and domain provided by the
CLIENT remain the CLIENT's. Third-party components follow their own
licenses.
```

## Before using someone else's code

- [ ] Is there a `LICENSE` file? If not, I don't use it.
- [ ] Is it the license for the version I'm going to install?
- [ ] Does it allow commercial use?
- [ ] Is it copyleft? If so, am I going to distribute it or put it on a network?
- [ ] Does it work with my project's license?
- [ ] Did I keep the copyright notices?
- [ ] Fonts, icons, photos and 3D models have licenses too. Did I check them?

To see the licenses of a Node project's dependencies:

```bash
npm query '*' | grep '^    "license"' | sort | uniq -c
```

## What I had wrong

| What I had written | What's right |
|---|---|
| SaaS only works after payment | Free SaaS exists. What defines it is running on someone else's server |
| Free software has to stay free | Only with copyleft. MIT and Apache 2.0 allow use in closed products |
| "GNU" and "GNL" as licenses | GNU is the project. The licenses are GPL, LGPL and AGPL |
| In adware, the ads go away when I buy it | Only if the program offers that option |
| A EULA is the same as terms of use | A EULA covers the copy of the program, terms of use cover the service |
| Proprietary software forbids any copy | It depends on the license, and Brazilian law allows one backup copy |

## References

- [Law 9.609/1998, Brazil's Software Law (in Portuguese)](https://planalto.gov.br/ccivil_03/leis/l9609.htm)
- [Choose a License](https://choosealicense.com/) and its page on [projects without a license](https://choosealicense.com/no-permission/)
- [GitHub: licensing a repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository)
- [GNU: what is free software](https://www.gnu.org/philosophy/free-sw.html), [categories of software](https://www.gnu.org/philosophy/categories.html), [license list](https://www.gnu.org/licenses/license-list.html) and [GPL FAQ](https://www.gnu.org/licenses/gpl-faq.html)
- [OSI: Open Source Definition](https://opensource.org/osd)
- [Mozilla: MPL 2.0 FAQ](https://www.mozilla.org/en-US/MPL/2.0/FAQ/)
- [MariaDB: BSL FAQ](https://mariadb.com/bsl-faq/)
- [Redis licenses](https://redis.io/legal/licenses/) and [GSAP license](https://gsap.com/community/standard-license/)
- [WinRAR: perpetual license](https://www.win-rar.com/license-perpetual-subscription.html)
- [Creative Commons: FAQ](https://creativecommons.org/faq/)
- [npm: the `license` field](https://docs.npmjs.com/cli/v11/configuring-npm/package-json)

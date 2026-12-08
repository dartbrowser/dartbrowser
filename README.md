<a href="https://dartbrowser.com/browser.html">
  <img src="assets/dart-browser-banner.png" alt="Dart Browser. Browse freely. Stay sovereign. A Chromium browser with a local-first AI agent and hardware-bound cryptography. Bring your own model. Private beta now, full release Q1 2027." width="100%">
</a>

<p align="center">
  <a href="https://dartbrowser.com/"><b>DartBox</b></a> &nbsp;·&nbsp;
  <a href="https://dartbrowser.com/tools/">Tools</a> &nbsp;·&nbsp;
  <a href="https://dartbrowser.com/browser.html">Browser</a> &nbsp;·&nbsp;
  <a href="https://dartbrowser.com/features.html">Features</a> &nbsp;·&nbsp;
  <a href="https://dartbrowser.com/security.html">Security</a> &nbsp;·&nbsp;
  <a href="https://dartbrowser.com/pricing.html">Pricing</a> &nbsp;·&nbsp;
  <a href="https://dartbrowser.com/research.html">Research</a> &nbsp;·&nbsp;
  <a href="https://dartbrowser.com/blog.html">Blog</a> &nbsp;·&nbsp;
  <a href="https://dartbrowser.com/careers.html">Careers</a> &nbsp;·&nbsp;
  <a href="https://dartbrowser.com/contact.html">Contact</a>
</p>

<p align="center">
  <a href="https://dartbrowser.com"><img alt="Website: dartbrowser.com" src="https://img.shields.io/badge/website-dartbrowser.com-141414?style=flat-square"></a>
  <a href="https://github.com/dartbrowser/dartbox"><img alt="DartBox: open source, Apache-2.0" src="https://img.shields.io/badge/dartbox-open%20source%20%C2%B7%20Apache--2.0-C0EBC9?style=flat-square&labelColor=141414"></a>
  <a href="https://dartbrowser.com/private-beta.html"><img alt="Status: private beta" src="https://img.shields.io/badge/status-private%20beta-B5E853?style=flat-square&labelColor=141414"></a>
  <a href="https://dartbrowser.com/browser.html"><img alt="Full release: Q1 2027" src="https://img.shields.io/badge/full%20release-Q1%202027-4B55DB?style=flat-square&labelColor=141414"></a>
  <a href="https://dartbrowser.com/tools/"><img alt="Dart Browser Tools: 674 tools, live" src="https://img.shields.io/badge/tools-674%20live-BFD9FF?style=flat-square&labelColor=141414"></a>
  <a href="https://github.com/dartbrowser/dart-browser-tools"><img alt="Tools: open source, GPL-3.0" src="https://img.shields.io/badge/tools-open%20source%20%C2%B7%20GPL--3.0-E3D3BD?style=flat-square&labelColor=141414"></a>
</p>

## About Dart Browser

Dart is a Chromium browser where the AI agent runs on your machine, your identity lives in your device's security chip, and the model is one you already pay for. No middlemen. No markup. No telemetry.

Every browser made in the last decade has been optimised to serve the platform behind it, not the person in front of it. When the browser becomes an agent that reads, acts and decides on your behalf, the question of whose interests it serves stops being philosophical. We started Dart to build the answer that serves the user. [Read why we started →](https://dartbrowser.com/about.html)

| | |
| --- | --- |
| **Status** | Private beta on macOS and Windows, with Linux in private beta too. **Full release in Q1 2027.** |
| **Use something today** | [DartBox](https://dartbrowser.com/): disposable computers for your AI agents on your Mac, installed with one command ([open source](https://github.com/dartbrowser/dartbox))<br>[Dart Browser Tools](https://dartbrowser.com/tools/): 674 free tools for images, PDFs, data, code, files and media that run in your browser ([open source](https://github.com/dartbrowser/dart-browser-tools)) |
| **Get the beta** | [Request private beta access](https://dartbrowser.com/private-beta.html) or write to [team@dartbrowser.com](mailto:team@dartbrowser.com) |
| **Built in** | Delhi and San Francisco |

---

## DartBox · new and open source

<a href="https://dartbrowser.com/">
  <img src="assets/dartbox.png" alt="DartBox. Let agents loose. Keep your Mac. Disposable computers for your AI agents: each one gets a virtual machine of its own, with root, and none of your files, clipboard or devices." width="100%">
</a>

**[DartBox](https://dartbrowser.com/)** gives every AI agent a computer of its own on the Mac you already have, so your agents get root without getting your Mac, and you don't need a second one for them. It is built on [UTM](https://github.com/utmapp/UTM) and takes its security model from [Dangerzone](https://dangerzone.rocks): treat what runs inside as hostile, isolate it, and keep nothing it touched.

- **Disposable.** Every run starts from a template you set up once, and everything the guest changed is deleted when it stops.
- **Isolated.** No shared clipboard, folders, USB devices or microphone. Guests are never bridged onto your network, and a session can be fully offline.
- **Made for agents.** `dartctl` creates sessions, runs commands as root, moves files in and out, takes screenshots and destroys the session when the work is done. `dartctl panic` stops everything at once.
- **One command to install.** Free software under Apache-2.0, built in public by GitHub Actions, with checksums and build attestations. No Xcode, no account.

```sh
curl -fsSL https://dartbrowser.com/dartbox/install.sh | bash
```

Then give your agents the newest Ubuntu, downloaded for your Mac's processor straight from Ubuntu's own servers and set up as a template in a few minutes:

```sh
curl -fsSL https://dartbrowser.com/dartbox/ubuntu.sh | bash
```

It has no desktop, since most agents work in a terminal. For agents that use the screen, add `-s -- --desktop` after `bash` to get the desktop version.

[Product page](https://dartbrowser.com/) · [Build from source](https://dartbrowser.com/dartbox-build.html) · [Source code](https://github.com/dartbrowser/dartbox) · [Agent guide](https://github.com/dartbrowser/dartbox/blob/main/Documentation/Agents.md) · [Security model](https://github.com/dartbrowser/dartbox/blob/main/Documentation/SecurityModel.md) · [Privacy](https://dartbrowser.com/dartbox-privacy.html) · [Terms](https://dartbrowser.com/dartbox-terms.html)

---

## Dart Browser Tools · live now

<a href="https://dartbrowser.com/tools/">
  <img src="assets/dart-browser-tools.png" alt="Dart Browser Tools. Every tool you need. Right in your browser. 674 free tools for images, PDFs, data, code, files and media." width="100%">
</a>

**[dartbrowser.com/tools](https://dartbrowser.com/tools/)** has 674 free tools in 13 categories, built the same way the browser is: your data stays on your machine.

- **Nothing is uploaded.** Files you drop and text you paste are processed by your own browser. There is no server-side processing.
- **No account, no trackers.** No cookies, analytics or ads. Favourites, recent tools and settings stay in your browser's local storage.
- **Works offline.** Tools are cached after your first visit; save them all in Settings, or install the site as an app.
- **Open source.** Free software under GPL-3.0. The full source, build script and tests are in [**dart-browser-tools**](https://github.com/dartbrowser/dart-browser-tools).

**Popular:** [Image Compressor](https://dartbrowser.com/tools/image-compress/) · [Merge PDF](https://dartbrowser.com/tools/pdf-merge/) · [Compress PDF](https://dartbrowser.com/tools/pdf-compress/) · [Background Remover](https://dartbrowser.com/tools/remove-background/) · [Sign PDF](https://dartbrowser.com/tools/pdf-sign/) · [JSON Formatter](https://dartbrowser.com/tools/json-formatter/) · [Password Generator](https://dartbrowser.com/tools/password-generator/) · [QR Code Generator](https://dartbrowser.com/tools/qr-generator/) · [Video to GIF](https://dartbrowser.com/tools/video-to-gif/) · [Audio Trimmer & Cutter](https://dartbrowser.com/tools/audio-trimmer/) · [Unit Converter](https://dartbrowser.com/tools/unit-converter/) · [Word Counter](https://dartbrowser.com/tools/word-counter/)

| Category | Tools | Try |
| --- | :-: | --- |
| [Images](https://dartbrowser.com/image-tools/) | 103 | [Image Compressor](https://dartbrowser.com/tools/image-compress/), [Image Resizer](https://dartbrowser.com/tools/image-resize/), [Image Converter](https://dartbrowser.com/tools/image-convert/), [Background Remover](https://dartbrowser.com/tools/remove-background/), [Photo Editor](https://dartbrowser.com/tools/photo-editor/) |
| [PDF](https://dartbrowser.com/pdf-tools/) | 60 | [Merge PDF](https://dartbrowser.com/tools/pdf-merge/), [Compress PDF](https://dartbrowser.com/tools/pdf-compress/), [PDF Editor](https://dartbrowser.com/tools/pdf-editor/), [Sign PDF](https://dartbrowser.com/tools/pdf-sign/), [PDF to JPG](https://dartbrowser.com/tools/pdf-to-jpg/) |
| [Developer](https://dartbrowser.com/developer-tools/) | 96 | [Base64 Encode / Decode](https://dartbrowser.com/tools/base64/), [JWT Decoder](https://dartbrowser.com/tools/jwt-decoder/), [UUID Generator](https://dartbrowser.com/tools/uuid-generator/), [Regex Tester](https://dartbrowser.com/tools/regex-tester/), [IPv4 Subnet Calculator](https://dartbrowser.com/tools/subnet-calculator/) |
| [Utilities](https://dartbrowser.com/utility-tools/) | 97 | [Unit Converter](https://dartbrowser.com/tools/unit-converter/), [QR Code Generator](https://dartbrowser.com/tools/qr-generator/), [Loan Calculator](https://dartbrowser.com/tools/loan-calculator/), [Time Zone Converter](https://dartbrowser.com/tools/timezone-converter/) |
| [Text](https://dartbrowser.com/text-tools/) | 81 | [Word Counter](https://dartbrowser.com/tools/word-counter/), [Case Converter](https://dartbrowser.com/tools/case-converter/), [Text Diff](https://dartbrowser.com/tools/text-diff/), [Markdown Editor](https://dartbrowser.com/tools/markdown-editor/) |
| [Media](https://dartbrowser.com/media-tools/) | 53 | [Audio Trimmer & Cutter](https://dartbrowser.com/tools/audio-trimmer/), [Video to GIF](https://dartbrowser.com/tools/video-to-gif/), [Screen Recorder](https://dartbrowser.com/tools/screen-recorder/), [Audio Converter](https://dartbrowser.com/tools/audio-converter/) |
| [Data](https://dartbrowser.com/data-tools/) | 43 | [JSON Formatter](https://dartbrowser.com/tools/json-formatter/), [CSV Studio](https://dartbrowser.com/tools/csv-studio/), [CSV to JSON](https://dartbrowser.com/tools/csv-to-json/), [YAML ⇄ JSON Converter](https://dartbrowser.com/tools/yaml-json/) |
| [Design](https://dartbrowser.com/design-tools/) | 38 | [Color Converter & Picker](https://dartbrowser.com/tools/color-tools/), [CSS Gradient Generator](https://dartbrowser.com/tools/gradient-generator/), [Contrast Checker](https://dartbrowser.com/tools/contrast-checker/), [Box Shadow Generator](https://dartbrowser.com/tools/css-shadow/) |
| [Security](https://dartbrowser.com/security-tools/) | 29 | [Password Generator](https://dartbrowser.com/tools/password-generator/), [Hash Generator](https://dartbrowser.com/tools/hash-generator/), [Encrypt Text](https://dartbrowser.com/tools/encrypt-text/), [EXIF Remover](https://dartbrowser.com/tools/exif-remover/) |
| [Business](https://dartbrowser.com/business-tools/) | 27 | [Invoice Generator](https://dartbrowser.com/tools/invoice-generator/), [Receipt Generator](https://dartbrowser.com/tools/receipt-generator/), [Profit Margin Calculator](https://dartbrowser.com/tools/profit-margin/) |
| [Social](https://dartbrowser.com/social-tools/) | 22 | [Instagram Post Maker](https://dartbrowser.com/tools/instagram-post-image/), [YouTube Thumbnail Maker](https://dartbrowser.com/tools/youtube-thumbnail-image/), [Social Media Character Counter](https://dartbrowser.com/tools/social-character-counter/) |
| [Files](https://dartbrowser.com/file-tools/) | 21 | [Unzip Files](https://dartbrowser.com/tools/zip-extract/), [Create ZIP](https://dartbrowser.com/tools/zip-create/), [File Checksum Calculator](https://dartbrowser.com/tools/file-hash/), [Batch File Renamer](https://dartbrowser.com/tools/batch-rename/) |
| [Career](https://dartbrowser.com/career-tools/) | 4 | [Resume Builder](https://dartbrowser.com/tools/resume-builder/), [Cover Letter Builder](https://dartbrowser.com/tools/cover-letter-builder/) |

[About the tools](https://dartbrowser.com/about-tools/) · [FAQ](https://dartbrowser.com/tools-faq/) · [Open source & credits](https://dartbrowser.com/tools-open-source/) · [Security](https://dartbrowser.com/tools-security/) · [Privacy](https://dartbrowser.com/tools-privacy/) · [Terms](https://dartbrowser.com/tools-terms/) · [Report a bug or request a tool](https://github.com/dartbrowser/dart-browser-tools/issues)

---

## The browser: three layers

One Chromium fork, three guarantees that compound. [Product overview →](https://dartbrowser.com/product.html)

### 01 · Dart Agent: the agent that works for you

The Dart Agent runs entirely on your device. It indexes your tabs, bookmarks, history and local PDFs into a semantic store, and answers from what you have actually read, not from the open internet.

- **Research.** Compare, contrast or summarise across your open tabs and recent history, with sources cited.
- **Automation.** Chain actions across tabs (navigate, extract, fill, submit) within bounds you set per domain and per profile.
- **Memory.** The semantic index persists across sessions, so the agent recalls a topic weeks later.

[More on the agent →](https://dartbrowser.com/product.html#agent)

### 02 · Cryptographic identity: your key, your chip

Your private key is generated inside your device's secure hardware (TPM 2.0 on Windows and Linux, Secure Enclave on macOS) and is never exported. Not by you, not by us, not by anyone.

- **Post-quantum by default.** ML-KEM-768 and ML-DSA for key exchange and signatures, with a hybrid mode for classic TLS endpoints.
- **Passkey-native.** Passkeys and FIDO2 hardware authentication are first-class; passwords are the fallback.

[More on the security layer →](https://dartbrowser.com/product.html#security)

### 03 · Bring your own model: your model, your terms, your bill

Dart connects to any OpenAI-compatible endpoint. Your prompts go straight from the browser to your provider, with no relay, no markup and no logging by us.

- **Keys stay in your OS keychain:** macOS Keychain, Windows DPAPI or libsecret on Linux.
- **Cloud providers:** Anthropic, OpenAI, Google, OpenRouter.
- **Local inference:** auto-detects Ollama and LM Studio, and works with vLLM. Runs fully offline.
- **Enterprise gateways:** LiteLLM, Bedrock or Vertex, behind your SSO and model policies.

[More on BYOM →](https://dartbrowser.com/product.html#byom) · [Every feature, with specs and known limits →](https://dartbrowser.com/features.html)

---

## Pricing

You bring the model. We charge for the browser, never for tokens. [Full comparison →](https://dartbrowser.com/pricing.html)

| [Personal](https://dartbrowser.com/pricing.html) | [Pro](https://dartbrowser.com/pricing.html) | [Team](https://dartbrowser.com/pricing.html) | [Enterprise](https://dartbrowser.com/pricing.html) |
| --- | --- | --- | --- |
| **Free forever** | **$9 / month** ($90 billed yearly) | **$19 / seat** (from 5 seats, yearly) | **Custom** |
| Local AI agent, hardware-attested identity, post-quantum TLS, tracker and fingerprint blocking | Unlimited model slots, sync of the index only, multi-step agent workflows, per-domain profiles | SSO (Google, Entra, Okta), company model gateway, central policy, shared audit log | Self-hosted or fully air-gapped, SCIM, your choice of data residency, DPA and BAA |

Pro is free for full-time students, registered non-profits and independent newsrooms.

---

## Research

The Dart Browser research group works in five areas: **local inference, applied cryptography, agent security, on-device retrieval, and measurement and transparency.** Every paper states its method, publishes its data and says where it is weak. Report numbers are permanent; corrections bump the version, so citations never break.

| Report | Paper |
| --- | --- |
| DBR-2026-07 | [Chunking strategies for heterogeneous web documents](https://dartbrowser.com/research-6.html) |
| DBR-2026-06 | [The confirmation boundary: what users actually approve when an agent asks](https://dartbrowser.com/research-7.html) |
| DBR-2026-05 | [Quantisation trade-offs for on-device browser agents](https://dartbrowser.com/research-1.html) |
| DBR-2026-04 | [The latency cost of post-quantum TLS, measured over 1.2 million handshakes](https://dartbrowser.com/research-2.html) |
| DBR-2026-03 | [Measuring prompt injection resistance in agentic browsers](https://dartbrowser.com/research-3.html) |
| DBR-2026-02 | [What browsers send home: a 30-day packet-level study](https://dartbrowser.com/research-4.html) |
| DBR-2026-01 | [Retrieval quality against index size for on-device browsing history](https://dartbrowser.com/research-5.html) |
| DBR-2025-03 | [What hardware attestation actually proves: a survey of TPM 2.0 across 47 device models](https://dartbrowser.com/research-8.html) |
| DBR-2025-02 | [Fingerprinting surface after mitigation: entropy across 12,000 sessions](https://dartbrowser.com/research-9.html) |
| DBR-2025-01 | [Speculative decoding on consumer hardware: when the draft model pays for itself](https://dartbrowser.com/research-10.html) |

[Research overview](https://dartbrowser.com/research.html) · [All publications with BibTeX](https://dartbrowser.com/publications.html) · [People](https://dartbrowser.com/people.html) · [Open artefacts: corpora, harnesses and datasets](https://dartbrowser.com/open-source.html) · [research@dartbrowser.com](mailto:research@dartbrowser.com)

---

## From the blog: The Dart Dispatch

- [The agentic browser security model: what changes when the browser can act](https://dartbrowser.com/blog-post-7.html)
- [Hardware-attested identity: a browser engineer's guide to TPM 2.0](https://dartbrowser.com/blog-post-6.html)
- [The BYOM architecture: why we will never sell tokens](https://dartbrowser.com/blog-post-5.html)
- [What we stripped from Chromium and why](https://dartbrowser.com/blog-post-4.html)
- [Running Llama 3.3 70B in your browser agent on consumer hardware](https://dartbrowser.com/blog-post-3.html)
- [The browser telemetry audit: what Chrome, Firefox, and Edge actually send](https://dartbrowser.com/blog-post-2.html)
- [Why harvest-now-decrypt-later makes post-quantum urgent today](https://dartbrowser.com/blog-post-1.html)

[All writing →](https://dartbrowser.com/blog.html)

---

## Security and privacy

- [Security and data architecture](https://dartbrowser.com/security.html): exactly what leaves your machine, and when.
- [Privacy policy](https://dartbrowser.com/privacy.html) and [terms](https://dartbrowser.com/terms.html) for the browser; [tools privacy policy](https://dartbrowser.com/tools-privacy/) and [tools terms](https://dartbrowser.com/tools-terms/) for Dart Browser Tools.
- Found a vulnerability in the browser, the tools or this organisation's repositories? Write to [security@dartbrowser.com](mailto:security@dartbrowser.com). For DartBox you can also use GitHub's [private vulnerability reporting](https://github.com/dartbrowser/dartbox/security/advisories/new).

## Careers

Four open roles, all remote: **Senior Browser Engineer**, **Cryptography Engineer**, **AI Engineer** and **Founding Designer**. [See the roles →](https://dartbrowser.com/careers.html) or write to [careers@dartbrowser.com](mailto:careers@dartbrowser.com).

## Contact

| | |
| --- | --- |
| General | [team@dartbrowser.com](mailto:team@dartbrowser.com) |
| Enterprise | [enterprise@dartbrowser.com](mailto:enterprise@dartbrowser.com) |
| Security | [security@dartbrowser.com](mailto:security@dartbrowser.com) |
| Careers | [careers@dartbrowser.com](mailto:careers@dartbrowser.com) |
| Press | [press@dartbrowser.com](mailto:press@dartbrowser.com) |
| Legal | [legal@dartbrowser.com](mailto:legal@dartbrowser.com) |
| Address | Dart Browser, LG-41, A 2/3, Lusa Tower, Azadpur, Delhi 110033, India |
| Tools bugs & requests | [GitHub issues](https://github.com/dartbrowser/dart-browser-tools/issues) |
| DartBox bugs | [GitHub issues](https://github.com/dartbrowser/dartbox/issues) |
| Elsewhere | [Website](https://dartbrowser.com) · [GitHub](https://github.com/dartbrowser) · [LinkedIn](https://linkedin.com/company/dart-browser) |

A person reads every message. [Contact page →](https://dartbrowser.com/contact.html)

---

<sub>DartBox is free software under Apache-2.0, based on UTM. Dart Browser is built on Chromium, an independent open-source project. We are not affiliated with or endorsed by Google.</sub>

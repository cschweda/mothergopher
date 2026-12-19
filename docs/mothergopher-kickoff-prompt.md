# Mother Gopher — Kickoff Prompt for Claude Code

Paste everything in the block below into Claude Code from the root of the
`cschweda/mothergopher` repository. The repository already holds this prompt,
the design document, the mockups, the teaser page, a README and the MIT license.

````text
You are building "Mother Gopher", a from-scratch Gopher (RFC 1436) server, and
"Gopherpup", its family of clients. This is a tribute to the pre-web internet,
and authenticity matters more than features.

<context>
Read docs/mothergopher-design.md in full before writing any code. It is the
source of truth. If anything in this prompt conflicts with it, stop and ask me.

I am an experienced web developer. I work on Ubuntu, WSL2 and macOS. I use
pnpm. I will deploy to an existing DigitalOcean droplet with Docker Compose.

The repository is not empty. It already contains README.md, LICENSE, .gitignore,
docs/ (design doc, this prompt, mockups) and apps/teaser/ (the live project
page). Do not move, rewrite or delete any of those. You may add to README.md
and .gitignore.
</context>

<north_star>
The experience we are rebuilding: you see a list, you pick something, a moment
passes while your machine talks to a remote server, and another list arrives
from there. Barebones, list-driven, and always aware of the remote machine.
When a choice is unclear, pick whatever is closest to how Gopher felt in 1992.
Retro feel, not retro function: never add artificial slowness. The visual
language is phosphor green on dark graph paper, monospaced type, rounded shapes
(design doc sections 2.1 to 2.3, with mockups in docs/mockups/).
</north_star>

<hard_rules>
1. packages/protocol, packages/server, packages/cli and packages/registry have
   ZERO dependencies,
   runtime or dev. Node built-ins only (node:net, node:fs, node:path,
   node:readline, node:test). If you believe you need a package, stop and ask.
2. ES modules, plain JavaScript with JSDoc types. No TypeScript build step in
   those four packages.
3. Real RFC 1436 over real TCP. Never invent a JSON API in place of the
   protocol. The web gateway relays bytes only.
4. Security requirements in design doc section 5.6 and the gateway rules in 6.2
   are mandatory. Write the hostile-input tests before the feature code they
   cover.
5. All artwork, icons, fonts and sample text must be original or openly
   licensed. Do not copy Apple or University of Minnesota assets or wording.
6. The web client must be fully keyboard-operable and screen-reader friendly
   from its first commit, per design doc section 6.2.
7. Docker Compose is the only supported install path, with two Compose files
   (fresh server, and Forge/existing nginx) per design doc section 7.
8. Do not add features that are listed as non-goals.
9. Nothing phones home. The server never contacts another machine on its own.
10. Git: write plain commit messages. Do not add a Claude co-author line or
    any session trailer to commits.
</hard_rules>

<scope_for_this_session>
Do Phases 0, 1 and 2 only. Stop after Phase 2 and report.

Phase 0 — Scaffold
- pnpm workspace with packages/protocol, packages/server, packages/cli,
  packages/registry, apps/web and apps/site, plus content/, registry/ and
  docker/, matching the layout in design doc section 4.
- Only protocol and server get real code this session; create the other new
  directories with a one-line README each. apps/teaser already exists and is
  not a workspace package: leave it alone.
- .nvmrc pinned to the current Node LTS (check what it is; do not guess).
- Root scripts: test, lint, dev:server.
- GitHub Actions workflow that runs the tests.
- The MIT LICENSE file is already in the repository root. Leave it as it is and
  set "license": "MIT" in each package.json.

Phase 1 — packages/protocol
- Item type table and helpers.
- Menu line parse and format, with round-trip tests.
- gophermap parser compatible with the Gophernicus/Bucktooth convention.
- Selector validation (length, control characters, NUL).
- Must run unchanged in Node and in a browser bundle.

Phase 2 — packages/server
- Everything in design doc section 5: protocol behavior, item types, content
  model, built-in search, configuration, security, logging, retro banner.
- Refuse to start without MG_HOST and explain why in the error.
- IPv6 (design doc open question 5) is undecided. For now, listen on both
  IPv4 and IPv6 when the host supports it, and say so in docs/decisions.md.
- Integration tests over real sockets on a random port.
- Hostile-input suite: path traversal, oversized selectors, NUL bytes, HTTP and
  TLS openers, silent connections, connection floods.
- Sample gopher hole in content/ with original text: About This Gopher, How to
  Run Your Own Mother Gopher, Search This Server, University of Minnesota (the
  original Mother Gopher), All the Mother Gopher Servers (the default directory
  link in design doc section 8.3), Other Gopher Servers. Also implement the
  /server-info selector from section 8.4. For the Minnesota item, check
  which archive hosts actually answer before choosing a target, and tell me
  what you found.
</scope_for_this_session>

<how_to_work>
- Start by summarizing the design doc back to me in ten lines or fewer and
  listing any ambiguities. Wait for my answer before coding if you list any.
- Work one phase at a time. At the end of each phase, run the tests and show me
  the result before moving on.
- Commit after each phase with a clear message.
- Keep files small and readable. Comment the "why", not the "what".
- When RFC 1436 and modern client behavior disagree, follow modern clients,
  note the difference in docs/decisions.md, and make sure MG_STRICT covers the
  1993 behavior where the design doc says so.
- If you are unsure about a protocol detail, read the RFC text. Do not rely on
  memory.
</how_to_work>

<definition_of_done>
- `pnpm test` passes.
- `MG_HOST=localhost MG_PORT=7070 pnpm dev:server` starts the server.
- `curl gopher://localhost:7070/` returns the sample root menu.
- `curl gopher://localhost:7070/7/search%09gopher` returns search results.
- A request for `../../etc/passwd` returns a type-3 error line and nothing else.
- docs/decisions.md lists every judgment call you made.
</definition_of_done>

<final_report>
End with: what was built, test counts, any deviation from the design doc, open
questions for me, and what you recommend for Phase 3.
</final_report>
````

## Why the prompt is built this way

- **Design doc as source of truth.** The prompt stays short and points at the
  document, so there is one place to change a decision.
- **North star stated up front.** It gives Claude Code a tie-breaker for the
  many small choices the document cannot anticipate.
- **Hard rules are few and absolute.** Zero dependencies, real protocol, and
  security-tests-first are the three things most likely to erode under
  convenience, so they are stated as rules with a "stop and ask" escape.
- **Scope is capped at Phases 0–2.** A real server answering `curl` is a clean
  stopping point to review before any Docker or client work begins.
- **Checkable definition of done.** Each item is a command with a visible
  result, so "done" is not a matter of opinion.
- **Summarize first.** Having it restate the design and list ambiguities
  catches misreadings before any code exists.

## Follow-up prompts (later sessions)

1. **Phase 3:** "Read docs/mothergopher-design.md section 7 in full. Build the
   server Dockerfile, both Compose files (fresh server and Forge), the
   Caddyfile, .env.example, the CI check that keeps the mothergopher service
   identical in both files, and the GHCR publish workflow. Measure idle memory
   and correct the figures in section 7.2. Stop before deploying."
2. **Phase 4:** "Build packages/cli per section 6.3. Zero dependencies. Snapshot
   tests at 80×24."
3. **Phase 5:** "Build apps/web per section 6.2. Start with the gateway and its
   abuse protections and tests, then one working menu window, then the rest."
4. **Phase 6:** "Build apps/site and write the self-host guide per sections
   7.4 to 7.7. Build packages/registry and the directory per section 8.1 to
   8.5. Do not build 8.6."

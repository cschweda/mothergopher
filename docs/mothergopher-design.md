# Mother Gopher / Gopherpup — Design Document

**Status:** Draft 11 · 19 December 2026
**Author:** Christopher Schweda
**Repo:** `cschweda/mothergopher` (monorepo)
**Domains:** `mothergopher.com` (project page), `gopher.mothergopher.com` (Gopher
server), `docs.mothergopher.com` (docs), `gopherpup.com` (web client)

---

## 1. What this is

A from-scratch Gopher server and a family of Gopher clients, built as a tribute to
the internet before the web.

- **Mother Gopher** is the server. It speaks RFC 1436 on port 70, serves a folder
  of plain files, and installs with one `docker compose up -d`.
- **Gopherpup** is the client family. The web client recreates the feel of an
  early-1990s Macintosh Gopher client in a modern dark design of its own; the
  terminal client recreates the feel of the numbered-menu UNIX client.
- **The self-host guide** lets anyone stand up their own Mother Gopher in about
  ten minutes, so the project grows gopherspace instead of just imitating it.

Everything interoperates with the real, living gopherspace: existing clients
(lynx, Bombadillo, curl) can browse a Mother Gopher server, and Gopherpup can
browse existing servers such as Floodgap.

## 2. The experience we are rebuilding

This is the north star. Every design choice below serves it.

> You see a list. You pick something. A moment passes while your computer talks
> to a machine somewhere else. Then another list appears, and it came from
> *there*. You pick again.

Three things made that feel thrilling in 1991–92, and all three must survive:

1. **Lists all the way down.** No pages, no layout, no styling. A menu leads to
   a menu leads to a document. The structure *is* the interface.
2. **The remote machine is visible.** You always knew you had left your own
   computer. Hostnames were on screen. Connections took a perceptible moment.
3. **Barebones on purpose.** Nothing decorative. The content was plain text and
   the client was a few windows and a menu bar.

**Retro feel, not retro function.** The structure and behavior are 1992. The
speed, the typography and the finish are 2026. Nothing is slowed down, nothing
is made deliberately clumsy, and there is no fake modem.

### Authenticity rules

| Rule | What it means in practice |
|---|---|
| Protocol-true | Real RFC 1436 over real TCP. No JSON API pretending to be Gopher. The web gateway only relays bytes. |
| One window per menu | In the Mac-style client, opening a folder opens a new window, and windows pile up as you travel. |
| Show the wire | Every window shows the host and port it came from. A status line narrates: "Looking up host…", "Connecting…", "Receiving…". |
| Modern speed | Menus appear as fast as the network delivers them. No artificial delay, no baud-rate effect. The status strip reports the real time taken ("received in 38 ms"). |
| The Minnesota link | The home menu always carries a "University of Minnesota" item, as menus of the era did. See 5.7. |
| Flat and plain | Hairline rules, simple line icons, no gradients, no shadows, no animation beyond a window appearing. |
| No modern conveniences that break the spell | No infinite scroll, no previews on hover, no search-as-you-type. Search is a dialog box that asks for words and returns a list. |

### Period reference (for behavior, not for copying)

The Mac client of the era is the behavioral reference: a menu bar along the
lines of File / Edit / Gopher / Setup / Recent; a "Home Gopher Server" window on
launch; folder icons for directories, document icons for text, a distinct icon
for searches, terminal sessions and phone books; double-click to open; bookmarks;
a list of recently visited menus.

**All artwork, icons and fonts must be original or openly licensed.** Do not
copy Apple's system fonts, icons or window artwork, and do not copy University
of Minnesota artwork or text. The goal is a client that *behaves* like 1992 and
*looks* like a well-made 2026 tool.

### 2.1 Visual direction: phosphor green on graph paper

This look is deliberately unlike the author's other projects, several of which
use black, red, Helvetica-style type and hard rectangles. Mother Gopher uses
none of those.

- **Dark by default.** A green-black ground, soft off-white type, and one
  phosphor-green accent that nods to old terminals. A light theme is available
  under Setup.
- **Graph paper.** The desktop, the og:image and the site backgrounds carry a
  faint engineering grid: minor lines every 30 px, major lines every 150 px.
  Windows and text sit on top of it; the grid never runs behind body text.
- **Monospaced type throughout.** One openly licensed monospaced family for
  everything: wordmarks, menus, documents, status lines. Two weights.
- **Rounded, not boxed.** Windows have 12 px corners, the selected row is a
  pill, the close control is a circle, and the brand mark is an arch.
- **Icons.** Original single-weight line icons: folder, document, search,
  terminal, phone book, image, binary, error. Always paired with text.

| Token | Value | Use |
|---|---|---|
| Ground | `#0A0F0C` | Desktop, menu bar |
| Panel | `#0F1712` | Window bodies |
| Grid minor / major | `#16241C` / `#263F30` | Graph-paper lines |
| Rule | `#24382C` | Hairlines, inactive window borders |
| Ink | `#EAF3EC` | Text, icons |
| Dim | `#8AA093` | Status lines, inactive titles |
| Phosphor | `#6EF3A5` | Selected row, front-window border, marks |

Ink on Ground, Dim on Ground and Ground on Phosphor are all chosen to clear
WCAG AA for normal text. Verify every pairing with a contrast checker during the
build.

### 2.2 Mockups

These are design mockups drawn for this document, not screenshots of any
existing program. They set the target for layout and tone.

**Gopherpup web client.** Menu bar, one window per menu, icon-and-text rows,
host and port in every status strip, the Minnesota item in the home menu.

![Gopherpup web client mockup](mockups/gopherpup-web.svg)

**Gopherpup terminal client.** Numbered menu, arrow pointer, type suffixes,
one-line key hint.

![Gopherpup terminal client mockup](mockups/gopherpup-terminal.svg)

For real period screenshots to compare against, see the TurboGopher chapter of
Adam Engst's *Internet Starter Kit for Macintosh* (tidbits.com) and the
University of Minnesota's 1993 *Internet Gopher User's Guide*. Study them for
behavior; do not copy their artwork.

### 2.3 Brand

![Mother Gopher and Gopherpup logo concepts](mockups/logo-concepts.svg)

- **The mark is an arch:** a burrow entrance reduced to one geometric shape.
- **Mother Gopher** is the large arch with a small arch cut into it: the pup
  inside the burrow.
- **Gopherpup** is the small arch alone, in phosphor green.
- **Wordmarks** are lowercase, one word, bold monospaced.
- No mascot and no cartoon gopher. In particular, nothing resembling the
  University of Minnesota's mascot.
- The same arch serves as favicon, npm avatar, terminal banner glyph and the
  menu-bar icon in the web client.

**Social card (og:image, 1200 × 630).** The mother arch with tunnels running
along the grid to three pups: terminal, web, and "yours".

![og:image](mockups/og-image.png)

## 3. Goals and non-goals

**Goals**

- A correct, safe, zero-dependency RFC 1436 server.
- Install path: Docker Compose only, with one Compose file for a fresh server
  and one for a Laravel Forge (existing nginx) server. Runs on the smallest
  DigitalOcean droplet (512 MB) from a prebuilt image.
- A web client and a terminal client that share one protocol library.
- A self-host guide good enough that a stranger can run their own server.
- Accessible by design: full keyboard operation and screen-reader support in the
  web client, despite the retro look.

**Non-goals (v1)**

- Gopher+ extensions.
- TLS or any encryption. Gopher never had it.
- CGI or executable content on the server.
- Uploads, accounts, guestbooks or anything that writes to the server.
- Gemini, Finger or other small-internet protocols.
- Any server-to-server protocol, automatic registration, or phoning home.
- A native desktop app (a Tauri wrapper is a possible later phase).

## 4. Architecture

```mermaid
flowchart LR
    subgraph clients["Clients"]
        other["lynx, curl and other Gopher clients"]
        cli["Gopherpup terminal client"]
        browser["Web browser"]
    end
    subgraph droplet["Your server"]
        proxy["HTTPS reverse proxy<br/>nginx on Forge, Caddy on a fresh server"]
        web["gopherpup-web container<br/>Nuxt app and TCP gateway"]
        mg["mothergopher container<br/>listens on 7070"]
        content[("./content<br/>read-only")]
    end
    elsewhere["Other Gopher servers"]
    other -- "TCP 70" --> mg
    cli -- "TCP 70" --> mg
    browser -- "HTTPS 443" --> proxy
    proxy -- "HTTP on loopback" --> web
    web -- "TCP on the Docker network" --> mg
    web -- "TCP 70" --> elsewhere
    cli -- "TCP 70" --> elsewhere
    mg --- content
```

Browsers cannot open raw TCP sockets, so the web client talks to a small gateway
route inside its own Nuxt server, which opens the Gopher connection and streams
the bytes back. The terminal client needs no gateway.

One web-client request, end to end:

```mermaid
sequenceDiagram
    participant B as Browser (Gopherpup)
    participant G as Gateway (Nuxt server route)
    participant S as Gopher server
    B->>G: GET /api/gopher with host, port, selector
    G->>G: Validate selector, port and rate limit
    G->>G: Resolve host and refuse private addresses
    G->>S: Open TCP connection
    G->>S: Send selector and CRLF
    S-->>G: Menu lines or file bytes
    G-->>B: Stream the same bytes
    S-->>G: Close connection
    B->>B: Parse menu with the protocol package
    B->>B: Open a new window with the list
```

### Monorepo layout (pnpm workspaces)

```
mothergopher/
├── packages/
│   ├── protocol/     # shared: item types, menu-line parse/format, gophermap
│   │                 # parser, selector validation. Zero deps. Runs in Node
│   │                 # and in the browser.
│   ├── server/       # Mother Gopher daemon. Zero deps. npm: mothergopher
│   ├── cli/          # Gopherpup terminal client. Zero deps. npm: gopherpup
│   └── registry/     # directory job: checks listed servers, writes the menu
├── apps/
│   ├── web/          # Gopherpup web client + gateway (Nuxt 4)
│   ├── site/         # docs.mothergopher.com: docs + self-host guide
│   │                 # (Nuxt 4, static)
│   └── teaser/       # mothergopher.com: single-file project page
├── registry/
│   └── servers.tsv   # the public directory of servers (edited by pull request)
├── content/          # the sample gopher hole that ships with the server
├── docker/
│   ├── server.Dockerfile
│   ├── web.Dockerfile
│   └── Caddyfile
├── docker-compose.yml          # fresh server (bundled HTTPS proxy)
├── docker-compose.forge.yml    # Forge / existing nginx
├── .env.example
└── docs/             # this document, the kickoff prompt, decision notes
```

### Stack notes

- **Server, protocol, CLI:** plain Node (current LTS, pinned in `.nvmrc` and the
  Dockerfiles), ES modules, built-ins only: `node:net`, `node:fs`, `node:path`,
  `node:readline`, `node:test`. **Zero runtime and zero dev dependencies** is a
  hard rule for these three packages.
- **Web client:** Nuxt 4 with a Nitro server route as the gateway.
  **Nuxt does not fit the server**, and **Nuxt UI does not fit the web client's
  interface**: its components would fight the windowed look. The client UI is
  hand-written components and plain CSS. Nuxt UI is fine for `apps/site`.
- **No database.** Nothing here needs one. Bookmarks and settings live in the
  browser's localStorage (web) or a dotfile (terminal).
- **Deployment:** the DigitalOcean droplet, not Netlify, for the server and the
  web client (long-lived TCP, port 70). `apps/site` is a static build served
  from a Forge site on the same droplet (see 7.8).

## 5. Mother Gopher (server)

### 5.1 Protocol behavior

- Listen on TCP. Read one line, up to CRLF. That line is the selector,
  optionally followed by TAB and a search string.
- Empty selector returns the root menu.
- Respond, then close the connection. One request per connection.
- **Menus:** one line per item:
  `<type><display>TAB<selector>TAB<host>TAB<port>CRLF`, terminated by a line
  containing a single period.
- **Text files (type 0):** send with CRLF line endings, double any leading
  period, terminate with a period line.
- **Binary files (types 9, g, I, 5):** send raw bytes and close.
- **Errors:** a type-3 menu line with a human-readable message, never a stack
  trace and never a filesystem path.

How the server handles one connection:

```mermaid
flowchart TD
    start(["Connection accepted"]) --> limit{"Under the connection limits?"}
    limit -- No --> drop["Close immediately"]
    limit -- Yes --> read["Read one line, up to CRLF, with a timeout"]
    read --> looks{"Looks like HTTP or TLS?"}
    looks -- Yes --> drop
    looks -- No --> valid{"Selector valid?<br/>length, control characters, NUL"}
    valid -- No --> err["Send a type 3 error line"]
    valid -- Yes --> search{"Search selector?"}
    search -- Yes --> results["Send results as a menu"]
    search -- No --> resolve["Resolve the real path under the content root"]
    resolve --> inside{"Inside the root and not hidden?"}
    inside -- No --> err
    inside -- Yes --> kind{"What is it?"}
    kind -- "Directory with gophermap" --> gmap["Send the gophermap as a menu"]
    kind -- "Directory without one" --> listing["Send a generated listing"]
    kind -- "Text file" --> text["Send text, then a period line"]
    kind -- "Other file" --> bin["Send raw bytes"]
    kind -- "Nothing there" --> err
    results --> done(["Log one line and close"])
    gmap --> done
    listing --> done
    text --> done
    bin --> done
    err --> done
    drop --> done
```

### 5.2 Item types supported

| Type | Meaning | v1 |
|---|---|---|
| `0` | Text file | Yes |
| `1` | Menu (directory) | Yes |
| `3` | Error | Yes (generated) |
| `7` | Search | Yes (built-in full-text search) |
| `9` | Binary file | Yes |
| `g` / `I` | GIF / other image | Yes |
| `5` | DOS binary archive | Served as binary |
| `8` | Telnet session | Pass-through in gophermaps only |
| `2` | CSO phone book | Pass-through in gophermaps only |
| `i` | Informational line | Yes (see period-correct mode) |
| `h` | HTML / URL link | Pass-through in gophermaps only |

`i` and `h` are later conventions, not part of the 1993 RFC, but every modern
client understands them and banners depend on `i`.

**Period-correct mode** (`MG_STRICT=1`, off by default): the server emits no
`i` or `h` lines, for anyone who wants a menu exactly as a 1992 client would
have received it.

### 5.3 Content model

- The content root is a directory, mounted read-only at `/content`.
- A directory with a `gophermap` file uses it as the menu. The format is
  compatible with the Gophernicus/Bucktooth convention so existing gopher holes
  can move over unchanged: lines without a TAB become info lines; lines with
  TABs are items; host and port default to this server when omitted.
- A directory without a `gophermap` gets an auto-generated listing: directories
  first, then files, alphabetical, with types inferred from extensions.
- Dotfiles and the `gophermap` file itself are never listed or served.
- Display strings are kept to 70 columns or fewer, per the RFC's advice.

### 5.4 Search (type 7)

- One built-in search endpoint, selector `/search`.
- Case-insensitive match of all query words against file names and the contents
  of text files under the content root.
- An in-memory index built at startup and rebuilt when the content directory
  changes. Capped result count (default 50).
- Results come back as an ordinary menu, which is exactly how search felt.

### 5.5 Configuration (environment variables)

| Variable | Default | Purpose |
|---|---|---|
| `MG_HOST` | *(required)* | Public hostname written into every menu line |
| `MG_PORT` | `70` | Public port written into every menu line |
| `MG_LISTEN_PORT` | `7070` | Port the process binds inside the container |
| `MG_ROOT` | `/content` | Content root |
| `MG_MAX_CONNS` | `64` | Total concurrent connections |
| `MG_MAX_CONNS_PER_IP` | `8` | Concurrent connections per client address |
| `MG_TIMEOUT_MS` | `10000` | Idle socket timeout |
| `MG_MAX_FILE_MB` | `25` | Largest file the server will send |
| `MG_STRICT` | `0` | Period-correct mode |
| `MG_BANNER` | `1` | Show the ASCII banner in the root menu |
| `MG_SERVER_INFO` | `1` | Answer the `/server-info` selector (see 8.4) |

The server refuses to start without `MG_HOST`, because a wrong hostname makes
every link in every menu point nowhere. This is the most common self-hosting
mistake and the error message should say so.

### 5.6 Security

The server is hand-written code on a public port, so this section is not
optional.

- **Selector validation:** reject selectors over 255 bytes, any control
  characters other than the single TAB separator, and any NUL byte.
- **Path containment:** resolve the selector against the content root, resolve
  symlinks, and refuse anything whose real path falls outside the root.
- **Slow and silent clients:** idle timeout on every socket; hard cap on bytes
  read before CRLF.
- **Connection limits:** global and per-address caps; excess connections are
  closed immediately.
- **Not-Gopher traffic:** HTTP verbs and TLS handshakes are recognized and
  dropped without a response.
- **Least privilege:** non-root user, read-only root filesystem, all Linux
  capabilities dropped, memory limit, read-only content mount.
- **No execution:** the server never runs a program on behalf of a request.
- **Logging:** one line per request (time, address, selector, status, bytes),
  selector truncated and escaped. Logs go to stdout for Docker.

### 5.7 Retro touches on the server side

- An ASCII banner at the top of the root menu (original art).
- A startup banner in the console in the style of an early-90s daemon.
- The shipped sample content reads like a small 1992 campus server: "About This
  Gopher", "How to Run Your Own Mother Gopher", "Search This Server",
  "University of Minnesota (the original Mother Gopher)", "All the Mother
  Gopher Servers" (the directory, see section 8), "Other Gopher Servers" (links
  to live servers). All text original.
- **The Minnesota item.** Menus of the era nearly always led back to the
  University of Minnesota. Every Mother Gopher ships with that item in its root
  menu by default. The original server is reported to be shut down, so the item
  points to a short original text file on the history, plus a link to a living
  archive of the Minnesota gopher tree (candidate: the mirror kept at
  gopher.quux.org). **Verify at build time** which hosts actually answer, and
  re-check on a schedule; a dead link here would spoil the effect.

## 6. Gopherpup (clients)

### 6.1 Shared behavior

Both clients use `packages/protocol` for parsing and share these features:

- A configurable **home server** (default: the project's public server,
  `gopher.mothergopher.com`).
- **Bookmarks** and a **Recent** list.
- "Open Another Gopher…" to connect to any host and port.
- Visible connection status and the host/port of every menu.
- Save a document to disk.
- Types handled: `0`, `1`, `3`, `7`, `9`, `g`, `I`, `i`, `h`. Types `8` and `2`
  are shown with their own icon and a polite "this needs a Telnet / phone-book
  program" message.

### 6.2 Web client (Mac-style) — the flagship

**Layout**

- A desktop surface with a menu bar across the top: **File**, **Edit**,
  **Gopher**, **Setup**, **Recent**.
- On launch, one window titled "Home Gopher Server" with the root menu.
- Opening a folder opens a **new window**, offset down and to the right of the
  last. Windows can be moved, closed and brought to the front. Each has a title
  bar (the menu's name), a list area and a status strip showing host and port.
- Each list row is an icon plus a single line of text. Original line icons:
  folder, document, search, terminal, phone book, image, binary, error.
- Text documents open in a plain monospaced text window.
- Search items open a small dialog: a prompt, a text field, OK and Cancel.

**Interaction**

- Single click selects a row; double-click or Return opens it.
- Arrow keys move the selection. Cmd/Ctrl-W closes the front window.
- **Gopher** menu: Open Another Gopher…, Set Bookmark, Show Bookmarks, Home.
- **Setup** menu: Home server, theme (dark or light), window stacking.
- **Recent** menu: the last 20 menus visited.

**The feeling of distance**

- The status strip names the host and port and reports the real round-trip
  time. On a fast link this is a flicker; that is fine.
- A menu from a different server than the previous window is flagged in the
  status strip ("now talking to gopher.floodgap.com"), so crossing from one
  machine to another is always noticed.
- No artificial delays of any kind.

**Accessibility (required, not a later pass)**

- Every action available from the keyboard; the menu bar follows the standard
  menubar keyboard pattern.
- Menu windows are real lists with proper roles and labels; icons have text
  equivalents ("Folder", "Document", "Search").
- Status messages are announced politely to screen readers.
- Real text everywhere, never text baked into images. Both themes must meet
  WCAG AA contrast, and selection is never signalled by color alone (the
  selected row also carries the focus outline and the selected state).
- Honors reduced-motion preferences.
- On small screens, windows become a single full-width stack with a back
  control. The spirit is kept, the overlap is dropped.

**The gateway (`/api/gopher`)**

- Input: host, port, selector, item type, optional search string.
- Opens the TCP connection, streams the raw response back to the browser.
- It must not become an open relay:
  - Resolve the hostname first, then refuse loopback, private, link-local and
    metadata address ranges (the configured home server is the one exception).
  - Allowed ports: 70 plus an allowlist of common alternate Gopher ports,
    configurable. Never 25, 22, 80, 443 or other well-known service ports.
  - Per-visitor rate limit, response size cap, connect and idle timeouts.
  - Selector validation identical to the server's.
- The gateway relays bytes and nothing else. Parsing happens in the browser with
  `packages/protocol`, so the client is doing real Gopher.

### 6.3 Terminal client

- Launch with `npx gopherpup` or `gopherpup gopher.example.com`.
- Full-screen numbered menu in the style of the UNIX client: a title line, a
  numbered list, an arrow marking the current item, a suffix showing each item's
  kind (`/` for menus, `<?>` for searches), and a one-line key hint at the
  bottom.
- Keys: arrows or `j`/`k` to move, Return or right-arrow to open, `u` or
  left-arrow to go back, a number plus Return to jump, `o` to open another
  server, `a` to add a bookmark, `v` to view bookmarks, `s` to save, `q` to
  quit.
- Text documents open in a built-in pager.
- Raw ANSI escape codes and `node:readline` only. Works in an 80×24 terminal.
- Talks directly to port 70. No gateway.

## 7. Install and deployment

Mother Gopher has one supported install method, Docker Compose, and two
supported server situations:

- **Path A: a fresh Linux server** with nothing on it.
- **Path B: a Laravel Forge-provisioned server** that already runs nginx and
  other sites.

Each path has its own Compose file. The server container is identical in both;
the difference is who terminates HTTPS for the web client.

Which file to use:

```mermaid
flowchart TD
    q1{"Does the server already run nginx<br/>or another web server on 80 and 443?"}
    q1 -- "Yes, for example Laravel Forge" --> forge["Path B<br/>docker-compose.forge.yml"]
    q1 -- "No, it is a fresh server" --> fresh["Path A<br/>docker-compose.yml"]
    forge --> q2{"Want the web client?"}
    fresh --> q3{"Want the web client?"}
    q2 -- No --> f1["docker compose up -d<br/>Open port 70"]
    q2 -- Yes --> f2["Add the web profile<br/>Create a Forge site and certificate<br/>Proxy nginx to 127.0.0.1:3070"]
    q3 -- No --> a1["docker compose up -d<br/>Open ports 22 and 70"]
    q3 -- Yes --> a2["Add the web profile<br/>Open ports 22, 70, 80 and 443<br/>Caddy handles HTTPS"]
```

### 7.1 Why Docker, and what "bare metal" would involve

To be accurate: Mother Gopher **can** run without Docker. It is a zero-dependency
Node program, and `node packages/server/src/index.js` works on any machine with
a current Node. Docker is the only *supported and documented* path for these
reasons:

| Concern | With Docker | On the bare host |
|---|---|---|
| Port 70 is privileged (below 1024) | Container binds 7070; Docker maps 70 to it. Nothing runs as root. | Needs `setcap` on the Node binary (which then applies to every Node program on the box and is lost on each Node upgrade), a firewall redirect, or a systemd socket unit. |
| Isolation of hand-written network code | Read-only filesystem, no capabilities, memory cap, non-root user, only `./content` visible. A bug cannot read the rest of the server. | You build the equivalent by hand with a dedicated user and a hardened systemd unit. Easy to get subtly wrong. |
| Node version | Baked into the image. | You install and maintain Node. On a Forge server, that Node is shared with other apps and may be upgraded under you. |
| Same on every host | One tested image runs the same on Forge and non-Forge servers. | Every distribution and every existing setup is its own case. |
| Updates and rollback | `docker compose pull && docker compose up -d`; roll back by pinning the previous tag. | Git pull, restart, hope. |
| Support burden | One path to document and debug. | Many. |

So the honest statement for the guide is: **Docker is required for the supported
install, not for the software to function.** A short "Running without Docker
(unsupported)" appendix may describe the systemd route for people who insist,
with a clear warning that they own the hardening.

### 7.2 Requirements

**Server only (Mother Gopher alone)**

| | Minimum | Recommended | Why |
|---|---|---|---|
| CPU | 1 shared vCPU | 1 shared vCPU | Each request is one short line in and a small text response out. |
| Memory | 512 MB plus a 1 GB swap file | 1 GB | The server idles in tens of megabytes; the Docker daemon and the OS take most of the rest. Swap protects against the out-of-memory killer during OS updates. |
| Disk | 10 GB | 25 GB | OS, Docker, one small image, your content. More only if you host large files. |
| OS | 64-bit Linux with a kernel Docker supports; Ubuntu LTS assumed in the guide | Current Ubuntu LTS | The guide's commands are written for Ubuntu. |
| Software | Docker Engine with the Compose v2 plugin | Same | Installed from Docker's own repository, not the distribution's older package. |
| Network | Public IPv4 address; inbound TCP 70 | Add IPv6 | Port 70 is where clients and crawlers look. |
| DNS | One hostname pointing at the server | Same | The hostname is written into every menu line (`MG_HOST`). |
| Image | Pull the prebuilt image | Same | Building on a 512 MB machine can run out of memory. |

**Server plus the Gopherpup web client**

| | Minimum | Recommended | Why |
|---|---|---|---|
| Memory | 1 GB plus swap | 2 GB | Adds a Nuxt server process and, on Path A, a small reverse proxy. |
| Network | Inbound TCP 70, 80 and 443 | Same | 80 and 443 serve the web client over HTTPS. |
| DNS | Two hostnames (gopher host, web client host) | Same | They can share one IP address. |

**On a Forge server**, add these figures to what the server already uses. A
Forge box running nginx, PHP and a database for other sites should have at
least 2 GB of memory before Mother Gopher and the web client are added.

All memory figures are estimates to be confirmed by measurement in Phase 3.

### 7.3 The two Compose files

| | `docker-compose.yml` | `docker-compose.forge.yml` |
|---|---|---|
| For | A fresh server (Path A) | A Forge server, or any server that already runs nginx (Path B) |
| Mother Gopher | Published on port 70 | Published on port 70 |
| Web client | Optional, behind the bundled proxy | Optional, bound to `127.0.0.1:3070` only |
| HTTPS | Bundled Caddy container gets and renews certificates automatically | The host's existing nginx; Forge issues the certificate |
| Ports 80 and 443 | Taken by the Caddy container | **Not touched.** They belong to the host's nginx. |
| Web client is opt-in via | `--profile web` | `--profile web` |

Running `docker-compose.yml` with the `web` profile on a Forge server would
fail, because nginx already holds ports 80 and 443. That is the reason for the
second file.

How traffic reaches the containers on each path:

```mermaid
flowchart LR
    net(["Internet"])
    subgraph A["Path A: fresh server"]
        a70["port 70"] --> amg["mothergopher"]
        a443["ports 80 and 443"] --> acaddy["caddy container"]
        acaddy --> aweb["gopherpup-web"]
        aweb --> amg
    end
    subgraph B["Path B: Forge server"]
        b70["port 70"] --> bmg["mothergopher"]
        b443["ports 80 and 443"] --> bnginx["host nginx, managed by Forge"]
        bnginx -- "127.0.0.1:3070" --> bweb["gopherpup-web"]
        bnginx --> bother["your other Forge sites"]
        bweb --> bmg
    end
    net --> a70
    net --> a443
    net --> b70
    net --> b443
```

Shared settings live in one `.env` file read by both:

```dotenv
MG_HOST=gopher.example.com      # public Gopher hostname (required)
MG_PORT=70                      # public Gopher port
MG_UID=1000                     # owner of ./content on the host (id -u)
MG_GID=1000                     # group of ./content on the host (id -g)
GP_DOMAIN=pup.example.com       # web client hostname (web profile only)
```

**`docker-compose.yml` (fresh server)**

```yaml
services:
  mothergopher:
    image: ghcr.io/cschweda/mothergopher:latest
    ports:
      - "70:7070"
    environment:
      MG_HOST: ${MG_HOST:?Set MG_HOST to your public Gopher hostname}
      MG_PORT: ${MG_PORT:-70}
    volumes:
      - ./content:/content:ro
    read_only: true
    user: "${MG_UID:-1000}:${MG_GID:-1000}"
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
    mem_limit: 128m
    cpus: "0.50"
    pids_limit: 64
    healthcheck:
      test: ["CMD", "node", "/app/healthcheck.js"]   # requests the root menu
      interval: 30s
      timeout: 5s
      retries: 3
    logging:
      driver: json-file
      options: { max-size: "10m", max-file: "3" }
    restart: unless-stopped

  gopherpup-web:
    profiles: [web]
    image: ghcr.io/cschweda/gopherpup-web:latest
    environment:
      GP_HOME_PUBLIC: ${MG_HOST}:${MG_PORT:-70}
      GP_HOME_INTERNAL: mothergopher:7070
      GP_TRUST_PROXY: "1"
    read_only: true
    tmpfs: [/tmp]
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
    mem_limit: 256m
    restart: unless-stopped

  caddy:
    profiles: [web]
    image: caddy:2
    ports:
      - "80:80"
      - "443:443"
    environment:
      GP_DOMAIN: ${GP_DOMAIN:-}
    volumes:
      - ./docker/Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
      - caddy_config:/config
    restart: unless-stopped

volumes:
  caddy_data:
  caddy_config:
```

```
# docker/Caddyfile
{$GP_DOMAIN} {
    reverse_proxy gopherpup-web:3000 {
        flush_interval -1
    }
}
```

**`docker-compose.forge.yml` (Forge or existing nginx)**

```yaml
services:
  mothergopher:
    image: ghcr.io/cschweda/mothergopher:latest
    ports:
      - "70:7070"
    environment:
      MG_HOST: ${MG_HOST:?Set MG_HOST to your public Gopher hostname}
      MG_PORT: ${MG_PORT:-70}
    volumes:
      - ./content:/content:ro
    read_only: true
    user: "${MG_UID:-1000}:${MG_GID:-1000}"
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
    mem_limit: 128m
    cpus: "0.50"
    pids_limit: 64
    healthcheck:
      test: ["CMD", "node", "/app/healthcheck.js"]   # requests the root menu
      interval: 30s
      timeout: 5s
      retries: 3
    logging:
      driver: json-file
      options: { max-size: "10m", max-file: "3" }
    restart: unless-stopped

  gopherpup-web:
    profiles: [web]
    image: ghcr.io/cschweda/gopherpup-web:latest
    ports:
      - "127.0.0.1:3070:3000"     # loopback only; nginx proxies to this
    environment:
      GP_HOME_PUBLIC: ${MG_HOST}:${MG_PORT:-70}
      GP_HOME_INTERNAL: mothergopher:7070
      GP_TRUST_PROXY: "1"
    read_only: true
    tmpfs: [/tmp]
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
    mem_limit: 256m
    restart: unless-stopped
```

Notes that apply to both files:

- `GP_HOME_PUBLIC` and `GP_HOME_INTERNAL` let the web gateway reach the home
  server over the private Docker network even though menu lines carry the
  public hostname. Without this, every request to the home server would leave
  the machine and come back in.
- `GP_TRUST_PROXY` tells the gateway to read the visitor's address from the
  proxy's forwarding header, which the per-visitor rate limit depends on. The
  gateway must accept that header only from the proxy, never from the open
  internet.
- The two files are meant to be kept in step. A CI check should fail if the
  `mothergopher` service differs between them.

### 7.4 Path A: a fresh Linux server

Written for a new Ubuntu LTS droplet. Run as root once, then as your own user.

1. **Create the server** and point DNS at it: one record for the Gopher host,
   and a second for the web client if you want it.
2. **Create a non-root user** with sudo and your SSH key; disable password and
   root SSH logins.
3. **Add swap** on machines with 1 GB of memory or less (a 1 GB swap file).
4. **Turn on automatic security updates** (`unattended-upgrades`).
5. **Firewall:** `ufw default deny incoming`, then allow 22 and 70, plus 80 and
   443 if you are running the web client. Enable ufw. Read 7.6 before trusting
   it.
6. **Install Docker Engine and the Compose plugin** from Docker's official
   repository. Add your user to the `docker` group, knowing that membership is
   equivalent to root on that machine.
7. **Get the files:**
   ```bash
   mkdir ~/mothergopher && cd ~/mothergopher
   curl -fsSLO https://mothergopher.com/install/docker-compose.yml
   curl -fsSLO https://mothergopher.com/install/env.example && mv env.example .env
   mkdir -p content docker
   ```
8. **Edit `.env`:** set `MG_HOST`; set `MG_UID` and `MG_GID` from `id -u` and
   `id -g`.
9. **Start it:**
   ```bash
   docker compose up -d                  # server only
   docker compose --profile web up -d    # server + web client + HTTPS
   ```
10. **Test** from another machine: `curl gopher://your-host/` or
    `npx gopherpup your-host`.
11. **Add content:** put files in `./content` and, optionally, a `gophermap`.

### 7.5 Path B: a Laravel Forge-provisioned server

Forge manages nginx, certificates, the firewall rules it created, and the
`forge` user. It does not manage Docker; you install and run that yourself over
SSH. Menu names in the Forge dashboard change over time, so the guide describes
what to do and links to Forge's own documentation for where to click.

1. **Check headroom.** `free -h` on the server. See 7.2.
2. **DNS:** point the Gopher hostname, and the web client hostname if wanted,
   at the server.
3. **Install Docker Engine and the Compose plugin** over SSH, from Docker's
   official repository, using the sudo password Forge issued when the server was
   provisioned.
4. **Decide how `forge` runs Docker.** Either add `forge` to the `docker` group
   (convenient, and equivalent to giving that user root) or run Compose with
   `sudo`. On a shared server the second is the cautious choice.
5. **Open port 70 in Forge's firewall settings** as an allow rule for TCP 70
   from any address. Docker will open the port regardless (see 7.6), but the
   rule keeps Forge's dashboard an honest record of what is exposed.
6. **Get the files** into a directory outside any Forge site:
   ```bash
   mkdir /home/forge/mothergopher && cd /home/forge/mothergopher
   curl -fsSL https://mothergopher.com/install/docker-compose.forge.yml -o docker-compose.yml
   curl -fsSLO https://mothergopher.com/install/env.example && mv env.example .env
   mkdir -p content
   ```
   Saving the Forge file under the default name means plain `docker compose`
   commands work in that directory.
7. **Edit `.env`:** set `MG_HOST`; set `MG_UID` and `MG_GID` from `id -u forge`
   and `id -g forge`.
8. **Start the server:** `docker compose up -d`. Test with
   `curl gopher://your-host/` from another machine.

**Adding the web client on Forge**

9. **Create a site in Forge** for the web client's hostname. Any site type that
   gives you an editable nginx configuration works; no PHP or repository is
   needed.
10. **Issue a certificate** for it through Forge.
11. **Start the web container:** `docker compose --profile web up -d`. It
    listens on `127.0.0.1:3070` only.
12. **Edit the site's nginx configuration in Forge** and replace the main
    `location /` block with:
    ```nginx
    location / {
        proxy_pass http://127.0.0.1:3070;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_buffering off;        # let menus stream through as they arrive
        proxy_read_timeout 60s;
    }
    ```
    Leave Forge's certificate and include lines as they are. Reload nginx from
    Forge.
13. **Do not** add a Forge deployment script, daemon or scheduler entry for
    this. Docker's restart policy keeps the containers running across reboots.

**What not to do on a Forge server**

- Do not run the fresh-server Compose file with the `web` profile. Its proxy
  needs ports 80 and 443, which nginx holds.
- Do not publish the web container on `0.0.0.0`. Loopback only.
- Do not edit ufw by hand for this. Rules made outside Forge do not appear in
  its dashboard.
- Do not put the project inside a Forge site directory, where a site deployment
  could overwrite it.

### 7.6 Firewalls and Docker

This catches people on both paths, so the guide gives it its own page.

- Docker publishes ports by writing its own packet-filter rules. Traffic to a
  published container port does not pass through the rules ufw manages, so
  **a published port is reachable even if ufw says it is denied.**
- Consequences for this project:
  - Port 70 is open as soon as the container starts, with or without a ufw or
    Forge rule.
  - Anything published without an address (`"3070:3000"`) is open to the world.
    Always write the loopback address (`"127.0.0.1:3070:3000"`) for ports meant
    only for a local proxy.
- A provider-level firewall (DigitalOcean's cloud firewall) sits in front of the
  machine and does apply to Docker's ports. If you use one, port 70 must be
  allowed there too.
- Verify from outside, not from the server:
  `nc -zv your-host 70` and `nc -zv your-host 3070`. The first should connect;
  the second should not.
- `docker ps --format '{{.Names}}\t{{.Ports}}'` shows exactly what is published.

### 7.7 Operating it

| Task | Command (run in the project directory) |
|---|---|
| Update | `docker compose pull && docker compose up -d` |
| Roll back | Pin the previous image tag in the Compose file, then `up -d` |
| Logs | `docker compose logs -f mothergopher` |
| Restart | `docker compose restart mothergopher` |
| Stop | `docker compose down` |
| Back up | Copy `./content` and `.env`. Nothing else holds state. |

**Is an open port 70 safe?** The port is not the risk; the program answering
on it is. The exposure is the same kind as ports 80 and 443, with a much
smaller program behind it. What limits the damage if the server has a bug:

- It can only read `./content`, which is public by definition.
- It cannot write anywhere, run programs, or gain privileges.
- CPU, memory and process caps stop it from starving the other sites on a
  shared droplet.

The larger risk in this project is the **web gateway**, not port 70, because a
careless gateway can be used to reach other machines. Its rules in 6.2 matter
more than anything in this section.

**Monitoring (small, and enough)**

| What | How | Why |
|---|---|---|
| Is the server answering? | An external port check on `gopher.mothergopher.com:70` from an uptime service | Catches a crashed container, a firewall change, or a DNS mistake |
| Is it healthy? | The container health check above; `docker ps` shows the state | Catches a hung process that still holds the port open |
| Is the droplet under strain? | The hosting provider's CPU, memory and bandwidth alerts | Catches abuse or a runaway process |
| Is the web client up? | An HTTPS check on `gopherpup.com` | Standard web monitoring |
| What is hitting it? | `docker compose logs mothergopher`, skimmed now and then | Mostly scanner noise; look for one address making thousands of requests |

Not needed for v1: intrusion detection, log shipping, or automatic IP banning.
The server's own per-address limits cover the abuse that is likely.

**Upkeep**

- Keep automatic OS security updates on, and update Docker with the OS.
- Pull new Mother Gopher images when they are released.
- Re-run the outside-in port check (7.6) after any firewall or Compose change.

- Publish images with version tags as well as `latest`, and recommend pinning a
  version in the guide.
- The guide also covers: everything published is public and will be indexed by
  Gopher search crawlers; and how to get listed in existing server directories.

### 7.8 The reference deployment

The project's own public instance uses **Path B**, on the author's existing
Forge-provisioned DigitalOcean droplet. Each hostname has one job.

| Address | Port | What it is | How it is served |
|---|---|---|---|
| `https://mothergopher.com` | 443 | Project home: the one-page teaser now, the permanent "about" page after launch | Forge static site (or Netlify; it is a single static page) |
| `gopher.mothergopher.com` | 70 | The Gopher server | `mothergopher` container. **Not an nginx site.** |
| `https://docs.mothergopher.com` | 443 | Documentation and the self-host guide | Forge static site built from `apps/site` |
| `https://gopherpup.com` | 443 | The web client | Forge site proxying to `127.0.0.1:3070` |

```mermaid
flowchart LR
    v(["Visitor"])
    subgraph forge["Forge droplet"]
        nginx["nginx, managed by Forge"]
        s1["Site 1: mothergopher.com<br/>static teaser page"]
        s2["Site 2: docs.mothergopher.com<br/>static docs"]
        s3["Site 3: gopherpup.com<br/>reverse proxy"]
        web["gopherpup-web container<br/>127.0.0.1:3070"]
        mg["mothergopher container<br/>port 70"]
    end
    v -- "browser, 443" --> nginx
    nginx --> s1
    nginx --> s2
    nginx --> s3
    s3 --> web
    web --> mg
    v -- "Gopher client, gopher.mothergopher.com:70" --> mg
```

**Three Forge sites, three nginx configurations:**

1. `mothergopher.com`: static files (the teaser's `index.html` and
   `og-image.png`). Forge's default static-site configuration, unchanged.
2. `docs.mothergopher.com`: static files (the built docs). Also unchanged.
3. `gopherpup.com`: the reverse-proxy `location /` block from 7.5.

**The Gopher server is not a fourth site.** nginx only handles web traffic on
ports 80 and 443. Port 70 goes straight to the container, so
`gopher.mothergopher.com` needs a DNS record and `MG_HOST=gopher.mothergopher.com`,
and nothing in Forge beyond the port 70 firewall rule.

- **Optional fourth site:** a Forge site for `gopher.mothergopher.com` that only
  redirects to `https://mothergopher.com`. Without it, someone who opens that
  hostname in a browser lands on nginx's default site. Worth the two minutes.
- **Why `gopher.`:** it is how Gopher hosts were named in the era, and it tells
  a visitor which protocol to use.
- **`MG_HOST` is effectively permanent.** Other people's bookmarks and menus
  will point at it, so changing it later breaks their links. Choose once,
  before launch.
- Because the bare domain serves only web traffic in this layout, the teaser
  can live on Netlify or on Forge with no effect on the Gopher server.
- Images are built in GitHub Actions and pushed to GHCR; the droplet only
  pulls. The docs site is built in the same workflow and deployed to its Forge
  site.
- Path A is tested on a throwaway 512 MB droplet before each release, since the
  author does not run it day to day.

## 8. The network of Mother Gophers

### 8.1 How servers relate

Gopher has no server-to-server protocol, and Mother Gopher does not add one.
Servers never talk to each other. The network is made of links: every menu line
names a host and a port, so any menu can point at any server.

Three rules follow from that and are not negotiable:

1. **No server depends on another.** A Mother Gopher runs fully on its own. If
   the project's own server disappears, every other server keeps working.
2. **Nothing phones home.** A server never reports its existence, its address
   or its usage to anyone unless its owner takes an explicit step.
3. **Registration is optional.** Being listed is a courtesy, not a requirement.

```mermaid
flowchart LR
    prime["gopher.mothergopher.com<br/>keeps the directory"]
    a["Server A"]
    b["Server B"]
    c["Server C"]
    f["Floodgap, SDF and the<br/>rest of gopherspace"]
    a -- "default link" --> prime
    b -- "default link" --> prime
    c -- "default link" --> prime
    prime -- "directory entry" --> a
    prime -- "directory entry" --> b
    prime -- "directory entry" --> c
    a -. "owner's own link" .-> b
    c -. "owner's own link" .-> f
    prime -. "Other Gopher Servers" .-> f
```

Solid lines are what ships by default; dotted lines are links owners add
themselves.

### 8.2 Discovery in the first release: a directory

The project's server, `gopher.mothergopher.com`, publishes a menu titled
"All the Mother Gopher Servers", in the spirit of the master list the
University of Minnesota once kept.

**The registry is a plain file in the repository:** `registry/servers.tsv`,
one server per line.

| Column | Example | Notes |
|---|---|---|
| Host | `gopher.example.com` | Required |
| Port | `70` | Required |
| Name | `Example Gopher` | Required, 60 characters or fewer |
| Description | `Recipes and local history` | Optional, 70 characters or fewer |
| Added | `2026-12-01` | Set by the maintainer on merge |

No personal details are collected. An owner who wants to be contactable can say
so in their own server's content.

```mermaid
flowchart TD
    owner(["Someone runs their own Mother Gopher"]) --> pr["Adds one line to registry/servers.tsv<br/>by pull request"]
    pr --> ci{"CI connects to their server on its Gopher port.<br/>Valid menu returned?"}
    ci -- No --> fix["Pull request fails with the reason"]
    ci -- Yes --> review["Maintainer reviews and merges"]
    review --> sync["Registry job on the directory server<br/>reads the file and checks every entry daily"]
    sync --> menu["Writes the menu<br/>All the Mother Gopher Servers"]
    menu --> everyone(["Every Mother Gopher links to that menu by default"])
    sync -- "Entry stops answering" --> flag["Marked not responding, then removed after 30 days"]
```

- **Getting listed** is a pull request that adds one line. Continuous
  integration connects to the server and confirms it returns a valid Gopher
  menu. A human merges.
- **Getting unlisted** is a pull request that removes the line, or an issue
  asking for removal. Always honored.
- **Staying listed** depends on answering. The registry job checks every entry
  once a day. A server that stops answering is marked "not responding" in the
  menu, and removed from the menu after 30 days. Its line stays in the file,
  so it returns automatically if it comes back.
- **Any Gopher server may be listed**, not only Mother Gopher. Entries running
  Mother Gopher are noted as such (see 8.4).
- **Moderation.** The maintainer may decline or remove an entry. The directory
  links to servers; it does not vouch for their content, and the menu says so.

**The registry job** is a small zero-dependency Node script
(`packages/registry`) that runs as an extra container on the directory server
only, enabled with a Compose profile:

```yaml
  registry:
    profiles: [directory]
    image: ghcr.io/cschweda/mothergopher-registry:latest
    environment:
      REG_SOURCE: https://raw.githubusercontent.com/cschweda/mothergopher/main/registry/servers.tsv
      REG_OUTPUT: /content/servers/gophermap
      REG_INTERVAL_HOURS: "24"
    volumes:
      - ./content/servers:/content/servers     # the only writable path
    read_only: true
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
    mem_limit: 64m
    restart: unless-stopped
```

- It fetches the file, connects to each entry on its Gopher port with a short
  timeout, and writes one gophermap. The server container picks the file up
  like any other content.
- It is the only component that writes into the content folder, and only into
  one subfolder. The server itself stays read-only.
- It connects only to hosts in the reviewed file, on the listed port, and never
  to private or loopback addresses.
- **Anyone can run a directory.** The job takes its source file from a setting,
  so another community can keep its own list with the same tool. The project's
  directory is the default, not the only one.

### 8.3 The default link

The sample content that ships with every server includes one item in the root
menu:

```
1All the Mother Gopher Servers	/servers	gopher.mothergopher.com	70
```

- It is an ordinary line in an ordinary gophermap. Owners can edit or delete
  it.
- It is a link, so nothing is sent to the project's server unless a visitor
  chooses the item.
- Together with the University of Minnesota item (5.7) and "Other Gopher
  Servers", it means a new server is connected to the rest of gopherspace from
  its first start.

### 8.4 Identifying a Mother Gopher

The server answers one built-in selector, `/server-info`, with a short text
file:

```
software: Mother Gopher
version: 1.0.0
host: gopher.example.com
port: 70
```

- The registry job reads it to label entries that run Mother Gopher.
- It contains nothing that is not already public. An owner who prefers not to
  reveal the version can turn it off with `MG_SERVER_INFO=0`.

### 8.5 The wider gopherspace

Mother Gopher servers are ordinary Gopher servers, so the existing network is
open to them. The self-host guide explains how to ask for a listing in the
long-running public server directories and how existing Gopher search crawlers
find new servers. This matters more than the project's own directory: it makes
a server findable by every Gopher client, not only Gopherpup.

### 8.6 Later: opt-in announce (not in the first release)

If pull requests become a barrier, a server could announce itself over Gopher:

- The directory server offers a search item, "Add Your Server". The owner
  enters `host port`, from any Gopher client.
- The directory server connects back to that host and port, confirms a valid
  menu and a matching `/server-info`, and places the entry in a **pending**
  list for human review. Nothing is published automatically.
- Guard rails: public addresses only, Gopher ports only, one attempt per
  address per hour, a global daily cap, and a hard timeout.

This is deferred because it makes the directory server open connections to
addresses supplied by strangers, which is exactly the behavior the web gateway
is built to restrict.

### 8.7 Considered and not planned

| Idea | Why not |
|---|---|
| Automatic registration on first start | Phones home without the owner choosing to. |
| Required registration | Makes every server depend on one machine and one person. |
| Servers exchanging peer lists | A real protocol to design and defend against spam, for little gain at this size. |
| The project running its own crawler | Existing Gopher search already crawls gopherspace. |

## 9. Testing

- **Protocol package:** unit tests for parse/format round-trips, gophermap
  parsing, selector validation. Golden files for known-good menus.
- **Server:** integration tests that start the server on a random port and talk
  to it over real sockets. A dedicated hostile-input suite: traversal attempts,
  oversized selectors, NUL bytes, HTTP and TLS openers, connections that never
  send, connection floods.
- **Interop:** scripted checks with `curl gopher://` and lynx against the
  server; Gopherpup against at least two long-running public servers.
- **Web client:** component tests for list and window behavior; automated
  accessibility checks; manual screen-reader pass (NVDA and VoiceOver).
- **Terminal client:** rendering snapshot tests at 80×24.
- All packages use `node:test`. The web app may use Vitest.

## 10. Phases

| Phase | Deliverable | Done when |
|---|---|---|
| 0 | Monorepo scaffold, CI, lint, licenses | `pnpm test` runs green on an empty suite |
| 1 | `packages/protocol` | Parse/format/validate fully tested |
| 2 | `packages/server` + sample content | `curl gopher://localhost:7070/` browses the sample hole; hostile-input suite passes |
| 3 | Docker images, both Compose files, deploy to the Forge droplet, Path A test on a throwaway droplet | Public server answers on port 70; both paths verified from outside |
| 4 | `packages/cli` (terminal Gopherpup) | `npx gopherpup` browses the public server and Floodgap |
| 5 | `apps/web` (Gopherpup web) + gateway | Windows, icons, bookmarks, search, dark and light themes, accessibility pass |
| 6 | `apps/site` + self-host guide; `packages/registry` and the directory | A tester who has never run a Gopher server gets one running from the guide alone, and gets it listed by pull request |
| 7 | Launch | Listed in public Gopher directories; README and screenshots done |

Phases 1–3 are the minimum useful release: a real server in real gopherspace.

## 11. Decisions made

1. Write the server from scratch; do not wrap an existing daemon.
2. Node with zero dependencies for server, protocol and CLI.
3. Docker Compose is the only supported install path, with two Compose files:
   fresh server and Forge/existing nginx. The software can run without Docker,
   but that route is unsupported. `node` directly remains for local development.
4. Names: Mother Gopher (server and project), Gopherpup (clients).
5. No encryption, no Gopher+, no executable content in v1.
6. The Mac-style web client is the flagship; the terminal client ships first
   because it is simpler and proves the protocol package.
7. All artwork and fonts are original or openly licensed. The project itself
   is MIT licensed.
8. Retro feel, modern function: no artificial slowness anywhere.
9. Visual language: phosphor green on a dark graph-paper ground, monospaced
   type, rounded shapes. Dark by default, with a light theme. Intentionally
   unlike the author's other projects.
10. Every root menu carries a University of Minnesota item by default.
11. The network is links only. A directory of servers is kept as a file in the
    repository and published as a menu; listing is optional and by pull
    request. Nothing phones home, and no server depends on another.

## 12. Open questions

1. ~~License.~~ Decided: MIT (see `LICENSE`).
2. **Font.** Pick one openly licensed monospaced family (candidates: JetBrains
   Mono, IBM Plex Mono) and verify its license permits redistribution.
3. **Naming check.** 1993-era University of Minnesota documentation described
   "Internet Gopher" as its trademark. Today "gopher" is used freely by many
   projects, but a quick check before launch is prudent. Not legal advice.
4. **Alternate-port allowlist** for the gateway: which ports beyond 70?
5. **IPv6.** Listen on both stacks from day one, or v4 only for v1?
6. **Minnesota link target.** Which living archive is the best destination,
   and is anything still answering at the university's own hostnames?
7. **npm names.** Claim `mothergopher` and `gopherpup` unscoped, or publish
   under a scope?

## 13. Background sources

- RFC 1436, "The Internet Gopher Protocol" (March 1993).
- TurboGopher help text and announcement (University of Minnesota, 1992),
  archived at discmaster.textfiles.com.
- "The Internet Gopher from Minnesota", abortretry.fail.
- Adam Engst, *Internet Starter Kit for Macintosh*, TurboGopher chapter,
  tidbits.com.

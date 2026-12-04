# Chisel Tunnel Command Builder

### 🔗 [Open the live tool](https://mr-tomr.github.io/chisel-command-builder/)

A single-file, client-side HTML tool for learning and practicing **Chisel** tunnel setup. Enter your lab's operator/pivot details and it generates the full, ordered command sequence — server, client, proxy/forward configuration, verification, example tool usage, and cleanup — plus a plain-English "steps taken" narrative you can download and drop straight into a lab report.

No build step, no dependencies, no server. It's one HTML file with inline CSS/JS that runs entirely in the browser.

> **Heads up:** clicking the `index.html` link from the GitHub file browser (github.com) will **not** run the page — GitHub only shows HTML files as source code, it doesn't execute them. Use the live link above (GitHub Pages), or download the file and open it locally.

## Enabling GitHub Pages (already done for this repo)

Pages is deployed from `main` / root, and the repo's **Website** link (top of the repo page) points at the live URL above. If you fork this repo, re-enable it under **Settings → Pages → Deploy from a branch → `main` → `/ (root)`** — because the file is named `index.html`, the resulting `https://<username>.github.io/<repo>/` URL loads it directly with no filename needed.

## Running it without GitHub Pages

Just download `index.html` and open it in any modern browser (double-click it, or drag it into a browser window). Everything runs client-side — nothing is sent to a server, and no internet connection is required after the page loads.

## What it does

1. **Collects your lab topology** — tunnel mode, operator OS, pivot OS, operator IP, Chisel port, pivot IP, pivot's internal IP, remote network(s) in CIDR, optional auth credentials and pinned fingerprint, SOCKS/forward ports, a validation target/port, and paths to the `chisel` server/client binaries.
2. **Validates input** — IPv4 addresses, CIDR ranges, port ranges, `user:pass` auth syntax, and fingerprint format are checked client-side before anything is generated, with inline error messages.
3. **Generates the full command sequence**, tailored to your chosen tunnel mode and operator/pivot OS combination:
   - Start the Chisel server (on the operator for reverse modes, or on the pivot for forward mode)
   - Start the Chisel client on the other end, with `--auth` / `--fingerprint` flags applied automatically when configured
   - Configure the operator-side proxy (proxychains SOCKS5 listener) or use the forwarded local port directly
   - Verify the tunnel came up (client/server console output, local listener check)
   - Test connectivity to a target through the tunnel
   - Example tool usage once routing is confirmed (proxychains + nmap/curl/nc, or SOCKS-aware/PowerShell equivalents on Windows)
   - Cleanup commands to tear everything back down
4. **"Load Example"** fills in a complete, valid sample lab configuration so you can see the tool work end-to-end before typing your own values.
5. **"Download Steps Taken"** exports a narrative `.txt` report (dated filename) describing what was done in plain prose plus a configuration summary — meant to be pasted straight into an assessment report.
6. Every generated command block is prefixed with a `# Run on <host> (<ip>)` line (or `REM ...` on Windows) and each step title names the host, so it is unambiguous where each command belongs.
7. Every generated command block has a **Copy** button and a **Done** checkbox, with a sticky progress bar tracking how many of the steps you've completed.

## Tunnel modes

| Mode | Server runs on | Client runs on | Use case |
|---|---|---|---|
| Reverse SOCKS proxy | Operator | Pivot (dials out) | Pivot is behind NAT/firewall and must connect out to the operator; gives the operator a full SOCKS5 proxy into the remote network |
| Reverse single port forward | Operator | Pivot (dials out) | Same NAT/firewall constraint, but only a single remote service needs to be reached |
| Forward SOCKS proxy | Pivot | Operator | Operator can already reach the pivot directly; operator's client requests the SOCKS5 proxy |

Auth (`--auth user:pass`) and fingerprint pinning (`--fingerprint`) are optional and, when set, are applied to both server and client commands automatically.

## Why this is safe to run

This is a **static, offline-first HTML page** — there is no backend, no analytics, no external script/font/CSS dependency, and no data leaves your browser. It's suitable for air-gapped lab environments or restricted testing networks. Feel free to read `index.html` top to bottom before trusting it; it's a few hundred lines of vanilla HTML/CSS/JS.

## Intended use

Built for lab and training environments (e.g., HTB/THM-style labs, internal CTF/pentest labs, OSCP-style practice) to help participants learn the correct Chisel tunneling workflow and produce accurate documentation of the steps they took. It is not a Chisel replacement, wrapper, or automation tool — it only generates commands for you to review and run yourself.

## Contributing

Issues and PRs welcome — in particular, additional OS combinations, more validation tooling examples, or report-format tweaks.

## License

MIT — see [LICENSE](LICENSE).

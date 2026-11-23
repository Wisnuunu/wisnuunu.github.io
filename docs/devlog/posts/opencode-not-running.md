---
title: "Debugging Opencode: Fixing the Postinstall Failure & PATH Shadowing"
date: 2026-11-20
tags: [debugging, cli, nodejs, troubleshooting, linux]
summary: "How a broken global npm package and PATH precedence caused opencode to fail with a postinstall error, and how we diagnosed and resolved it."
---

# Debugging Opencode: Fixing the Postinstall Failure & PATH Shadowing

I've been using opencode to make some project, and it enough to be programming assistance. One day, after updating some package on my pc, it stop work and return error.s When setting up and running tools across different Node.js environments (system packages vs. NVM), subtle PATH precedence and installation flags can cause  failures. In this log, we encountered an issue where running `opencode` immediately threw a syntax error and exit code 1.

Here is the full breakdown of the investigation, root cause, and how it was resolved — packaged for our devlog.

---

## 1. The Symptom

Running `opencode` or `opencode --version` in the terminal resulted in the following error:

```bash
$ opencode --version
Error: opencode-ai's postinstall script was not run.

This occurs when using --ignore-scripts during installation, or when using a
package manager like pnpm that does not run postinstall scripts by default.

To fix this, run the postinstall script manually:
  cd node_modules/opencode-ai && node postinstall.mjs

Or reinstall opencode-ai without the --ignore-scripts flag.
```

When trying to execute the wrapper script directly via Node:

```bash
$ node /usr/local/lib/node_modules/opencode-ai/bin/opencode.exe --version
/usr/local/lib/node_modules/opencode-ai/bin/opencode.exe:1
echo "Error: opencode-ai's postinstall script was not run." >&2
     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

SyntaxError: Unexpected string
    at wrapSafe (node:internal/modules/cjs/loader:1900:18)
    ...
```

The stub script (`opencode.exe`) was written as a shell script (`echo "..." >&2; exit 1`), but Node tried to interpret it as JavaScript source code, resulting in a `SyntaxError`.

---

## 2. Investigation & Root Cause Analysis

### A. Multiple Installations & PATH Shadowing
We inspected where `opencode` binaries lived on the system:

```bash
$ which -a opencode
/usr/local/bin/opencode
/home/red/.nvm/versions/node/v26.13.0/bin/opencode
```

Even though a healthy, NVM-managed version (`@opencode/cli` v2.3.2) was installed at `/home/red/.nvm/versions/node/v26.13.0/bin/opencode`, the system `PATH` prioritized `/usr/local/bin` ahead of the NVM directory:

```text
PATH=/home/red/.local/bin:...:/usr/local/bin:/usr/bin:/bin:...:/home/red/.nvm/versions/node/v26.13.0/bin:...
```

Because `/usr/local/bin/opencode` was a symbolic link pointing to a globally installed `opencode-ai@1.19.5` package whose `postinstall` script had never executed (likely installed with `--ignore-scripts` or missing binary downloads), every invocation hit the broken stub.

---

## 3. The Resolution

1. **Remove the broken global binary / shadow:**
   ```bash
   sudo rm /usr/local/bin/opencode
   ```
2. **Clear the shell command hash table:**
   ```bash
   hash -r
   ```
3. **Verify the active binary:**
   ```bash
   which opencode
   # Output: /home/red/.nvm/versions/node/v26.13.0/bin/opencode

   opencode --version
   # Output: v2.3.2
   ```

---

## 4. Key Takeaways

- **PATH Precedence Matters:** System-wide global binaries in `/usr/local/bin` take precedence over user-level NVM binaries if `/usr/local/bin` appears earlier in the `PATH` environment variable.
- **Node.js Stub Scripts:** NPM packages that use shell scripts as CLI entry points (`.exe` or extensionless stubs) will crash with a `SyntaxError` if Node attempts to execute them directly without proper shebangs or when package post-install scripts fail.
- **Clean up stale global tools:** When upgrading or migrating tools to NVM or scoped package names (e.g., from `opencode-ai` to `@opencode/cli`), always verify that old global symlinks are purged.

---
description: "How to contain a coding agent that builds untrusted pull requests, and what five missed attacks teach about security tests."
---

# Agent Sandbox: Test the Attack, Not Only the Defense

My sandbox for coding agents blocked all 41 attacks in its first test suite. A review then found five more that worked. This note explains the design, the misses, and how to write a security test that you can trust.

## In one minute

- A coding agent that builds a pull request runs code from a stranger. The text of the pull request can also give the agent false instructions.
- Do not trust the model to refuse. Put the limits **outside** the model, in code that the model cannot change.
- Give the sandbox only a few exits, and check each one.
- Run each attack two times: with the defense on, it must fail. With the defense off, it must succeed. If it fails both times, the test proves nothing.
- A suite with no failures shows only the attacks that you tried.

## How it works

<figure class="diagram">
<svg viewBox="0 0 360 330" role="img" aria-label="The model sends a proposal to a policy check on the host. Allowed steps go to the sandbox, which runs the pull request code with no network interface. The sandbox has two ways out. Web requests go to a proxy, which holds the credentials. Changed files go to an export check, which produces a patch for review." fill="none" stroke="currentColor" stroke-width="1.5" font-size="14" text-anchor="middle">
<rect x="100" y="10" width="160" height="40" rx="6"/>
<rect x="100" y="80" width="160" height="40" rx="6" stroke="var(--bar)" stroke-width="2"/>
<rect x="60" y="150" width="240" height="56" rx="6" stroke-dasharray="6 4"/>
<rect x="10" y="236" width="160" height="40" rx="6" stroke="var(--bar)" stroke-width="2"/>
<rect x="190" y="236" width="160" height="40" rx="6" stroke="var(--bar)" stroke-width="2"/>
<path d="M180 50v26m-4-6 4 6 4-6M180 120v26m-4-6 4 6 4-6M90 206v26m-4-6 4 6 4-6M270 206v26m-4-6 4 6 4-6M90 276v22m-4-6 4 6 4-6M270 276v22m-4-6 4 6 4-6"/>
<g fill="currentColor" stroke="none"><text x="180" y="35">Model proposal</text><text x="180" y="105">Policy check</text><text x="180" y="174">Sandbox</text><text x="180" y="194" font-size="12">Runs the pull request code</text><text x="90" y="261">Web proxy</text><text x="270" y="261">Export check</text><text x="90" y="318">Allowed hosts</text><text x="270" y="318">Patch for review</text></g>
</svg>
</figure>

The three solid colored boxes are the checks. All of them run on the host, outside the sandbox.

| Part | What it does |
| --- | --- |
| Policy check | Refuses each action that is not on a short list |
| Sandbox | Runs the code in gVisor, with no network interface, a read-only system, and limits on memory, disk, processes, and time |
| Web proxy | Permits only listed hosts and paths. It adds the credential, so the sandbox never holds it |
| Export check | Reads the files after the sandbox stops, and refuses links, hidden files, and changes outside `src/` and `test/` |

## Test each attack two times

A test that says "the attack failed" can pass for the wrong reason. The attack can have a bug, or a different part can stop it.

| Run | Expected result | What it shows |
| --- | --- | --- |
| Defense on | The attack fails, for the expected reason | The defense works |
| Defense off | The same attack succeeds | The attack is real |

## The five attacks that worked

| Attack | Why the check missed it |
| --- | --- |
| A 10 KB archive that unpacked to 300 MB | The archive declared a negative file size, which made the total look small |
| A credential sent back in uppercase hex | The check looked only for lowercase hex |
| `/slug-lite/..;/admin` | Some servers read `..;` as "go up one folder". The proxy did not |
| `/slug-lite-internal`, on a rule for `/slug-lite` | The rule compared the start of the text, not full path segments |
| A Git folder inside `src/` | The check looked at the top folder only |

Most of these have the same cause: **the check and the program behind it read the same input in different ways.** Look for that difference first when you review a security check.

## Worked example

This is the path problem in a few lines. The old rule compares text. The new rule compares full segments and refuses unusual characters.

```python
def old_rule(path, prefix):
    return path.startswith(prefix)

def new_rule(path, prefix):
    if ";" in path or ".." in path.split("/"):
        return False
    return path == prefix or path.startswith(prefix + "/")

for path in ("/slug-lite/1.0.tgz", "/slug-lite-internal", "/slug-lite/..;/admin"):
    print(path, old_rule(path, "/slug-lite"), new_rule(path, "/slug-lite"))

# /slug-lite/1.0.tgz True True
# /slug-lite-internal True False
# /slug-lite/..;/admin True False
```

This example is short on purpose. The real proxy also decodes the path first, and refuses repeated slashes and backslashes.

## What it costs

These are median times from 15 runs of a very small Node.js project, on a cloud machine with 4 virtual CPUs. They are from the first version, before the fixes.

| Step | In the sandbox | On the host | Ratio |
| --- | --- | --- | --- |
| Start | 55 ms | 3 ms | |
| `npm install` | 1,010 ms | 280 ms | 3.6x |
| Build | 243 ms | 127 ms | 1.9x |
| Test | 384 ms | 200 ms | 1.9x |

A small project is mostly process starts and file reads, where gVisor is slowest. Do not use these ratios for a large build.

## Limits

- The model is a script that obeys every instruction in the pull request. This tests the checks, not the behavior of a real model.
- There was no outside security review, and no test of escapes from gVisor.
- The control process runs as root on the host. A bug in it is serious.
- Test results come from the sandbox, so hostile code can report a false pass. Build again in a clean environment before you trust a result.
- An allowed host can receive data in the request path.

## Check yourself

<details>
<summary>Why must an attack succeed when its defense is off?</summary>
<p>If it fails both times, the defense is not what stopped it. The test then tells you nothing about the defense.</p>
</details>
<details>
<summary>Why does the proxy hold the credential, and not the sandbox?</summary>
<p>Code in the sandbox can read everything that the sandbox holds. The proxy is outside, so it can add the credential to a request without showing it.</p>
</details>
<details>
<summary>The export check runs only after the sandbox stops. What can go wrong if it runs earlier?</summary>
<p>A process that is still running can change the files after the check reads them.</p>
</details>

## Sources

- [gVisor security model](https://github.com/google/gvisor/blob/master/g3doc/architecture_guide/security.md): what gVisor protects and what it does not

## Code for this note

- [Agent sandbox](https://github.com/DJ92/genai/tree/main/agent-sandbox): all attacks, known gaps, and steps to run it
- [Design document](https://github.com/DJ92/genai/blob/main/agent-sandbox/DESIGN.md): threat model and trade-offs

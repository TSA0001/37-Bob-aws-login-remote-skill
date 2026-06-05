---
name: aws-remote-login
description: SSH to a remote server, run aws login --remote, show the generated browser URL to the human, and help submit the returned authentication code so the SSH target can access AWS. Use when the user asks Bob to log in to AWS from a remote server, mentions AWS remote login, SSH-based AWS access, or aws login --remote.
---

# AWS Remote Login via SSH

Use this skill when the user wants Bob to enable AWS access from a server reached over SSH by running `aws login --remote` on that remote server.

## Safety Rules

- Treat authentication URLs, codes, MFA prompts, and terminal output as sensitive.
- Never store authentication codes, tokens, credentials, cookies, or AWS config output in files.
- Never put SSH passwords directly in commands, for example `sshpass -p 'password' ...`. Ask the human to type the password interactively, or use `SSHPASS` with `sshpass -e` only if the user explicitly accepts that risk.
- Never invent or transform the authentication code. Submit only the exact code supplied by the user or pasted by the human.
- Keep the `aws login --remote` process running in the same SSH session until the code is entered or the user cancels.
- Do not run destructive AWS commands. For verification, prefer `aws sts get-caller-identity`.
- If a password, MFA code, or private key passphrase is requested, ask the human to enter it directly unless the user explicitly instructs otherwise.

## Required Inputs

Before starting, identify:

- The SSH target or exact SSH command.
- Any required AWS profile, account, role, or region options.
- Whether the human will paste the authentication code directly into the visible terminal, or give the code to Bob so Bob can paste it into the waiting prompt.

If the SSH target is unclear, ask for it before running commands.

## Workflow

<Steps>
<Step>
First try the simple forced-TTY SSH workflow. In a normal terminal this is enough, and it should be Bob's first attempt:

```bash
ssh -tt USER@HOST 'AWS_PAGER= AWS_CLI_AUTO_PROMPT=off aws login --remote'
```

For a named profile:

```bash
ssh -tt USER@HOST 'AWS_PAGER= AWS_CLI_AUTO_PROMPT=off aws login --remote --profile PROFILE_NAME'
```

If this shows the URL, continue with the normal code-entry flow. If Bob's output stops at `Browser will not be automatically opened.` for more than 5 seconds and the URL is not visible, stop that command and use the no-install fallback below.
</Step>

<Step>
Use `tmux` only when it is already installed on the remote server and the user is comfortable using it. Do not require `tmux` for this workflow.

Check that `tmux` exists on the remote server:

```bash
ssh -tt USER@HOST 'command -v tmux'
```

If `tmux` is not installed, do not install it unless the user asks. Use the no-`tmux` fallback workflow below.
</Step>

<Step>
Start `aws login --remote` inside a remote `tmux` session.

Use a unique session name so a retry does not attach to stale output:

```bash
ssh -tt USER@HOST "tmux new-session -d -s aws-login 'AWS_PAGER= AWS_CLI_AUTO_PROMPT=off aws login --remote'"
```

For a named profile:

```bash
ssh -tt USER@HOST "tmux new-session -d -s aws-login 'AWS_PAGER= AWS_CLI_AUTO_PROMPT=off aws login --remote --profile PROFILE_NAME'"
```
</Step>

<Step>
Capture the remote `tmux` pane and extract the URL. Show the exact URL to the user.

```bash
ssh -tt USER@HOST 'tmux capture-pane -pt aws-login -S -200'
```

The expected AWS output includes:

```text
Browser will not be automatically opened.
Please visit the following URL:
https://...
Please enter the authorization code displayed in the browser:
```

If the captured pane only shows `Browser will not be automatically opened.` and not the URL, wait a few seconds and capture the pane again. Do not start a second login attempt unless the first one failed or expired.
</Step>

<Step>
After the human opens the URL and obtains the authorization code, send the code to the waiting remote `tmux` pane.

If the user provides the code to Bob, send the exact code with Enter:

```bash
ssh -tt USER@HOST "tmux send-keys -t aws-login 'AUTHORIZATION_CODE' Enter"
```

If the human is operating the terminal directly, tell them to paste the code into the visible waiting prompt instead.
</Step>

<Step>
Capture the `tmux` pane again to confirm completion:

```bash
ssh -tt USER@HOST 'tmux capture-pane -pt aws-login -S -200'
```

When login is complete, close the session:

```bash
ssh -tt USER@HOST 'tmux kill-session -t aws-login'
```
</Step>

<Step>
No-`tmux` fallback: start `aws login --remote` in the background with a private temporary directory, a FIFO for the authorization code, and an output file for the URL.

This avoids installing packages. The URL is temporarily written under `/tmp/aws-login-bob/output`; remove the directory after completion.

```bash
ssh USER@HOST 'set -eu; d=/tmp/aws-login-bob; rm -rf "$d"; mkdir -m 700 "$d"; mkfifo "$d/code"; nohup sh -c '"'"'exec 3<> "$1/code"; AWS_PAGER= AWS_CLI_AUTO_PROMPT=off aws login --remote <&3 > "$1/output" 2>&1; echo $? > "$1/exit"'"'"' sh "$d" >/dev/null 2>&1 & echo $! > "$d/pid"; echo "$d"'
```

For a named profile, add the profile option:

```bash
ssh USER@HOST 'set -eu; d=/tmp/aws-login-bob; rm -rf "$d"; mkdir -m 700 "$d"; mkfifo "$d/code"; nohup sh -c '"'"'exec 3<> "$1/code"; AWS_PAGER= AWS_CLI_AUTO_PROMPT=off aws login --remote --profile PROFILE_NAME <&3 > "$1/output" 2>&1; echo $? > "$1/exit"'"'"' sh "$d" >/dev/null 2>&1 & echo $! > "$d/pid"; echo "$d"'
```
</Step>

<Step>
For the no-`tmux` fallback, read the captured output and show the exact URL to the user:

```bash
ssh USER@HOST 'sed -n "1,200p" /tmp/aws-login-bob/output'
```

If the output only shows `Browser will not be automatically opened.`, wait 5 seconds and read the file again. Do not start a second login attempt unless the first one failed or expired.

If it still does not show `Please visit the following URL:` after the second read, treat it as a stalled AWS CLI/network flow rather than a display issue. Stop the background process and run the diagnostics below.
</Step>

<Step>
For the no-`tmux` fallback, after the human opens the URL and obtains the authorization code, write the code once to the FIFO:

```bash
ssh USER@HOST "printf '%s\n' 'AUTHORIZATION_CODE' > /tmp/aws-login-bob/code"
```

Then read the output again:

```bash
ssh USER@HOST 'sed -n "1,240p" /tmp/aws-login-bob/output'
```

After success or cancellation, clean up:

```bash
ssh USER@HOST 'rm -rf /tmp/aws-login-bob'
```
</Step>

<Step>
If the no-install fallback is not appropriate, open an SSH session to the requested server with a forced pseudo-terminal.

Bob command execution often runs with stdin that is not a terminal. For interactive login flows, always use `ssh -tt`; otherwise SSH may print `Pseudo-terminal will not be allocated because stdin is not a terminal` and the AWS login prompt or URL may not be usable.

Preferred pattern:

```bash
ssh -tt USER@HOST 'aws login --remote'
```

If the user gave an SSH command, preserve its host, user, key, port, jump host, and options, but add `-tt`.
</Step>

<Step>
On the remote server, run `aws login --remote`. Include profile or region options only when the user requested them or the remote environment clearly requires them.

Examples:

```bash
ssh -tt USER@HOST 'aws login --remote'
ssh -tt USER@HOST 'aws login --remote --profile PROFILE_NAME'
```
</Step>

<Step>
When `aws login --remote` prints a browser URL, show the exact URL to the user and tell them to open it in their local browser.

Do not shorten, rewrite, or open the URL yourself unless the user explicitly asks.
</Step>

<Step>
Wait for the remote command to prompt for the authentication code.

If the human will paste directly into the terminal, keep the session visible and wait for the login result.

If the human gives the code to Bob, paste the exact code once into the remote prompt and submit it with a newline. Do not repeat the code back in chat.
</Step>

<Step>
After login completes, verify access with:

```bash
aws sts get-caller-identity
```

If the login used a named profile, include the same profile:

```bash
aws sts get-caller-identity --profile PROFILE_NAME
```
</Step>

<Step>
Summarize the result with the AWS account ID and ARN if verification succeeds. If verification fails, report the error and ask whether to retry `aws login --remote`.
</Step>
</Steps>

## Troubleshooting

- If the foreground output stops at `Browser will not be automatically opened.` and the URL is not visible in Bob, stop the foreground command and use the no-`tmux` fallback workflow with `/tmp/aws-login-bob`.
- If the no-`tmux` fallback also stops after `Browser will not be automatically opened.`, kill the background login process with `kill "$(cat /tmp/aws-login-bob/pid)"`, then check AWS CLI version, profile, region, and network access.
- Before retrying, check whether an old `tmux` session exists with `tmux ls`; kill a stale `aws-login` session before starting a new one.
- If Bob shows `Pseudo-terminal will not be allocated because stdin is not a terminal`, stop the command and rerun SSH with `-tt`.
- If the command appears stuck before the URL is shown, stop it and rerun the remote command directly as `ssh -tt USER@HOST 'aws login --remote'` instead of opening a plain SSH shell first.
- If the URL expires, rerun `aws login --remote` and show the new URL.
- If the remote prompt disappears, check whether the command completed, timed out, or failed before asking for another code.
- If the AWS CLI is missing, report that `aws` is not installed or not on `PATH` on the remote server.
- If `aws sts get-caller-identity` fails with profile or region errors, inspect the non-secret AWS CLI error message and ask the user which profile, account, role, or region should be used.

Diagnostics when URL generation stalls:

```bash
ssh USER@HOST 'aws --version; aws configure list; getent hosts signin.aws.amazon.com || true; getent hosts us-east-1.signin.aws.amazon.com || true'
```

If `timeout` is available, capture a short debug log without waiting forever:

```bash
ssh USER@HOST 'timeout 20s sh -c "AWS_PAGER= AWS_CLI_AUTO_PROMPT=off aws login --remote --debug" 2>&1 | sed -n "1,160p"'
```

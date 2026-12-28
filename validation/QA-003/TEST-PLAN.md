# QA-003 · Security validation test plan

## Prepare

Build the Host and Dev from a branch that has QA-003, with the existing USB pairing. Use only the disposable project `Demo`.

In a scratch folder named `Demo,1`, create `hello.cmd` with `@echo off` and `echo ran> ran.txt`. Pin it in script slot 1. Set target slot 1 to a scratch folder. Restart the Host after each change of a configuration file.

## Checks

Start the Host in `--auth` mode and connect the tablet over USB.

# | Step | Expected | Result
---:|---|---|---
1 | Connect, disconnect and connect again. | Each connection succeeds. | Passed
2 | With the tablet disconnected, open a plain connection from the PC to `127.0.0.1:38471`, send nothing, and connect the tablet at once. | The tablet connects without a wait. | Passed with three plain connections
3 | Repeat steps 1 and 2 over Wi-Fi, with the plain connection from another device. | The same results. | Passed with the plain connections from the PC itself, not from another device
4 | Without a grant, open each developer tool. | Each says that it is blocked and nothing happens on the PC. | Passed
5 | Grant and revoke `dev.allow vscode.open`, trying the tool after each. | It works, then it is blocked. | Passed
6 | Grant `script.slot1` and tap it. | `ran.txt` appears in `Demo,1`. | Passed
7 | Grant `open.slot1` and tap it. | Explorer opens that folder. | Passed
8 | Run a task that prints a line with the character U+202E and open the log. | The line shows `\u202E`. | Passed
9 | Without any overlay, confirm a task run, a Docker action and an agent prompt by touch. | Each tap works. | Passed for a task and an approval. Docker was not running
10 | Show another app's overlay over one of those dialogs and tap its button. | The tap is ignored. | Not run

## Restore

Revoke the grants, restore the configuration files, delete the scratch folders and stop the Host.

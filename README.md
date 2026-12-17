# HW2 · Job-control shell

CISC 3320 Operating Systems

Use Python 3.10 or newer. No third-party packages are required.

Run `python3 job_shell.py` on Linux or macOS. In the shell, try:

```text
sleep 3 &
jobs
fg %1
sleep 30 &
kill %2
jobs
badcommand
exit
```

`kill` sends SIGKILL to the job's process group and reaps the direct child
before returning. The shell retains completed jobs for `jobs`. In a terminal,
Ctrl+Z stops the foreground job and `bg %NUMBER` resumes it. Commands accept
quoted arguments and a trailing background marker. Pipelines and redirects
are outside the assignment's command grammar.

# net2300-script-automation

**1. Which signal number corresponds to SIGHUP, commonly triggered when a terminal closes or an SSH connection drops?**

- A) 1
- B) 2
- C) 9
- D) 15

**2. Which signal is triggered by pressing Ctrl + C in the terminal to interrupt a foreground process?**

- A) SIGINT
- B) SIGKILL
- C) SIGSTOP
- D) SIGCONT

**3. Which signal is triggered by pressing Ctrl + \ and stops a process while generating a core dump?**

- A) SIGQUIT
- B) SIGTERM
- C) SIGHUP
- D) SIGTSTP

**4. Which signal forces immediate kernel termination with no cleanup and cannot be trapped?**

- A) SIGKILL
- B) SIGTERM
- C) SIGINT
- D) SIGHUP

**5. Which signal number corresponds to SIGTERM, which requests graceful termination with cleanup?**

- A) 15
- B) 9
- C) 2
- D) 18

**6. Which of the following signals is NOT trappable?**

- A) SIGKILL
- B) SIGINT
- C) SIGTERM
- D) SIGHUP

**7. What does signal 17 (SIGSTOP) do to a process?**

- A) Unconditionally freezes the process in memory
- B) Forces immediate termination with a core dump
- C) Reloads daemon configuration files
- D) Resumes execution of a paused job

**8. Which keyboard shortcut sends SIGTSTP to pause a foreground job to a background state?**

- A) Ctrl + Z
- B) Ctrl + C
- C) Ctrl + \
- D) Ctrl + D

**9. Which signal number corresponds to SIGCONT, used to resume execution of a paused process?**

- A) 19
- B) 18
- C) 17
- D) 15

**10. In the Bash trap syntax `trap command signals`, what does the `trap` command do?**

- A) Executes a specified command or function when designated signals are received
- B) Sends SIGKILL to all background jobs automatically
- C) Pauses a script until user input is entered
- D) Converts a Bash script into an Expect script

**11. What is `expect` in Linux?**

- A) A command-line tool and Tcl extension used to automate interactive applications
- B) A system daemon that monitors Linux kernel signals
- C) A built-in Bash loop for reading files line by line
- D) A database service used to secure MariaDB installations

**12. Which Expect command prints output to the screen, similar to `echo` in Bash?**

- A) puts
- B) spawn
- C) send
- D) interact

**13. Which command is used in Expect to assign a value to a variable?**

- A) set
- B) let
- C) declare
- D) export

**14. Which Expect command starts an external command or program in a pseudo-terminal so Expect can interact with it?**

- A) spawn
- B) expect
- C) send
- D) exp_continue

**15. Which Expect command pauses script execution until a specified string or regular expression pattern appears in the spawned process output?**

- A) expect
- B) spawn
- C) puts
- D) set

**16. In Expect's `send` command, what does `\r` (carriage return) act like?**

- A) Pressing the Enter key
- B) Pressing Ctrl + C
- C) Inserting a tab character
- D) Ending the Expect script

**17. Which Expect command relinquishes automated control and hands the terminal session back over to the human user?**

- A) interact
- B) spawn
- C) eof
- D) exp_continue

**18. Within an `expect` block, what does `exp_continue` do after matching a pattern and sending a response?**

- A) Continues evaluating the expect block for subsequent prompts or patterns
- B) Immediately terminates the spawned process
- C) Hands control back to the user interactively
- D) Skips all remaining patterns and exits with status 1

**19. What does `expect eof` do at the end of an Expect automation script?**

- A) Waits until the spawned process finishes completely and reaches end-of-file
- B) Deletes temporary files created during execution
- C) Restarts the spawned command in the background
- D) Ignores timeout errors during SSH connections

**20. Which command enables and immediately starts the `mariadb` systemd service?**

- A) sudo systemctl enable --now mariadb
- B) sudo dnf install mariadb-server -y
- C) sudo systemctl status mariadb
- D) sudo mariadb-secure-installation --now


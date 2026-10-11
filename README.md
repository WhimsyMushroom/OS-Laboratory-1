# OS-Laboratory-1

## BCA151 Operating Systems Laboratory 1 – Process Management

**Lab Activity No. 1: Process Creation, Process States, Process Control Block, and Context Switching**

## 1. Introduction

A process is a program that is currently being executed by a computer. When a program starts, the operating system creates a process, assigns it a Process ID (PID), allocates resources, and manages its execution.

The operating system maintains information about each process through a Process Control Block (PCB). It also uses CPU scheduling and context switching to manage multiple processes.

This laboratory activity demonstrates process creation and monitoring using Python, GitHub Codespaces, and Linux process-management commands.

## 2. Objectives

After completing this laboratory activity, students should be able to:

1. Create and manage an operating systems laboratory repository using GitHub.
2. Use GitHub Codespaces to develop and execute a Python program.
3. Demonstrate process creation by executing a Python program.
4. Identify and interpret the Process ID (PID) assigned to a running process.
5. Monitor processes using Linux commands such as `ps` and `top`.
6. Observe and describe process states during program execution.
7. Relate observed process information to the Process Control Block (PCB).
8. Explain the role of CPU scheduling in managing multiple processes.
9. Demonstrate and explain context switching based on laboratory observations.
10. Analyze the relationship among processes, process states, PCB, CPU scheduling, and context switching.

## 3. Tools and Technologies

- GitHub – source code repository and version control
- GitHub Codespaces – cloud development environment
- Python 3 – process demonstration program
- Linux terminal – process monitoring and inspection
- Git – version control and synchronization

## 4. Repository Structure

```text
OS-Laboratory-1/
├── README.md
└── process_lab.py
```

## 5. Procedure and Implementation

### Part A – Create the Laboratory Repository

A private GitHub repository named `OS-Laboratory-1` was created to store the laboratory source code and documentation.

### Part B – Launch GitHub Codespaces

GitHub Codespaces was launched from the repository using the `main` branch. It provided a cloud-based environment for editing and running the Python program.

### Part C – Create the Process Program

A Python source file named `process_lab.py` was created. The program uses Python's `os` module to obtain its process ID and the `time` module to introduce delays during execution.

### Part D – Save and Commit the Program

The Python source file was saved and committed to the GitHub repository. Git was used to track the project files and synchronize the committed changes with the remote repository.

### Part E – Execute the Process

The Python version was checked, and the program was executed using:

```bash
python3 process_lab.py
```

The program displayed its process ID, indicated that execution had started, and printed numbered execution steps before terminating.

### Part F – Identify the Process ID

The PID displayed by the program identifies the running process. The operating system assigns PIDs so that individual processes can be identified and managed.

### Part G – Monitor the Process

The following commands were used:

```bash
ps
```

```bash
ps aux
```

The `ps` command displays processes associated with the current terminal, while `ps aux` displays a broader process listing, including the user, PID, CPU usage, memory usage, and command.

The Python process was identified in the output while it was running.

### Part H – Search for the Laboratory Process

The following command was used:

```bash
ps aux | grep process_lab
```

The `grep` command filters the process listing to show lines containing `process_lab`. This helps locate the target process among other running processes.

### Part I – Observe Process States

The following command was used to inspect process IDs, states, and commands:

```bash
ps -o pid,stat,cmd
```

To inspect processes across different terminals, the following variation was also used:

```bash
ps -eo pid,stat,cmd | grep '[p]rocess_lab.py'
```

Common Linux process states include:

| Code | Meaning |
|---|---|
| R | Running or runnable |
| S | Interruptible sleep |
| D | Uninterruptible sleep |
| T | Stopped |
| Z | Zombie |

The observed state `S+` indicated that the process was sleeping and belonged to its terminal's foreground process group.

### Part J – Monitor the Process Using `top`

The following command was executed:

```bash
top
```

The live process monitor displayed process IDs, CPU utilization, memory utilization, process states, and command names. The `q` key was used to exit the monitor.

### Part K – Relate the Activity to the Process Control Block

The Process Control Block (PCB) is an operating-system data structure that maintains information needed to manage a process. Examples include:

- Process ID
- Process state
- CPU context
- Scheduling information
- Memory information
- I/O information

Commands such as `ps` and `top` expose selected process information associated with process management, but they do not display the complete internal PCB.

### Part L – Create Multiple Processes

The program was executed in three terminals:

```bash
python3 process_lab.py
```

The running processes were monitored with:

```bash
ps -eo pid,stat,%cpu,cmd | grep '[p]rocess_lab.py'
```

Three simultaneous instances were observed:

| Process | PID | State | CPU % |
|---|---:|---|---:|
| Process 1 | 11236 | S+ | 0.1 |
| Process 2 | 11278 | S+ | 0.2 |
| Process 3 | 11310 | S+ | 0.0 |

These values reflect one observation and may change during execution.

## 6. Analysis Questions

### 1. Are the PIDs the same?

No. Each running process has its own PID.

### 2. Why are the PIDs different?

The operating system assigns different PIDs to distinguish and manage individual processes.

### 3. Are the three processes running the same program?

Yes. All three execute `process_lab.py`, but each is a separate process.

### 4. Can one program create multiple processes?

Yes. Running the same program multiple times can create multiple independent processes.

### 5. Who manages these processes?

The operating system manages process creation, scheduling, execution, resource allocation, and termination.

## 7. Conclusion

This laboratory activity demonstrated how a Python program runs as a process and receives a PID from the operating system. Linux commands such as `ps`, `grep`, and `top` were used to inspect running processes and observe selected process information and states.

Running multiple instances of `process_lab.py` demonstrated that the same program can execute as multiple distinct processes, each with its own PID. These observations helped connect practical process monitoring with the concepts of the Process Control Block, CPU scheduling, and context switching.

## 8. Evidence and Screenshots

The laboratory report should include the following screenshots:

1. GitHub repository
2. GitHub Codespaces environment
3. Python source code
4. Program execution showing the PID
5. `ps aux` output
6. `ps -o pid,stat,cmd` output
7. `top` output
8. Multiple instances of `process_lab.py`

Screenshots should be captured during actual execution and included in the laboratory report.

## 9. Repository

GitHub repository: [OS-Laboratory-1](https://github.com/Kelixtine/OS-Laboratory-1)
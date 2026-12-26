<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# async

**Asynchronous tasks and network I/O on one thread**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

Every task runs on its own stack, so waiting is an ordinary function call: the task that waits is suspended, and the others continue. There is no separate kind of function for asynchronous code.

## Features

- Start tasks, await their results, yield and sleep
- TCP connect, accept, read and write that suspend only the calling task
- Timeouts on socket operations
- Uses the system's own readiness facility: io_uring or epoll on Linux, kqueue on FreeBSD and macOS

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add async
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `async.runtime` | `غير_متزامن.وقت_التشغيل` | Tasks, timers and waiting for sockets |
| `async.net` | `غير_متزامن.شبكة` | TCP for tasks |

## Notes

- Task switching works on x86-64 and ARM64 under Linux, FreeBSD and macOS. Elsewhere, including Windows and the interpreter, each task runs to completion when it starts; the program can ask which applies.
- Tasks share one thread, so a long computation should yield from time to time.

## Dependencies

Installed automatically: [poll](https://github.com/supax0/poll)

## License

[MIT](../../LICENSE)

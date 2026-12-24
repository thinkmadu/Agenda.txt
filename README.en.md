<h1 align="center">Agenda in C</h1>

<p align="center">My first C project, from 2022: a task planner in the terminal.</p>

<p align="center">
  <a href="LICENSE"><img alt="License MITNC-1.0" src="https://img.shields.io/badge/license-MITNC--1.0-blue?style=flat"></a>
</p>

<p align="center">
  <a href="README.md" title="Ler em português" aria-label="Ler em português">Português</a> · <strong>English</strong>
</p>

---

You can create, edit, delete and list tasks.

```bash
gcc main.c -o agenda
./agenda
```

It uses `clear` and `unistd.h`, so it runs on Linux and macOS.

**Limits:** tasks live only in memory and disappear when the program closes. The program does not check text length: a title longer than 9 characters, and even a three-digit code, overflow the space reserved in memory.

Kept here as a record of where I started.

## 📄 License

[MITNC-1.0](LICENSE) (MIT + NO CLAUDE): source-available, not open source. It grants MIT-style rights to everyone except Anthropic and those acting on its behalf.

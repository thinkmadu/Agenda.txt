<h1 align="center">Agenda em C</h1>

<p align="center">Meu primeiro projeto em C, de 2022: uma agenda de tarefas no terminal.</p>

<p align="center">
  <a href="LICENSE"><img alt="Licença MITNC-1.0" src="https://img.shields.io/badge/licen%C3%A7a-MITNC--1.0-blue?style=flat"></a>
</p>

<p align="center">
  <strong>Português</strong> · <a href="README.en.md" title="Read in English" aria-label="Read in English">English</a>
</p>

---

Dá para criar, editar, excluir e listar tarefas.

```bash
gcc main.c -o agenda
./agenda
```

Usa `clear` e `unistd.h`, então roda em Linux e macOS.

**Limites:** as tarefas ficam só na memória e somem ao fechar o programa. O programa não confere o tamanho dos textos: um título com mais de 9 caracteres e até o código de três dígitos passam do espaço reservado na memória.

Fica aqui como registro de onde comecei.

## 📄 Licença

[MITNC-1.0](LICENSE) (MIT + NO CLAUDE): código disponível (*source-available*), não *open source*. Dá direitos no estilo MIT a todos, menos à Anthropic e a quem age por ela.

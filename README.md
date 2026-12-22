# Agenda em C

Meu primeiro projeto em C, de 2022: uma agenda de tarefas no terminal. Dá para criar, editar, excluir e listar tarefas.

```bash
gcc main.c -o agenda
./agenda
```

Usa `clear` e `unistd.h`, então roda em Linux e macOS.

**Limites:** as tarefas ficam só na memória e somem ao fechar o programa. O programa não confere o tamanho dos textos: um título com mais de 9 caracteres e até o código de três dígitos passam do espaço reservado na memória.

Fica aqui como registro de onde comecei.

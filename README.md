# Jacks Bullet

Template de Bullet Journal para Obsidian, desenvolvido por [Jack Emerick](https://jackemerick.com.br).

Baseado na metodologia Bullet Journal de Ryder Carroll, adaptado para uso digital no Obsidian.

## Estrutura

```
jacks-bullet/
├── INDEX.md                  ← Dashboard principal (comece aqui)
├── logs/
│   ├── future/
│   │   └── YYYY-future.md    ← Future Log anual
│   ├── monthly/
│   │   └── YYYY-MM.md        ← Log mensal
│   ├── daily/
│   │   └── YYYY-MM/
│   │       └── YYYY-MM-DD.md ← Log diário
│   └── projects/
│       └── projeto-nome.md   ← Log de projeto
├── collections/
│   └── nome-da-lista.md      ← Coleções (listas avulsas)
├── _templates/               ← Templates para criar novos logs
└── _assets/                  ← Imagens e arquivos anexos
```

## Logs disponíveis

| Log | Frequência | Finalidade |
|---|---|---|
| **Future Log** | Anual | Eventos e tarefas de meses futuros |
| **Monthly Log** | Mensal | Eventos do mês, tarefas e revisão |
| **Daily Log** | Diário | Tarefas do dia, eventos e notas |
| **Project Log** | Por projeto | Descrição, tarefas e backlog |
| **Collections** | Sob demanda | Listas avulsas de qualquer tema |

## Plugin

O Jacks Bullet tem um plugin oficial que cria os logs automaticamente, com onboarding guiado e ribbon button.

→ **[obsidian-jacks-bullet](https://github.com/jackemerick/obsidian-jacks-bullet)**

### Instalação do plugin (manual, até aprovação no diretório oficial)

1. Baixe `main.js`, `manifest.json` e `styles.css` do [último release](https://github.com/jackemerick/obsidian-jacks-bullet/releases/latest)
2. Crie a pasta `.obsidian/plugins/jacks-bullet/` no seu vault
3. Copie os 3 arquivos para essa pasta
4. Recarregue o Obsidian → Settings → Community plugins → ative **Jacks Bullet**

## Como usar

Veja o guia completo em [jackemerick.com.br/jacks-bullet](https://jackemerick.com.br/jacks-bullet).

### Setup rápido

1. Clone ou baixe este repositório
2. Abra a pasta como vault no Obsidian
3. Instale o plugin (instruções acima)
4. O onboarding abre automaticamente na primeira vez

### Symbols (legenda de marcadores)

| Símbolo | Significado |
|---|---|
| `- [ ]` | Tarefa pendente |
| `- [x]` | Tarefa concluída |
| `- [>]` | Tarefa migrada (para frente) |
| `- [<]` | Tarefa agendada (para o futuro) |
| `- [-]` | Tarefa cancelada |
| `- [!]` | Prioridade alta |
| `○` | Evento |
| `–` | Nota |

## Licença

MIT — livre para usar, modificar e distribuir.

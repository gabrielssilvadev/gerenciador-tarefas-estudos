# Kit de partida — segunda-feira, 14/12/2026 (tarde)

Projeto: **gerenciador de tarefas de estudos** · Stack: Python + SQLite + Tkinter (só biblioteca padrão)
Nome sugerido do repositório: `gerenciador-tarefas-estudos`

> Versão recriada em 13/12 já com a rotina reajustada: o projeto entra nos blocos da **tarde** (não mais às 10h/14h30). Nada foi publicado no GitHub — criar o repositório é o passo do Gabriel na segunda.

## Checklist da tarde de segunda (horários alinhados ao cronograma final de 14/12)

### 13h–13h40 — Repositório + README
- [ ] 13h–13h05: reler a especificação abaixo; ajustar o que não fizer sentido
- [ ] Criar o repositório `gerenciador-tarefas-estudos` no GitHub (público, sem README, `.gitignore` ou licença automáticos)
- [ ] Clonar na máquina e colar o README inicial (abaixo)
- [ ] Primeiro commit e push: `docs: adiciona README inicial com especificação do MVP`
- [ ] Pausa curta até 13h50

### 13h50–14h30 — Estrutura + schema salvo
- [ ] Criar as pastas `src/` e `dados/` com um arquivo `.gitkeep` dentro de cada uma (o Git não guarda pasta vazia; sem o `.gitkeep` as pastas não aparecem no GitHub)
- [ ] Criar o `.gitignore` (abaixo)
- [ ] Criar e salvar o `schema.sql` (abaixo); rodar e gerar o banco fica para a prática de terça, depois da teoria de SQL 1
- [ ] Commit e push: `feat: estrutura inicial do projeto e schema do banco`
- [ ] Conferir se o link público abre com o README visível, tirar um print para o post de quarta e mandar o link no chat

### 14h30 — Projeto do dia encerrado
- [ ] Descanso livre; nada de compensar a manhã estudando dobrado
- [ ] 16h30 (opcional, no máximo 20 min): reler o README no GitHub e anotar dúvidas para a teoria de terça (SQL 1)
- [ ] 19h: fechamento leve — confirmar o link, guardar o print e escrever as 3 prioridades de terça

## Sequência de comandos (copiar e colar, nesta ordem)

Pré-requisito único, se o Git pedir identidade no primeiro commit:
`git config --global user.name "Seu Nome"` e `git config --global user.email "seu-email-do-github"`.

1. Depois de criar o repositório vazio no GitHub, clonar e entrar na pasta:
   `git clone https://github.com/SEU-USUARIO/gerenciador-tarefas-estudos.git`
   `cd gerenciador-tarefas-estudos`
2. Criar o `README.md` colando o bloco abaixo, depois:
   `git add README.md`
   `git commit -m "docs: adiciona README inicial com especificação do MVP"`
   `git push`
3. Criar a estrutura:
   `mkdir src dados`
   `type nul > src\.gitkeep` (no Windows; no Linux/Mac: `touch src/.gitkeep dados/.gitkeep`)
   `type nul > dados\.gitkeep`
4. Criar `.gitignore` e `schema.sql` colando os blocos abaixo, depois:
   `git add .gitignore schema.sql src/.gitkeep dados/.gitkeep`
   `git commit -m "feat: estrutura inicial do projeto e schema do banco"`
   `git push`
5. Abrir o link do repositório no navegador e conferir o README aparecendo. Pronto.

> Ajuste de 14/12 para seguir a grade do PDF aprovado (manhã teórica, tarde prática do mesmo tema): rodar o `schema.sql` e criar as tabelas é prática de **terça** (SQL 1) e o `src/banco.py` funcionando é prática de **quarta** (Banco de Dados 1). Segunda não adianta código de SQL antes da teoria. O roteiro por horário de retorno está em `segunda-14-volta-pra-casa.md`.

Critério de "segunda deu certo": repositório no ar com README + estrutura + `schema.sql` salvo. As tabelas nascem terça, depois da teoria.

## Especificação do MVP (uma página)

**Problema:** organizar tarefas de estudo por disciplina, prazo e prioridade sem depender de planilha solta.
**Usuário:** estudante (começando pelo próprio autor).
**Funcionalidades do MVP:**
- Cadastrar, editar e excluir disciplinas
- Cadastrar tarefas com disciplina, prazo, prioridade (baixa/média/alta) e status (pendente/concluída)
- Filtrar tarefas por status e por disciplina
- Visão da semana: tarefas com prazo nos próximos 7 dias, ordenadas por prazo
**Fora do MVP (depois):** login, sincronização, notificações, gráficos.
**Pronto quando:** dá para cadastrar uma disciplina e três tarefas, filtrar as pendentes e ver a semana — com prints no README.

## README inicial (pronto para colar)

```markdown
# Gerenciador de Tarefas de Estudos

Aplicativo desktop para organizar tarefas de estudo por disciplina, prazo e prioridade.

## Por que este projeto
Estudantes lidam com prazos de várias disciplinas ao mesmo tempo. Este projeto
centraliza as tarefas em um só lugar, com filtros e visão da semana, usando
apenas a biblioteca padrão do Python.

## Funcionalidades (MVP)
- Cadastro de disciplinas
- Cadastro de tarefas com prazo, prioridade e status
- Filtros por status e por disciplina
- Visão das tarefas dos próximos 7 dias

## Tecnologias
- Python 3
- SQLite (banco local)
- Tkinter (interface)

## Como executar
1. Clone o repositório
2. Rode: `python src/main.py`

## Status
Em desenvolvimento — primeiro projeto de portfólio.
```

## Estrutura de pastas

Estrutura final do projeto (os arquivos `.py` nascem na prática de quarta e quinta; na segunda entram só as pastas com `.gitkeep`):

```
gerenciador-tarefas-estudos/
├── README.md
├── .gitignore
├── schema.sql
├── src/
│   ├── .gitkeep       # guarda a pasta vazia no Git (segunda)
│   ├── main.py        # ponto de entrada (Tkinter) — quinta
│   ├── banco.py       # conexão SQLite + criação das tabelas — quarta
│   └── modelos.py     # regras de disciplinas e tarefas — quinta
└── dados/
    └── .gitkeep       # banco .db local fica fora do Git
```

## .gitignore

```
__pycache__/
*.pyc
dados/*.db
.venv/
.vscode/
```

## schema.sql (testado em 13/12/2026)

```sql
PRAGMA foreign_keys = ON;

CREATE TABLE IF NOT EXISTS disciplinas (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    nome TEXT NOT NULL UNIQUE,
    cor TEXT
);

CREATE TABLE IF NOT EXISTS tarefas (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    disciplina_id INTEGER NOT NULL REFERENCES disciplinas(id) ON DELETE CASCADE,
    titulo TEXT NOT NULL,
    descricao TEXT,
    prazo DATE,
    prioridade TEXT NOT NULL DEFAULT 'media'
        CHECK (prioridade IN ('baixa', 'media', 'alta')),
    status TEXT NOT NULL DEFAULT 'pendente'
        CHECK (status IN ('pendente', 'concluida')),
    criada_em TEXT NOT NULL DEFAULT (datetime('now', 'localtime')),
    concluida_em TEXT
);

CREATE INDEX IF NOT EXISTS idx_tarefas_prazo ON tarefas(prazo);
CREATE INDEX IF NOT EXISTS idx_tarefas_status ON tarefas(status);
```

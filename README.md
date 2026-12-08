# Marcos Barbearia — ADM no servidor (Supabase)

Migração da ADM do Marcos de `localStorage` (só no aparelho, nível de
segurança **BAIXO**) para login de servidor com Supabase Auth + banco
de dados, igual ao modelo da BHRISA. **Publicado no GitHub em 07/12/2026:** https://pitu-barbearia.github.io/PITU-Barbearia/ (vitrine) e https://pitu-barbearia.github.io/PITU-Barbearia/admin.html (painel).

## O que muda para o Marcos

| Antes (versão antiga, localStorage) | Depois (versão Supabase, no ar desde 07/12/2026) |
|---|---|
| Senha guardada no aparelho | Senha verificada no servidor (Supabase Auth) |
| Cada aparelho tem sua própria cópia | Uma só lista de serviços/produtos/fotos, igual em todo aparelho |
| Quem tem o celular desbloqueado entra na ADM | Só entra quem tem a chave + a senha da conta |
| Trocar de celular = perder tudo e redefinir | Trocar de celular = só entrar de novo |

## Veredito de segurança esperado

- **Marcos: BAIXO → INTERMEDIÁRIO** (mesmo nível da BHRISA hoje).
- **BOM** ficaria para depois, com: Cloudflare na frente do GitHub
  Pages (para ter headers de segurança de verdade), 2FA na conta
  Supabase e no GitHub, e senha longa (frase) na conta do Marcos.
- O teto continua sendo o GitHub Pages (não deixa configurar headers
  como `Content-Security-Policy`); o site mantém o anti-clickjacking
  que já tinha.

## Arquivos desta pasta

- `template.html` / `admin-template.html` — fontes (editáveis).
- `index.html` / `admin.html` — gerados por `build.py` (fotos
  embutidas como reserva; é o que vai para o GitHub).
- `logo.svg` — logo M dourado.
- `build.py` — gera `index.html` e `admin.html` a partir dos
  templates. O `index.html` usa as 7 fotos como arquivos em `fotos/`
  (a pasta `fotos/` vai junto para o GitHub); o `admin.html` continua
  com as fotos embutidas.
- **Fonte oficial dos serviços:** `sql/01-schema.sql` — a lista de
  7 serviços e as durações no seed são a fonte oficial; os fallbacks
  embutidos em `template.html` e `admin-template.html` devem ser
  atualizados junto com qualquer mudança no seed.
- `sql/01-schema.sql` — tabelas, RLS, bucket e dados iniciais
  (serviços, produtos, fotos, **horários da semana e bloqueios**).
  **Validado num Postgres real (PGlite): roda sem erro.**
- `sql/02-fotos-urls.sql` — preenche as URLs das 7 fotos originais
  depois que elas forem subidas no bucket.
- `CONFIG.md` — os 2 valores que faltam preencher (URL e chave anon; o e-mail interno já está fixo).

## Horários (disponibilidade) — aba nova na ADM

O Marcos configura sozinho, na aba **Horários** do painel, os dias
e horários em que trabalha. O agendamento público respeita tudo:

- **Horário da semana:** para cada dia (domingo a sábado), se ele
  trabalha, a que horas abre e fecha, e a pausa do almoço
  (opcional). **Padrão inicial = o que o site já faz hoje:**
  todos os dias, 07:00–21:00, sem pausa. Nada muda no agendamento
  até o Marcos mexer aqui.
- **Dia específico:** fechar num dia (ex.: feriado) ou abrir num
  dia que seria folga (ex.: um domingo), com horários próprios ou
  com o horário da semana. O dia específico passa por cima da
  regra da semana.
- **No agendamento:** dia fechado aparece como "fechado" e não
  pode ser escolhido; nos dias abertos, só aparecem os horários
  dentro do horário configurado, de 30 em 30 min, e o serviço
  tem que caber antes de fechar (ex.: pacote de 85 min, último
  horário 19:30 quando fecha às 21:00). A pausa do almoço não
  aparece como opção.
- Os dados ficam nas tabelas `horarios_semana` e `bloqueios`
  (anon só lê, authenticated gerencia — mesmo modelo das outras).

## O que já foi testado (sem o projeto criado)

- **42 testes automatizados (jsdom), 0 erros:** site sem banco
  (usa os dados embutidos), site com banco (usa os dados remotos),
  agendamento completo até o WhatsApp, login da ADM com chave
  errada/certa (a certa usa o e-mail interno
  `marcosbarbearia@txstudio.app`, que o Marcos nunca vê),
  adicionar/remover serviço no Supabase, logout, nada salvo em
  `localStorage`, troca de abas da ADM, e a disponibilidade:
  padrão sem banco (todos os dias 07:00–21:00), segunda fechada
  na semana, pausa de almoço tirando só os horários que caem
  nela, dia específico fechado, domingo aberto com horário
  próprio, salvar semana e adicionar/remover bloqueio na ADM.
- **SQL validado (PGlite, 15 testes, 0 erros):** 7 serviços,
  7 fotos, 7 linhas de `horarios_semana` (padrão 07:00–21:00),
  `bloqueios` vazio, RLS ligado nas 5 tabelas, 4 políticas de
  disponibilidade, constraints rejeitando dia, horário e pausa
  inválidos, upserts de bloqueio e de horário funcionando.
  (O bloco de Storage não roda no PGlite — só existe no
  Supabase gerenciado; segue o padrão documentado.)
- **Nenhuma senha ou chave secreta** em nenhum arquivo desta pasta.
  Só há 2 placeholders `TROCAR` (URL e chave anon). O e-mail
  interno da conta (`marcosbarbearia@txstudio.app`) já está fixo
  no código — não é o e-mail do Marcos, ele nunca vê nem usa esse
  endereço, e o painel pede só chave + senha.

## O que falta — passos no navegador (nada disso dá para fazer por aqui)

> **Nota (08/12/2026):** os passos 1–6 abaixo já foram executados
> em 07/12/2026 e o site está no ar. Esta seção fica como registro
> de como a migração foi feita.

Fazer **nesta ordem**, no dashboard do Supabase
(https://supabase.com/dashboard), logado na conta do Lucas:

### 1. Criar o projeto novo
1. Clicar em **New project**.
2. **Name:** `Marcos Barber` — **Database Password:** gerar uma
   forte e guardar num lugar seguro (só o Lucas precisa dela) —
   **Region:** `South America (São Paulo)` (a mais perto) —
   **Plan:** Free — **Create new project**.
3. Aguardar 1 a 2 minutos até o projeto abrir.

### 2. Criar as tabelas (SQL Editor)
1. No menu esquerdo, **SQL Editor** > **New query**.
2. Colar **todo** o conteúdo de `sql/01-schema.sql` e clicar em **Run**.
   Tem que dar sucesso. Se der erro, copiar a mensagem e avisar.
3. Conferir em **Table Editor**: têm que aparecer `servicos`
   (7 linhas), `produtos` (vazia), `fotos` (7 linhas),
   `horarios_semana` (7 linhas, uma por dia da semana) e
   `bloqueios` (vazia).

### 3. Subir as 7 fotos originais (Storage)
1. No menu esquerdo, **Storage** > bucket **`fotos-marcos`**
   (criado pelo SQL) > **New folder** > nome `originais`.
2. Dentro de `originais`, subir os 7 arquivos de
   `~/workspace/marcos-cortes/`: `corte-1.jpg`, `corte-2.jpg`,
   `corte-3.jpg`, `corte-4.jpg`, `corte-6.jpg`, `corte-7.jpg`,
   `corte-8.jpg`. (O `corte-5.jpg` é foto de criança e NÃO vai.)
3. No **SQL Editor**, trocar `<PROJECT_REF>` em
   `sql/02-fotos-urls.sql` pela referência do projeto (a parte
   antes de `.supabase.co` na URL), colar e clicar em **Run**.

### 4. Criar a conta do Marcos (Authentication)
1. No menu esquerdo, **Authentication** > **Users** >
   **Add user** > **Create new user**.
2. **Email:** `marcosbarbearia@txstudio.app` — e-mail **INTERNO**,
   fixo, só como identificador da conta (o Supabase Auth exige um
   e-mail). **Não é o e-mail do Marcos**: ele nunca vai ver nem
   usar esse endereço, nada é enviado para ele, e o painel pede
   só chave + senha.
   **Password:** a senha que o Marcos vai usar (mínimo 8 caracteres;
   o Lucas já escolheu uma senha para ele em conversa — usar essa).
   Marcar **Auto Confirm User**.
3. Clicar em **Create user**.
4. Em **Authentication** > **Sign In / Providers**, desligar
   **Allow new users to sign up** (ninguém pode se cadastrar
   sozinho; só essa conta existe).

### 5. Copiar URL e chave anon
1. **Settings** (engrenagem) > **API** (ou o botão **Connect**).
2. Copiar **Project URL** e a chave **anon / publishable**
   (a pública, que vai no site). **Nunca** copiar a chave
   **service_role** (secreta) para lugar nenhum.

### 6. Preencher os placeholders e publicar
1. Em `template.html` e `admin-template.html`, trocar os 2 valores
   marcados `TROCAR` (ver `CONFIG.md`).
2. Rodar `python3 build.py` nesta pasta (regenera `index.html` e
   `admin.html`).
3. Repetir os testes: `node --check` nos scripts e, se der, o teste
   jsdom — ou pedir para o agente rodar.
4. Publicar `index.html`, `admin.html`, `logo.svg` e `README.md`
   no repositório `pitu-barbearia/PITU-Barbearia` **pelo navegador**
   (o conector do GitHub está sem escrita; o método web já
   funcionou para a BHRISA e para o Marcos).
5. Verificar ao vivo: o site tem que mostrar os serviços do banco,
   e `.../admin.html` tem que pedir chave + senha e entrar com a
   conta criada no passo 4.

## Atenção

- **A migração já está no ar desde 07/12/2026** (vitrine +
  `admin.html` com Supabase). A senha que vale é a da conta criada
  no passo 4; senhas da versão antiga (localStorage) não valem mais.
- A pasta antiga `~/workspace/marcos-barber-remodel/` continua
  intacta como reserva (versão localStorage).
- A vitrine **não cadastra clientes** (o Marcos não tem seção de
  clientes, por decisão do Lucas). O agendamento continua só via
  WhatsApp.

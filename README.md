# ♻️ ReciclaColeta Rota — Projeto Final Mobile II (Aluno 23)

Aplicativo híbrido mobile-first para ajudar moradores a acompanhar a coleta seletiva do bairro e programar lembretes no celular.

## 1. Situação-problema
Moradores esquecem os dias da coleta seletiva na sua rua e acabam misturando recicláveis com lixo comum.

## 2. Objetivo
Centralizar os dias e horários de coleta por bairro, permitindo que cada usuário organize sua agenda, registre uma localização e programe notificações para separar os materiais recicláveis.

## 3. Escopo do MVP
- **Autenticação:** login e cadastro por Supabase Auth.
- **Banco de dados (CRUD):** criação, consulta, edição e exclusão de agendas no PostgreSQL do Supabase.
- **Recurso nativo (Capacitor):** notificações locais e geolocalização.
- **Jornada de telas:** Login/Cadastro; Dias de Coleta por Bairro; Agendar Lembrete Nativo.
- **Interface:** React, Vite, Tailwind CSS e layout mobile-first.
- **Acessibilidade visual:** atalho de modo claro/escuro disponível no login e no painel; a preferência fica salva no dispositivo.
- **Módulos:** Visão geral, Agenda com calendário mensal, Lembretes, Mapa e localização, Guia de reciclagem e Meu perfil.

## 4. Tecnologias
- React + Vite
- Tailwind CSS 3
- Supabase JS (`@supabase/supabase-js`)
- Capacitor 7
- `@capacitor/geolocation`
- `@capacitor/local-notifications`

## 5. Como executar

### Pré-requisitos
Node.js LTS e npm instalados. Para Android, Android Studio e SDK Android.

### Instalação
```bash
npm install
```

### Configurar Supabase
1. Crie um projeto no Supabase.
2. Abra **SQL Editor** no painel do projeto.
3. Cole e execute o conteúdo de `supabase/schema.sql`. Esse script cria a tabela, ativa RLS e configura as políticas de acesso.
4. Opcional: para inserir três registros de demonstração na conta de teste, abra `supabase/dados_exemplo.sql`, substitua `COLOQUE_SEU_EMAIL_AQUI` pelo e-mail cadastrado em Authentication → Users e execute. A tabela vazia antes disso é normal.
5. Em **Project Settings → API Keys** (ou **Data API** para a URL), copie a Project URL e a chave pública (Publishable Key).
6. Faça uma cópia de `.env.example` com o nome `.env` e preencha:

```env
VITE_SUPABASE_URL=https://SEU-PROJETO.supabase.co
VITE_SUPABASE_ANON_KEY=SUA_CHAVE_PUBLICA
```

7. Reinicie o servidor depois de alterar o `.env`.

> Use somente a chave pública anon/publishable no aplicativo. **Nunca coloque `service_role` no frontend.** As políticas RLS do SQL protegem os dados de cada usuário.

### Executar no navegador
```bash
npm run dev
```
O Vite exibirá o endereço local no terminal. No navegador, sem credenciais do Supabase, o app abre em modo demonstração: o login é local e as agendas ficam no armazenamento do navegador. Esse modo serve para avaliar a interface, não substitui autenticação/banco reais.

### Gerar build web
```bash
npm run build
```

## 6. Configurar Android com Capacitor

Depois de instalar dependências e gerar o build web:

```bash
npx cap add android
npx cap sync android
npx cap open android
```

No Android Studio, aguarde a sincronização do Gradle e execute em um aparelho ou emulador. Para atualizar o app após mudanças no código:

```bash
npm run build
npx cap sync android
```

### Permissões Android
- **Localizações:** o plugin Geolocation solicita permissão em tempo de execução quando o usuário toca em “Capturar GPS”.
- **Notificações:** o plugin Local Notifications solicita permissão quando o usuário agenda um lembrete. Android 13 ou superior exige autorização do usuário.

Teste GPS e notificações em dispositivo Android real. No navegador, a localização depende da permissão do navegador e de contexto seguro (localhost/HTTPS). Notificações agendadas persistentes são destinadas ao app nativo.

## 7. Modelagem de dados
Tabelas `public.agenda_coleta` e `public.lembretes_coleta`. A segunda armazena os lembretes por usuário, agenda, data, horário e estado ativo. O SQL também cria índices e políticas RLS para as duas tabelas.

Tabela `public.agenda_coleta`:

| Campo | Tipo | Descrição |
|---|---|---|
| id | uuid | Identificador da agenda |
| user_id | uuid | Usuário proprietário, ligado a `auth.users` |
| bairro | text | Bairro atendido |
| dia_semana | text | Dia da coleta |
| horario | text | Horário previsto |
| latitude | float8 | Latitude opcional do ponto |
| longitude | float8 | Longitude opcional do ponto |
| created_at | timestamptz | Data de criação |
| updated_at | timestamptz | Data de atualização |

As políticas RLS permitem que cada usuário faça CRUD apenas nas próprias agendas.

## 8. Telas e funcionalidades
1. **Login/Cadastro:** autenticação pelo Supabase Auth, mensagens de retorno e persistência da sessão.
2. **Visão geral:** indicadores de agendas, pendências, coletas concluídas, lembretes ativos e próximas coletas.
3. **Agenda de coleta:** CRUD, busca por bairro, filtros por dia/status e calendário mensal com recorrência semanal.
4. **Lembretes:** seleção de agenda, data e horário; agendamento de notificação local no Android e histórico de lembretes.
5. **Mapa e localização:** captura de GPS e abertura dos pontos georreferenciados no Google Maps. A visualização ilustrativa do painel não substitui um serviço cartográfico em tempo real.
6. **Guia de reciclagem:** orientações para papel, plástico, metal, vidro e rejeitos.
7. **Meu perfil:** edição de nome e bairro padrão, e encerramento de sessão.
8. **Tema visual:** botão no topo do painel e na tela de acesso para alternar entre modo claro e modo escuro. A escolha é persistida localmente e continua ativa ao recarregar o site.

## 9. Estrutura do projeto
```text
ReciclaColeta-Rota/
├── src/
│   ├── lib/
│   │   ├── native.js
│   │   └── supabase.js
│   ├── App.jsx
│   ├── main.jsx
│   └── styles.css
├── supabase/
│   ├── schema.sql
│   └── dados_exemplo.sql
├── .env.example
├── capacitor.config.ts
├── index.html
├── package.json
├── postcss.config.js
├── tailwind.config.js
└── vite.config.js
```

## 10. Checklist do projeto
- [x] Briefing e escopo do MVP documentados.
- [x] Protótipo navegável com as três jornadas principais.
- [x] Projeto React + Vite + Tailwind + Capacitor estruturado.
- [x] Cliente Supabase e plugins nativos instalados como dependências.
- [x] SQL inicial e políticas RLS preparados.
- [ ] Criar o projeto Supabase e executar o SQL.
- [ ] Preencher as credenciais locais em `.env`.
- [ ] Criar o repositório público `mvp-aluno23-reciclacoleta` no GitHub e enviar os arquivos.
- [ ] Gerar e testar o aplicativo Android em dispositivo físico.

## 11. Repositório remoto
Nome solicitado: `mvp-aluno23-reciclacoleta`.

Após criar o repositório vazio no GitHub, execute na pasta do projeto:

```bash
git init
git add .
git commit -m "feat: inicia MVP ReciclaColeta Rota"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/mvp-aluno23-reciclacoleta.git
git push -u origin main
```

---
**Projeto Final Mobile II — Aluno 23**  
**ReciclaColeta Rota**

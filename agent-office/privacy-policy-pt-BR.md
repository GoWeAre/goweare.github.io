# Política de Privacidade do CozyBusy

**Data de vigência: 2026-12-28**

---

**Operador:** GoWeAre · **Contato:** go.we.are.official@gmail.com

O CozyBusy ("o app") é um app para Windows e Mac que roda somente no seu computador. O operador não coleta, transmite nem vende seus dados pessoais por meio do app.

**O que o app lê.** Os registros de sessão locais das ferramentas de programação com IA que você conectar, ou seja, Claude Code, Codex, Antigravity, Gemini CLI, OpenCode e Cursor (nomes de projeto, status das tarefas, horários, atividade de solicitações e ferramentas, uso) para exibi-los na tela e em notificações. Os registros originais nunca são modificados e o app não chama nenhum modelo de IA. Os arquivos da pasta de trabalho de uma sessão só são lidos quando você solicita uma pré-visualização.

**Agenda do projeto e registros do Git.** Para a tela de agenda, o app lê o `SCHEDULE.md` nas pastas de projeto que aparecem nos seus registros de sessão e usa o Git local para verificar se esse arquivo teve commit e push. Também lê os registros locais de push do Git para mostrar quantos foram feitos por dia. Ele não se conecta a repositórios remotos. O app altera o `SCHEDULE.md` somente quando você edita a agenda ou ativa o registro automático, e adiciona um texto curto de orientação ao `AGENTS.md` e ao `CLAUDE.md` somente quando você escolhe adicioná-lo.

**Informações das janelas de trabalho.** O app lê informações das janelas para vincular, abrir e organizar suas janelas de trabalho e para omitir a notificação de conclusão de um trabalho que você já está vendo. No Windows, ele verifica os títulos e os nomes de programa das janelas abertas para selecionar as de IDE e terminal compatíveis e não mantém informações das demais. No Mac, lê os títulos das janelas de IDE e terminal compatíveis somente se você conceder a permissão de Acessibilidade. Ao organizar janelas, também usa a posição e o tamanho delas. Um vínculo de janela armazena apenas os números da janela e do processo e o horário de início do programa, não o título. O app não captura o conteúdo das janelas, e nada disso é enviado ao operador.

**O que fica armazenado no seu computador.** Caminhos das pastas conectadas, layout dos andares, configurações de tela e de notificações, apelidos e anotações das sessões, vínculos de janelas e o progresso da decoração do escritório são armazenados em `%LOCALAPPDATA%\AgentOffice` no Windows e em `~/Library/Application Support/AgentOffice` no Mac. No Mac, o macOS guarda as configurações de tela e o cache em `~/Library/WebKit/com.goweare.agentoffice` e `~/Library/Caches/com.goweare.agentoffice`. Nada disso é enviado ao operador.

**Compartilhamento de dados.** O app não contém ferramentas de análise, anúncios, servidor de contas nem envio de registros. A interface e o coletor se comunicam somente dentro deste computador (127.0.0.1). Windows, macOS, Microsoft Store, Steam, WebView2 e cada ferramenta de programação com IA tratam dados de acordo com suas próprias políticas.

**Sincronização opcional de dados salvos.** Quando o Steam Cloud está ativado ou você seleciona uma pasta sincronizada, como o OneDrive, o cliente de sincronização correspondente (Steam, OneDrive etc.) transfere um arquivo de dados salvos compartilhado. Ele contém os nomes do escritório e do pet, o idioma de exibição, a iluminação e o tema, a aparência dos funcionários, do usuário e dos pets, os móveis adquiridos, a decoração do saguão, os layouts salvos, o progresso da vida no escritório e os nomes dos álbuns. Não inclui os registros de sessão originais, os caminhos de projetos, a decoração dos andares de cada projeto, os apelidos e anotações das sessões nem os vínculos de janelas. A transferência e a retenção seguem a política de cada provedor; o operador não recebe o seu arquivo de dados salvos. Desconectar a sincronização ou excluir os dados do seu computador não exclui as cópias já enviadas para a nuvem.

**Versão da Mac App Store.** Esta versão é executada no sandbox do macOS e lê arquivos somente nas pastas que você permitir na janela de seleção de pastas. Ela salva essa permissão no seu computador para poder ler as pastas na próxima vez que for aberta. Ela não lê informações de janelas de outros apps e não inclui vincular, abrir ou organizar janelas de trabalho, nem a sincronização do progresso salvo. Configurações, progresso e cache ficam na pasta própria do app, `~/Library/Containers/com.goweare.cozybusy`, e não nas pastas do Mac indicadas acima. Essa pasta pode permanecer depois que o app é apagado; para remover também os dados, encerre o app completamente pela barra de menus e apague essa pasta.

**Exclusão.** Desinstalar o app da Microsoft Store remove o armazenamento local do pacote, mas uma pasta `%LOCALAPPDATA%\AgentOffice` criada por uma versão ZIP anterior pode permanecer. Na versão Steam ou ZIP para Windows, feche o app completamente e exclua a pasta `%LOCALAPPDATA%\AgentOffice` para remover os dados criados por ele. No Mac, encerre o app completamente pela barra de menus e exclua as pastas `~/Library/Application Support/AgentOffice`, `~/Library/WebKit/com.goweare.agentoffice` e `~/Library/Caches/com.goweare.agentoffice`. Se a pasta de dados permanecer, reinstalar com o mesmo usuário mantém o seu progresso. Os registros de sessão originais não são excluídos e são gerenciados por cada ferramenta de programação.

**Contato.** O feedback que você nos enviar por e-mail é usado apenas para responder e é excluído mediante solicitação. Não envie registros de sessão brutos, chaves de API nem caminhos completos.

**Alterações.** Se algum recurso vier a exigir o envio de dados para fora do seu computador, esta política será atualizada antes e o app pedirá seu consentimento.

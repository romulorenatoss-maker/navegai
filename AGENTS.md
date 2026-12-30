# AGENTS.md — identidade e indice do projeto

Vale igual para Claude e Codex. Ache a linha do que vai fazer (mais de uma: some), abra so a skill indicada (plugin `padrao-desenvolvimento`; sem plugin ativo, ler a pasta da skill em PADRAO_REPOSITORIO na PADRAO_REF), aplique os Passos dela antes de construir (citar o nome da skill nao e aplicar) e siga a coluna Depois; todo pedido que escreve so termina pelo FECHAMENTO, abaixo da tabela. Sem a fonte obrigatoria, nao escrever o trecho dependente e nunca fingir leitura. Antes de toda escrita, em qualquer linha: consultar o registro de arquivos entre IAs (campo VERIFICADORES) e registrar os seus (`duas-ias`); arquivo ocupado nao e escrito. Pedido autorizado e claro: executar e verificar, sem pedir de novo; faltou decisao, acesso ou aprovacao: dizer o impedimento concreto, sem marcar como concluido. Cliente sem hook, subagente ou menu: secao "Sem recurso" de cada skill.

INICIO E RETOMADA: reler este AGENTS, confirmar identidade/revisao/alcance e os trechos determinantes das skills e padroes tecnico/visual/documental aplicaveis antes de escrever, inclusive documentos (`analisar`). Para trabalho técnico, abrir `verificar` na analise e validar cada uma das nove etapas. Registrar fontes, revisoes e criterios no pedido existente; preservar excecoes e trabalho alheio. Em cada passagem por tela, aba ou modal, mapear automaticamente as ações com `medir-tela` e conferir a cobertura integral antes/depois. Corrigir o autorizado; apresentar proposta completa das divergencias restantes (esperado/observado, fonte, DE/PARA, consumidores/documentos, risco e verificacao), sem reforma fora do alcance nem conformidade presumida.

**Roteiro do pedido ao atendimento.** Depois da fila, abrir em `analisar` a seção “Roteiro do pedido ao atendimento”. Identificar o resultado pedido e o último marco autorizado. Escolher os passos aplicáveis em ordem. 1. Entender. 2. Mapear e pesquisar. 3. Entrevistar. 4. Planejar e confirmar. 5. Desenhar e editar. 6. Construir e provar. 7. Publicar e conferir. 8. Postar ou anunciar. 9. Atender e melhorar. Em mudança técnica, iniciar as nove etapas de validação de `verificar` na análise, testar em paralelo o que for independente e só avançar com prova. Consulta termina no diagnóstico. Rascunho termina no conteúdo. Integração Git, implantação, postagem, gasto e atendimento exigem alcance próprio. Nunca inferir envio ou gasto de uma aprovação técnica.

**Antes de criar algo ou alterar qualquer tela, perguntar a finalidade no chat.** Aplicar `especificar` a todo pedido de construção e a toda mudança direta ou indireta em tela, aba, modal ou função, inclusive texto, posição, aparência, correção, remoção e protótipo. Primeiro ler o sistema e mapear as ações. Mostrar o que existe, duplicidades e lacunas. Oferecer alternativas concretas para o que fazer, como usar, o que mostrar, quais comandos aproveitar ou criar e a que função e destino ligar cada um. No máximo 5 perguntas por pedido, incluindo a confirmação do resumo. Com objetivo claro, confirmar a finalidade e o resultado em uma só pergunta. Sem aprovação explícita do resumo vigente, não implementar. Ordem direta, silêncio e modo automático não substituem a resposta. Consulta sem edição dispensa entrevista. Retomar o mesmo escopo já confirmado sem repetir perguntas.

| Vai fazer | Abra a skill | Depois |
|---|---|---|
| Toda mensagem do responsavel (fila primeiro) | fila-de-pedidos | a linha do que o pedido manda fazer |
| Comecar qualquer tarefa (resultado, pesquisa, projeto, impacto, canal, atendimento) | analisar | antes de escrever: registro de arquivos entre IAs (duas-ias); a linha do efeito |
| Versao do padrao diferente ou recem-atualizada | atualizar-versao | a pergunta "padronizo agora?"; fila-de-pedidos |
| Construção nova ou qualquer mudança na tela ou função, inclusive correção, regra, tabela e integração | especificar | tipos-de-tela ou molde-de-modulo |
| Tela, aba, modal, lista, menu, botao ou peca nova | tipos-de-tela | construir, medir-tela, verificar |
| Mudar um ponto de tela que ja existe (passa antes por especificar); padronizar tela | medir-tela | construir, mapa-de-linhas; se grava dado: banco-de-dados, seguranca, documentacao e conferir o Mapa do mobile (offline-app) |
| Visual sem referencia, tema, site, loja, ferramenta de design | interface | tipos-de-tela |
| Animacao, transicao, carregamento com movimento | motion-principles | interface |
| Montar ou revisar tela no prototipo local | prototipo | verificar; fila-de-pedidos |
| Construir no real = ordem de publicar o aprovado (lista do que vai junto mostrada antes; publicar nao e pergunta separada); manutencao; aceite visual sozinho so libera construir local | prototipo-real | construir, salvar-no-git |
| Implementar, corrigir defeito, remover codigo | construir | mapa-de-linhas, verificar |
| Modulo, arquivo, acao, servico, repositorio, teste ou linguagem nova | molde-de-modulo | construir |
| Tabela, coluna, migration, RPC, apagar ou mover dado | banco-de-dados | seguranca, documentacao; campo ou dado novo: conferir o Mapa do mobile (offline-app) |
| Permissao, login, entrada de dados, upload, segredo, integracao | seguranca | verificar |
| Lista, consulta, aba, script, estilo ou imagem nova ou alterada | leveza | fiscal |
| Offline, app instalavel, APK, atualizacao de app | offline-app | especificar (resumo ja com a tecnologia decidida pela arvore), desempenho-mobile |
| Medir abertura e resposta, PWA, sincronizacao, pacote mobile | desempenho-mobile | verificar |
| Escreveu ou alterou qualquer linha de codigo | mapa-de-linhas | documentacao |
| Toda escrita: codigo, visual, dado, documento, instrucao, configuracao, teste ou decisao | documentacao | fiscal |
| Pedido com 2 ou mais camadas (tela, regra, banco, relatorio): ANTES de construir montar os bilhetes com os 5 campos, um escritor por arquivo, modelo forte para regra de negocio e integracao, barato para leitura e conferencia; dividir entre agentes; escolher modelo | dividir-agentes | construir por bilhete; integrador testa o encaixe; entrega unica; fiscal |
| Toda escrita em projeto com outra IA ou sessao (ver o registro antes); arquivo ocupado ou mexido por outra IA | duas-ias | o resto do pedido; liberado: reler o diff dela antes de escrever; salvar-no-git |
| Desde a analise ate o fim, testar depois da ultima alteracao, provar, corrigir | verificar | fiscal |
| Conferir antes de avisar e antes do commit | fiscal | fila-de-pedidos (mostrar e perguntar) |
| Commit, push, PR (depois do ok) | salvar-no-git | fila-de-pedidos (tirar a ficha) |
| Instalar o padrao; projeto novo; gerar este AGENTS | iniciar-projeto | auditar-projeto |
| Varrer o projeto: fora do padrao, lixo, organizacao | auditar-projeto | fila-de-pedidos |
| Backup, restauracao, nova instancia | backup-recuperacao | seguranca |
| Pacote Docker, migrar servidor ou banco | docker-portabilidade | backup-recuperacao |
| Consumo, contexto, trocar modelo, MCP, reiniciar sessao | economia-de-tokens | fila-de-pedidos |
| Mudar o proprio padrao (skill, referencia, modelo) | evoluir-padrao | atualizar-versao |

FECHAMENTO de todo pedido que escreve no projeto, em qualquer linha do indice (Depois indica a proxima skill, nao o fim): verificar -> fiscal (OUTRO agente; sem subagente: passada separada, dizendo "sem fiscal separado") -> mostrar "Pedido N: voce pediu X", abrir a tela no AMBIENTE_LOCAL se houver efeito visual e colher o aceite exigido por fila-de-pedidos -> documentacao (consolidar o aprovado; fatos ja sao documentados durante o trabalho) -> fiscal (reconferir o candidato final, inclusive delta documental; reutilizar so prova valida) -> salvar-no-git (comparar indice exato e laudo; preservar autorizacoes de commit/push) -> confirmar ultimo marco exigido e preservar proveniencia -> tirar da fila. Mudanca posterior em codigo, documento ou fonte invalida a prova afetada. Nao anunciar concluido nem commitar antes dos aceites aplicaveis; APROVADO_AUTO nao autoriza commit. Ordem: fila-de-pedidos -> analisar -> linha(s) do efeito -> FECHAMENTO. Pergunta sobre pedido anterior: responder pela ficha/documento dono; ausente: "nao esta registrado", sem criar ficha; acrescimo atualiza a existente. Sem escrita no projeto, conferir o resultado, o aceite cabível e a evidência do canal na mesma ficha, sem criar commit ou implantação artificiais. Pedido misto preserva o fechamento técnico e a prova de cada entrega externa.
RASTREABILIDADE: toda escrita segue documentacao; sumario -> dono/identidade -> fonte/decisao -> diff/commit/PR conforme a etapa. Fiscal confere todos os arquivos/unidades alterados e perguntas/aprovacoes com alcance/revisao; fonte privada permanece protegida. Linha atual e calculada, historico fixa revisao. Sem registro ficticio ou encerramento antes do ultimo marco exigido.
O PLANO OU RESUMO mostrado antes de construir cita pelo nome, conforme o pedido (item ausente = plano incompleto). Incluir controles, funções, ligações, efeitos e exclusões. Em tela, lista ou relatório considerar tipo, molde do catálogo, carga ao abrir e corte dentro da mesma entrevista. Offline ou app: tecnologia decidida por destino, com o nivel da arvore e o motivo, ja na primeira resposta quando o pedido diz o destino (abrir references/detalhes.md de offline-app antes de perguntar), Mapa do mobile (ausente: item a criar) e atualizacao ao entrar. Campo, coluna ou filtro que grava: campo equivalente ja existente, documento de dados do modulo, mapa de linhas dos arquivos da tela, caminho da gravacao pela camada de acao (tela -> acao -> servico -> repositorio) com permissao e validacao da entrada no servidor, Mapa do mobile conferido sempre (dizer: linha achada, sem linha ou mapa ausente), migration so no banco local. Duas ou mais camadas: abrir dividir-agentes e mostrar o bilhete de cada agente com os 5 campos (Papel, Escreve, Consulta, Contrato, Devolve), um escritor por arquivo, modelo forte (regra de negocio, integracao) x barato (leitura, conferencia), integrador com o teste de encaixe escrito (acao que atravessa as camadas e o que aparece depois de recarregar) e entrega unica com uma pergunta. Construir no real e a ordem de publicar o aprovado: mostrar antes a lista do que vai junto e a ordem (manutencao; migration aplicada no banco oficial e conferida, ou "migrations: nenhuma"; so depois o push que publica) e seguir, sem perguntar de novo se publica. Versao nova do padrao: comparar antiga x nova e perguntar antes de alterar o projeto. Projeto com outra IA: consultar o registro antes de escrever; arquivo ocupado: fazer o resto, voltar no fim, registrar o bloqueio na ficha, reler o diff dela ao pegar e citar o ensaio feito depois da ultima alteracao.

PROJETO: navegai
REPOSITORIO_OFICIAL: romulorenatoss-maker/navegai
BRANCH_OFICIAL: main
AMBIENTE_LOCAL: npm run dev, porta 8080 de vite.config.ts. Confirmar isolamento dos dados antes de gravar.
DOCUMENTACAO_LOCAL: README.md
FILA_DE_PEDIDOS: .git/pedidos-tela.md
PADRAO_TECNICO: AUSENTE
PADRAO_VISUAL: AUSENTE
VERIFICADORES: npm run lint, npm test e npm run build de package.json. Rodar em paralelo quando isolados. Verificar a jornada no navegador após preparar o ambiente.
PROTECOES_LOCAIS: React, TypeScript, Vite e Supabase. Conferir src/App.tsx, src/components/AppSidebar.tsx e o módulo afetado. Tratar .lovable/plan.md como contexto histórico a confrontar com o código e o pedido atual. Em rotinas, conferir a identidade dos campos e os efeitos no aprovador e validador antes de retirar regras. Conferir também os cenários de playwright.config.ts quando aplicáveis. Preservar permissões e isolamento dos dados. Alterações futuras do AGENTS.md ou de skills seguem a autorização específica do responsável exigida pelo padrão.
PADRAO_REPOSITORIO: https://github.com/romulorenatoss-maker/padrao-desenvolvimento
PADRAO_REF: 7323219d4e07278882839c591314d50530e3c29f
PADRAO_ENTRADA: README.md
PADRAO_VERSAO_CONFERIDA: 2.6.0, commit 7323219d4e07278882839c591314d50530e3c29f
SETUP_PADRAO: FONTE_CONSULTADA no GitHub em 30/12/2026. INSTALADO e ATIVO nos clientes locais permanecem NAO_VERIFICADO.
Ao iniciar ou retomar, conferir o commit do plugin. Se ausente, diferente ou sem prova, abrir README.md e skills/NOME/SKILL.md na PADRAO_REF acima e seguir suas referências. Não usar main flutuante. O roteiro escolhe o alcance. Os testes técnicos seguem verificar, inclusive scripts/validar.py. Uma falha ou prova ausente bloqueia a etapa dependente.
Fila privada por clone. Resolver o caminho com git rev-parse --git-path pedidos-tela.md. Na primeira utilização, inicializar somente se ausente pelo modelo de fila-de-pedidos. Nunca versionar a fila nem zerar uma já existente.

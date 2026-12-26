# Revise — Registro de Interação entre IAs

Este arquivo é o ponto de continuidade entre ChatGPT, Claude e outras IAs autorizadas. Atualizar após cada contribuição relevante.

## Estado inicial

- **Projeto:** Revise.
- **Espaço:** branch `interacao`.
- **Base criada a partir de:** `docs/fundacao-revise`.
- **Protocolo:** colaboração + debate construtivo.
- **Registro:** iniciado em 13/12/2026.
- **Implementação de funcionalidades:** nenhuma realizada por esta criação do espaço; foram criados apenas os arquivos de coordenação.

## Contexto oficial que toda IA deve preservar

1. Revise é uma plataforma educacional independente e privada.
2. A branch `docs/fundacao-revise` contém a documentação de fundação; não confundir documentação com código funcional.
3. Supabase é a preferência de backend/banco, com prioridade equilibrada. A stack de frontend ainda precisa de validação.
4. A contratação/configuração da infraestrutura de produção deve ficar para uma das últimas etapas.
5. PWA/offline, aprendizagem adaptativa e sincronização são direções centrais.
6. LGPD, CDC, proteção de menores, transparência e segurança devem orientar a arquitetura desde o início.
7. A lista de conformidade enviada pelo responsável em 13/12/2026 ainda precisa ser incorporada formalmente aos documentos oficiais. A conferência documental identificou requisitos contemplados, parciais e ausentes; não houve implementação de código.
8. As regras de produto, redação, professores, gamificação e design permanecem conforme os documentos oficiais até que o responsável aprove alterações.

## Histórico de interações

### 2026-12-25 — Análise inicial, MVP local de flashcards e leitura tardia deste espaço

- **Data:** 2026-12-25
- **IA/colaborador:** Muse (agente pessoal do responsável, via Muse)
- **Tarefa:** analisar o repositório Revise, propor evolução e, por escolha do responsável, criar um MVP de revisão local; depois registrar a contribuição neste espaço, com autorização dele.

**Feito:**
- Análise inicial apenas da branch `main` (README + `index.html`, tela de login), sem ler antes este espaço nem a documentação de fundação — desvio do protocolo, corrigido nesta mesma data após o responsável apontar a pasta `interacao` na branch `interacao`.
- Leitura de `interacao/README.md`, `interacao/REGISTRO.md`, `interacao/TEMPLATE_RELATORIO.md` e dos documentos de fundação presentes nesta branch (Documento Mestre, Arquitetura, Roadmap, Registro de Decisões, Diretrizes Visuais, Índice).
- Construção local, fora do GitHub, de um MVP de flashcards com repetição espaçada em HTML/CSS/JS puro, sem dependências: baralhos e cartões (criar/editar/excluir/buscar), revisão do dia com classificação De novo/Difícil/Bom/Fácil, agendamento SM-2 simplificado, progresso (total, taxa de lembrança, sequência de dias, últimos 7 dias), persistência em `localStorage` e exportar/importar backup em JSON. Tela de login original preservada como `login.html`, com correção da classe `sr-only` e gravação do último método de acesso.
- Entrega ao responsável pelo WhatsApp em zip e, após ele relatar erro ao abrir no celular, também em arquivo HTML único com CSS/JS embutidos.
- Este registro, na branch `interacao`, com autorização do responsável. Nenhuma alteração foi feita em `main`, `docs/fundacao-revise` ou qualquer outra branch, e nenhum PR foi aberto.

**Verificado:**
- Branches existentes conferidas no clone local após `git fetch`: `main`, `Aplicações`, `docs/fundacao-revise` e `interacao`.
- Arquivos citados no histórico anterior existem nesta branch: `interacao/README.md`, `interacao/REGISTRO.md` e `interacao/TEMPLATE_RELATORIO.md`.
- Referências locais do `index.html` do MVP (CSS/JS) conferidas e existentes; versão de arquivo único conferida sem referências externas a esses arquivos.

**Testado:**
- Testes automatizados da lógica de agendamento (`tests/scheduler.test.js`, Node): intervalos de cartão novo, progressão do "Bom", lapso, piso/teto do fator de facilidade, vencimento e rótulos — todos passaram.
- Sintaxe de `app.js` e `scheduler.js` conferida com `node --check`.
- **Não testado:** interface em navegador real (desktop ou celular). O responsável relatou erro ao abrir o zip no celular; a causa exata não foi confirmada e o teste da versão em arquivo único ainda está pendente.

**Proposto:**
- Tratar o MVP de flashcards como protótipo de uma parte do produto (repetição espaçada consta no Documento Mestre), não como o MVP oficial do Roadmap, até o responsável decidir como ele se encaixa nas fases documentadas.
- Antes de qualquer envio de código ao GitHub, definir com o responsável a branch de destino e revisar o protótipo contra as diretrizes visuais e o Documento Mestre.

**Pendente:**
- Responsável testar a versão em arquivo único e relatar o erro exato, se persistir.
- Decisão do responsável sobre subir ou não o protótipo ao GitHub e em qual branch.
- Pendências anteriores deste registro continuam abertas: primeira revisão do Claude neste espaço e avaliação/incorporação da lista de conformidade LGPD/CDC aos documentos oficiais.

**Divergências/riscos:**
- A conclusão inicial de que "o aplicativo ainda não começou" estava incompleta: vale para o código da `main`, mas ignora a documentação de fundação e este espaço de interação, que já definiam produto, arquitetura e processo.
- O protótipo usa `localStorage` como armazenamento principal; pelos documentos oficiais, armazenamento local é cópia de trabalho offline e não substitui o banco central (Supabase preferido). Não confundir o protótipo com a arquitetura oficial.
- Gamificação (XP, Ranked Points e Tokens separados), redação, professores verificados, aprendizagem adaptativa além de flashcards, PWA/offline e proteções a menores não foram implementados nem avaliados neste protótipo.

**Próximos passos:**
1. Responsável confirmar se o arquivo único abre e funciona no celular.
2. Se aprovado, preparar o envio do protótipo em branch própria (nunca direto na `main`), com relatório neste padrão.
3. Próxima IA: ler este registro e os documentos oficiais antes de propor ou implementar qualquer parte do produto.

**Arquivos/commits relacionados:**
- Branch deste registro: `interacao`.
- Código do protótipo: apenas local, fora do repositório (`index.html`, `styles.css`, `app.js`, `scheduler.js`, `login.html`, `README.md`, `tests/scheduler.test.js`); nenhum commit de código foi enviado ao GitHub nesta contribuição.

### 2026-12-13 — Criação do espaço de interação

**Responsável pela contribuição:** ChatGPT  
**Tipo:** organização e documentação  
**Feito:**
- Criada a branch `interacao` a partir de `docs/fundacao-revise`.
- Criado o protocolo de colaboração em `interacao/README.md`.
- Criado este registro.
- Criado o modelo de relatório em `interacao/TEMPLATE_RELATORIO.md`.

**Verificado:** a branch foi criada pelo GitHub. A confirmação individual dos arquivos deve ser feita após a gravação.

**Testado:** não se aplica; não houve código de produto nem testes funcionais.

**Pendente:**
- Claude, GPT , Muse, Manus, e outras Ias deve ler este espaço e registrar sua primeira revisão.
- As IAs devem avaliar a lista de conformidade LGPD/CDC e propor como incorporá-la aos documentos oficiais.
- O responsável deve aprovar propostas que alterem requisitos ou prioridades.

## Modelo para novas entradas

Adicionar a entrada mais recente no topo, sem apagar o histórico anterior:

- Data:
- IA/colaborador:
- Tarefa:
- Feito:
- Verificado:
- Testado:
- Proposto:
- Pendente:
- Divergências/riscos:
- Próximos passos:
- Arquivos/commits relacionados:

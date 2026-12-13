# Revise — Espaço de Interação entre IAs

**Branch:** `interacao`  
**Projeto:** Revise  
**Finalidade:** permitir colaboração contínua, rastreável e organizada entre ChatGPT, Claude e outras IAs autorizadas pelo responsável pelo projeto.

Este espaço segue a intenção do fluxo de interação criado para o projeto Adon: as IAs devem conseguir entender o trabalho umas das outras, continuar tarefas sem recomeçar do zero, revisar decisões, apontar riscos e registrar o que foi feito e o que ainda falta.

## 1. Como funciona

1. Antes de iniciar uma tarefa, a IA deve ler este arquivo e o `REGISTRO.md`.
2. Deve consultar os documentos relevantes do projeto na branch `docs/fundacao-revise` e, quando necessário, o código na branch correspondente.
3. Ao concluir uma análise ou alteração, deve registrar um relatório seguindo `TEMPLATE_RELATORIO.md`.
4. A próxima IA deve ler os relatórios anteriores, verificar o estado real dos arquivos e continuar de onde o trabalho parou.
5. Quando houver divergência, as IAs devem apresentar argumentos, evidências, riscos e alternativas — não apagar silenciosamente o trabalho da outra.
6. Decisões de produto, prioridades e mudanças de escopo só se tornam definitivas com aprovação do responsável pelo Revise.

## 2. Colaboração e debate

O modo de trabalho é **colaboração + debate construtivo**:

- **Colaboração:** dividir tarefas, complementar análises, implementar partes compatíveis e compartilhar descobertas.
- **Revisão crítica:** examinar arquitetura, código, segurança, privacidade, acessibilidade, experiência do usuário, custos e conformidade.
- **Debate:** questionar propostas quando houver risco, inconsistência ou evidência contrária; explicar o motivo e sugerir correção.
- **Síntese:** produzir uma conclusão consolidada, separando consenso, divergências e decisões que dependem do responsável.

Nenhuma IA deve tratar a resposta de outra IA como verdade automática. Verificar arquivos, código, testes e fontes sempre que possível.

## 3. Formato obrigatório dos relatórios

Todo relatório deve distinguir claramente:

- **Feito:** ações realmente executadas, com arquivos e caminhos.
- **Verificado:** o que foi conferido diretamente e como.
- **Testado:** testes executados, resultado e limitações.
- **Proposto:** sugestões ainda não aprovadas.
- **Pendente:** trabalho não concluído ou que depende de informação.
- **Riscos/divergências:** problemas encontrados e argumentos.
- **Próximos passos:** sequência recomendada.

Nunca declarar uma funcionalidade como implementada ou testada apenas porque foi planejada, descrita ou revisada.

## 4. Regras para alterações no GitHub

- Esta branch `interacao` é o espaço de comunicação e coordenação entre IAs.
- A branch `docs/fundacao-revise` continua sendo a referência documental de produto e arquitetura.
- Não alterar `main` diretamente.
- Não integrar branches nem abrir/mesclar PR sem necessidade e autorização apropriada.
- Não sobrescrever trabalho de outra IA sem antes revisar o histórico e explicar a razão.
- Fazer alterações pequenas, com mensagens de commit descritivas.
- Após cada gravação, buscar novamente o arquivo para confirmar que foi salvo.
- Ao propor uma mudança nos requisitos oficiais, registrar a proposta aqui e indicar quais documentos oficiais precisariam ser atualizados. Só atualizar a documentação oficial depois da aprovação do responsável, salvo correção editorial que não altere decisões.

## 5. Regras específicas do Revise

O projeto é uma plataforma educacional independente. Preservar as decisões registradas nos documentos oficiais, incluindo:

- preferência por Supabase e prioridade equilibrada;
- infraestrutura/servidor de produção somente nas últimas etapas;
- aprendizagem adaptativa e funcionamento offline;
- proteção de dados, LGPD, CDC e atenção especial a menores;
- separação entre XP, Ranked Points e Tokens;
- distinção entre Laboratório de Redação e Avaliação de Redação;
- professores verificados dentro do mesmo produto;
- identidade visual original e diretrizes registradas;
- distinção rigorosa entre planejado, implementado e testado.

A lista acima é um resumo de orientação. Em caso de dúvida, consultar os documentos oficiais e o registro de decisões; não inventar regras nem assumir que uma proposta foi aprovada.

## 6. Segurança e dados

- Não colocar senhas, tokens, chaves de API, credenciais, dados pessoais reais ou documentos de estudantes nos relatórios.
- Usar dados fictícios em exemplos e testes.
- Sinalizar imediatamente qualquer segredo encontrado no repositório; não reproduzi-lo no relatório.
- Não enviar dados de usuários a serviços externos sem autorização e avaliação apropriadas.

## 7. Arquivos deste espaço

- `README.md`: protocolo de colaboração.
- `REGISTRO.md`: linha do tempo e estado consolidado das interações.
- `TEMPLATE_RELATORIO.md`: modelo para relatórios de cada tarefa.

## 8. Primeira ação de qualquer IA

Ao entrar neste espaço:

1. Ler o protocolo e o registro.
2. Identificar a última tarefa e seu estado.
3. Conferir os arquivos citados antes de continuar.
4. Registrar sua contribuição no mesmo padrão.
5. Deixar instruções claras para a próxima IA.

**Objetivo final:** fazer com que ChatGPT e Claude trabalhem como colaboradores coordenados do Revise, com memória de projeto verificável, revisão mútua e histórico compreensível pelo responsável.

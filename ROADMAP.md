# Revise — Roadmap
**Versão:** 0.1 — 02/12/2026  
**Status:** planejamento inicial; prazos não definidos.

## Princípios de execução
- Construir em incrementos pequenos e verificáveis.
- Priorizar uma experiência funcional para o estudante antes de recursos complexos.
- Não integrar serviços pagos sem avaliar custos e alternativas.
- Preservar o trabalho existente e desenvolver inicialmente em branch própria.
- Cada entrega deve ter critérios de aceite e testes.

## Fase 0 — Fundação e auditoria
**Estado:** EM ANDAMENTO
- [x] Auditar repositório, branches, commits e arquivos existentes.
- [x] Criar branch isolada para documentação inicial.
- [ ] Revisar e aprovar Documento Mestre.
- [ ] Revisar e aprovar arquitetura técnica.
- [ ] Definir critérios de pronto, testes e fluxo de contribuição.
- [ ] Confirmar estratégia de colaboração GPT/Claude.

**Saída:** requisitos organizados e arquitetura aprovada antes de ampliar o código.

## Fase 1 — MVP de aprendizagem
**Prioridade:** máxima
- [ ] Aplicação base responsiva e navegação.
- [ ] Cadastro/login reais e recuperação de conta.
- [ ] Perfil e preferências do estudante.
- [ ] Catálogo inicial de disciplinas e assuntos.
- [ ] Banco inicial de questões revisadas.
- [ ] Resposta, correção e explicação.
- [ ] Registro de tentativas, acertos e erros.
- [ ] Painel de progresso básico.
- [ ] Persistência e sincronização inicial.

**Critério de aceite:** estudante consegue criar conta, entrar, resolver atividades, receber explicações e consultar progresso salvo.

## Fase 2 — Aprendizagem adaptativa e offline
- [ ] Modelo de domínio por assunto.
- [ ] Revisão de conteúdos com base em desempenho e esquecimento.
- [ ] Flashcards e repetição espaçada.
- [ ] Caderno de erros.
- [ ] Download seletivo de conteúdos.
- [ ] Operação offline para atividades baixadas.
- [ ] Fila de sincronização e resolução de conflitos.
- [ ] Testes de perda/retorno de conexão.

**Critério de aceite:** atividades baixadas continuam utilizáveis offline e sincronizam sem duplicar ou perder tentativas.

## Fase 3 — Gamificação
- [ ] XP e progressão.
- [ ] Patentes e medalhas.
- [ ] Missões e streak.
- [ ] Meta diária e tempo de aprendizagem de qualidade.
- [ ] Ranked Points e ciclos.
- [ ] Categorias, níveis e proteções contra fraude.
- [ ] Histórico de conquistas.

**Dependências:** critérios de pontuação e níveis aprovados antes de publicar rankings.

## Fase 4 — Redação e professores
- [ ] Laboratório de Redação separado da avaliação.
- [ ] Orientação e revisão de texto pela IA.
- [ ] Limite de 5 envios semanais para avaliação da IA.
- [ ] Avaliação pelas cinco competências do ENEM.
- [ ] Encaminhar somente redação com nota 1000 da IA para professor verificado.
- [ ] Cadastro e verificação de professores.
- [ ] Área do professor no mesmo produto.
- [ ] Fila, capacidade, distribuição e avaliação humana.
- [ ] Biblioteca de exemplos com autorização.
- [ ] Consentimentos separados para publicação e uso em melhoria/treinamento de IA.

**Critério de aceite:** fluxo completo testado com dados fictícios, incluindo redação abaixo de 1000 e redação com nota 1000.

## Fase 5 — Monetização e parcerias
- [ ] Definir Free/Premium.
- [ ] Medir custo real dos recursos de IA.
- [ ] Implementar tokens com transparência de custo.
- [ ] Anúncios voluntários, se viáveis e adequados à idade.
- [ ] Assinaturas e pagamentos.
- [ ] Política de cancelamento, reembolso e suporte.
- [ ] Avaliar fornecedores de verificação de identidade/documentos.
- [ ] Mapear parcerias institucionais sem dependência operacional.

## Fase 6 — Segurança, qualidade e lançamento
- [ ] Revisão de segurança e privacidade.
- [ ] Revisão jurídica LGPD/CDC e regras para menores.
- [ ] Testes de acessibilidade.
- [ ] Testes mobile, desktop e navegadores.
- [ ] Testes de carga e recuperação.
- [ ] Backups, monitoramento e resposta a incidentes.
- [ ] Termos, política de privacidade e canal de suporte.
- [ ] Piloto fechado e correções.
- [ ] Lançamento gradual.

## Fora do primeiro MVP
- Programa de bolsas.
- Parceria governamental como requisito para operar.
- Rankings públicos completos.
- Biblioteca pública de redações.
- Avaliação humana em larga escala.
- Recursos avançados de IA com custo elevado.

## Regra de progresso
Uma tarefa só passa a **IMPLEMENTADO** após estar no código. Só passa a **TESTADO** quando houver evidência de teste. O roadmap deve ser atualizado a cada entrega.

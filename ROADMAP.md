# Revise — Roadmap
**Versão:** 0.2 — 07/12/2026  
**Status:** planejamento incremental; prazos não definidos.

## Princípios de execução
- Construir em incrementos pequenos e verificáveis.
- Priorizar uma experiência funcional para o estudante antes de recursos complexos.
- Preservar o trabalho existente e desenvolver inicialmente em branch própria.
- Não integrar serviços pagos sem avaliar custos e alternativas.
- **Deixar contratação e configuração da infraestrutura de produção/servidor para uma das últimas etapas.**
- Preparar desde cedo a arquitetura para integração futura, sem antecipar custos de produção.
- Cada entrega deve ter critérios de aceite e testes.
- Registrar separadamente o que foi decidido, proposto, implementado e testado.

## Fase 0 — Fundação, documentação e auditoria
**Estado:** EM ANDAMENTO
- [x] Auditar repositório, branches, commits e arquivos existentes.
- [x] Criar branch isolada para documentação inicial.
- [x] Consolidar visão de produto, requisitos principais e decisões atuais.
- [x] Registrar preferência por Supabase e prioridade equilibrada.
- [x] Registrar decisão de deixar servidor de produção para o final.
- [ ] Revisar e aprovar Documento Mestre.
- [ ] Validar stack de frontend e organização do código.
- [ ] Definir critérios de pronto, testes e fluxo de contribuição.
- [ ] Confirmar processo de colaboração GPT/Claude e revisão de alterações.

**Saída:** requisitos organizados e fundação técnica definida antes de ampliar o código.

## Fase 1 — Estrutura da interface e MVP de aprendizagem
**Prioridade:** máxima
- [ ] Preparar estrutura do projeto frontend (React + TypeScript + Vite, se validado).
- [ ] Organizar navegação, componentes e estilos.
- [ ] Construir interface responsiva mobile-first.
- [ ] Cadastro/login reais e recuperação de conta, quando o backend de desenvolvimento estiver preparado.
- [ ] Perfil e preferências do estudante.
- [ ] Catálogo inicial de disciplinas e assuntos.
- [ ] Banco inicial de questões revisadas.
- [ ] Resposta, correção e explicação.
- [ ] Registro de tentativas, acertos e erros.
- [ ] Painel de progresso básico.

**Critério de aceite:** estudante consegue criar conta, entrar, resolver atividades, receber explicações e consultar progresso salvo em ambiente de desenvolvimento/teste.

## Fase 2 — Modelo de dados e integração de desenvolvimento
- [ ] Modelar entidades, relações, índices e regras de integridade.
- [ ] Preparar ambiente de banco de dados para desenvolvimento/teste.
- [ ] Definir políticas de acesso e RLS desde o desenho.
- [ ] Integrar autenticação e persistência em ambiente não produtivo.
- [ ] Criar migrações versionadas e dados fictícios de teste.
- [ ] Definir exportação e estratégia de portabilidade dos dados.

**Observação:** esta fase não exige contratar servidor de produção. A preferência por Supabase orienta a solução, mas o ambiente definitivo será provisionado mais tarde.

## Fase 3 — Aprendizagem adaptativa e offline
- [ ] Modelo de domínio por assunto.
- [ ] Revisão de conteúdos com base em desempenho e esquecimento.
- [ ] Flashcards e repetição espaçada.
- [ ] Caderno de erros.
- [ ] Download seletivo de conteúdos.
- [ ] Operação offline para atividades baixadas.
- [ ] Fila de sincronização e resolução de conflitos.
- [ ] Testes de perda/retorno de conexão e uso em mais de um aparelho.

**Critério de aceite:** atividades baixadas continuam utilizáveis offline e sincronizam sem duplicar ou perder tentativas.

## Fase 4 — Gamificação
- [ ] XP e progressão.
- [ ] Patentes e medalhas.
- [ ] Missões e streak.
- [ ] Meta diária e tempo de aprendizagem de qualidade.
- [ ] Ranked Points e ciclos.
- [ ] Categorias, níveis e proteções contra fraude.
- [ ] Histórico de conquistas.

**Dependências:** critérios de pontuação, níveis e região aprovados antes de publicar rankings.

## Fase 5 — Redação e professores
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

## Fase 6 — Monetização e parcerias
- [ ] Definir Free/Premium.
- [ ] Medir custo real dos recursos de IA.
- [ ] Implementar tokens com transparência de custo.
- [ ] Anúncios voluntários, se viáveis e adequados à idade.
- [ ] Assinaturas e pagamentos.
- [ ] Política de cancelamento, reembolso e suporte.
- [ ] Avaliar fornecedores de verificação de identidade/documentos.
- [ ] Mapear parcerias institucionais sem dependência operacional.

## Fase 7 — Segurança, qualidade e preparação de lançamento
- [ ] Revisão de segurança e privacidade.
- [ ] Revisão jurídica LGPD/CDC e regras para menores.
- [ ] Testes de acessibilidade.
- [ ] Testes mobile, desktop e navegadores.
- [ ] Testes de carga e recuperação.
- [ ] Backups, monitoramento e resposta a incidentes.
- [ ] Termos, política de privacidade e canal de suporte.
- [ ] Piloto fechado e correções.

## Fase 8 — Infraestrutura de produção e lançamento
**Intencionalmente próxima do final.**
- [ ] Dimensionar uso esperado e custos reais.
- [ ] Escolher/configurar plano e região de produção do Supabase.
- [ ] Configurar hospedagem, domínio, ambientes e variáveis seguras.
- [ ] Configurar backups, monitoramento, alertas e recuperação.
- [ ] Revisar RLS, Storage, Edge Functions e limites de abuso em produção.
- [ ] Executar migração inicial e testes de ponta a ponta.
- [ ] Lançamento gradual e monitoramento.

**Regra:** não contratar infraestrutura de produção antecipadamente apenas para “deixar pronta”. Desenvolver e testar com ambiente local ou não produtivo quando possível.

## Fora do primeiro MVP
- Programa de bolsas.
- Parceria governamental como requisito para operar.
- Rankings públicos completos.
- Biblioteca pública de redações.
- Avaliação humana em larga escala.
- Recursos avançados de IA com custo elevado.

## Regra de progresso
Uma tarefa só passa a **IMPLEMENTADO** após estar no código. Só passa a **TESTADO** quando houver evidência de teste. O roadmap deve ser atualizado a cada entrega.

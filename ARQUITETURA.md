# Revise — Arquitetura Técnica
**Versão:** 0.1 — 02/12/2026  
**Status:** proposta para avaliação. Nenhuma tecnologia abaixo deve ser considerada contratada ou definitivamente aprovada até revisão.

## 1. Objetivos técnicos

- Experiência mobile-first, responsiva e instalável.
- Produto independente, com frontend e serviços sob controle do projeto.
- Segurança e privacidade desde o início.
- Capacidade de crescer sem reescrever o núcleo.
- Recursos essenciais utilizáveis offline.
- Sincronização confiável quando a conexão voltar.
- Custos de infraestrutura e IA observáveis e controláveis.

## 2. Proposta de stack

| Camada | Opção recomendada | Observações |
|---|---|---|
| Frontend | React + TypeScript + Vite | Ecossistema amplo e boa base para PWA |
| Interface | CSS modular ou Tailwind | Escolher uma abordagem e manter consistência |
| PWA/offline | Service Worker + IndexedDB | Cache de app e dados locais; não guardar segredos no cliente |
| Backend/API | Supabase inicialmente ou API própria | Decidir após comparar custo, controle e requisitos |
| Banco de dados | PostgreSQL | Dados relacionais, integridade e consultas |
| Autenticação | Serviço dedicado (ex.: Supabase Auth ou equivalente) | OAuth/e-mail; passkeys conforme suporte |
| Arquivos | Armazenamento privado com URLs temporárias | Redações e documentos nunca públicos por padrão |
| IA | Camada de serviço no backend | Chaves nunca no frontend; limites, logs e custos |
| Hospedagem | Cloudflare Pages/Vercel ou equivalente | Separar frontend e serviços quando necessário |
| Observabilidade | Logs, métricas e alertas | Não registrar conteúdo sensível desnecessário |

Essas escolhas são propostas. Antes da adoção, comparar limites gratuitos, preços, localização/processamento dos dados, exportabilidade, segurança e dependência de fornecedor.

## 3. Visão lógica

```text
Navegador / PWA
  ├── Interface do estudante
  ├── Área do professor
  ├── Área do responsável (quando aplicável)
  ├── Cache e banco local (IndexedDB)
  └── Fila de sincronização
          |
          v
      API / Backend
  ├── Autenticação e autorização
  ├── Perfil e faixa etária
  ├── Questões e tentativas
  ├── Aprendizagem adaptativa
  ├── Redação e avaliações
  ├── Professores e distribuição
  ├── XP / Ranked / Tokens
  ├── Assinaturas e pagamentos
  └── Auditoria e moderação
          |
          v
      PostgreSQL + armazenamento privado
          |
          ├── Provedor de IA (chamado apenas pelo backend)
          ├── Pagamentos
          ├── E-mail/notificações
          └── Verificação documental, se contratada
```

## 4. Domínios principais do sistema

1. **Identidade e acesso:** contas, sessões, métodos de login, idade e permissões.
2. **Aprendizagem:** disciplinas, assuntos, questões, alternativas, tentativas e explicações.
3. **Adaptação:** domínio por assunto, histórico, revisão recomendada e sinais de esquecimento.
4. **Gamificação:** XP, patentes, medalhas, missões, streak e Ranked Points.
5. **Redação:** rascunhos, envios semanais, avaliações de IA, notas por competência e comentários.
6. **Professores:** perfil profissional, documentos de verificação, status de aprovação, disponibilidade e capacidade.
7. **Privacidade e consentimentos:** finalidade, versão do termo, responsável, data, revogação e trilha de auditoria.
8. **Monetização:** plano, assinatura, tokens, custos, transações e anúncios.
9. **Conteúdo offline:** pacotes baixados, versão do conteúdo e fila de sincronização.

## 5. Regras de segurança essenciais

- Aplicar autorização no servidor em toda operação sensível; ocultar botão na interface não é segurança.
- Princípio do menor privilégio e separação de papéis estudante/professor/responsável/administrador.
- Documentos de identidade e formação em armazenamento privado, com acesso restrito.
- Não expor nome civil em rankings ou páginas públicas por padrão.
- Não permitir contato privado livre entre professor e aluno fora dos canais moderados do produto.
- Proteger dados de menores e implementar os fluxos legais aplicáveis antes de liberar funcionalidades correspondentes.
- Separar consentimento para avaliação, publicação e uso de conteúdo para melhoria/treinamento de IA.
- Chaves e segredos somente no backend.
- Rate limiting, proteção contra abuso, logs de auditoria e monitoramento.
- Procedimentos de exportação, correção e exclusão de dados.

## 6. Estratégia offline

- Cachear o shell do aplicativo e recursos estáticos.
- Armazenar localmente somente dados necessários ao uso offline.
- Disponibilizar conteúdos baixados e tentativas locais.
- Cada tentativa deve possuir identificador único para evitar duplicação na sincronização.
- Sincronizar quando houver conexão.
- Resolver conflitos com regras explícitas e preservar histórico.
- Não executar avaliação avançada de IA offline como se fosse serviço disponível; indicar claramente quando a conexão for necessária.
- Avaliação de redação e envio para professor exigem conexão.

## 7. Dados — entidades iniciais

Modelo conceitual, não esquema SQL final:
- users
- student_profiles
- guardian_relationships
- consent_records
- teacher_profiles
- teacher_verifications
- subjects
- topics
- questions
- answer_options
- attempts
- mastery_records
- study_sessions
- flashcards
- essay_drafts
- essay_submissions
- ai_essay_evaluations
- human_essay_reviews
- teacher_assignments
- publication_permissions
- ai_training_permissions
- xp_transactions
- ranked_scores
- achievements
- token_transactions
- subscriptions
- audit_events

Dados pessoais, documentos, redações e dados de aprendizagem exigem políticas de acesso, retenção e exclusão próprias.

## 8. Decisões técnicas pendentes

1. Aprovar ou substituir React + TypeScript + Vite.
2. Escolher Supabase, Firebase ou backend próprio após análise de requisitos e custos.
3. Definir provedor de autenticação e recuperação de conta.
4. Definir estratégia de armazenamento e região de dados.
5. Definir política de backup e recuperação.
6. Definir modelo de sincronização e conflitos.
7. Definir provedor de IA e limites por plano.
8. Definir solução de pagamento e anúncios apropriada para menores.
9. Definir estratégia de testes automatizados e deploy.

## 9. Critérios mínimos de qualidade

- TypeScript com verificação de tipos.
- Lint e formatação consistentes.
- Testes unitários para regras de negócio.
- Testes de integração para autenticação, autorização e persistência.
- Testes ponta a ponta para fluxos principais.
- Revisão de segurança antes de produção.
- CI para executar verificações em cada pull request.
- Ambientes separados para desenvolvimento, teste e produção.
- Nenhuma chave secreta em commits ou arquivos públicos.

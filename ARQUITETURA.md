# Revise — Arquitetura Técnica
**Versão:** 0.2 — 07/12/2026  
**Status:** direção arquitetural recomendada. Preferência por Supabase confirmada; implementação, stack final e infraestrutura de produção ainda não estão concluídas.

## 1. Objetivos técnicos
- Experiência mobile-first, responsiva e instalável.
- Produto independente, com frontend e serviços sob controle do projeto.
- Segurança e privacidade desde o início.
- Capacidade de crescer sem reescrever o núcleo.
- Recursos essenciais utilizáveis offline.
- Sincronização confiável quando a conexão voltar.
- Custos de infraestrutura e IA observáveis e controláveis.
- Adiar contratação/configuração do servidor de produção para uma das últimas etapas.

## 2. Decisões e preferências atuais
- **Preferência de backend e banco:** Supabase, confirmada pelo responsável pelo produto.
- **Prioridade:** equilíbrio entre custo, simplicidade, segurança e capacidade de crescimento.
- **Banco relacional recomendado:** PostgreSQL.
- **Servidor/infraestrutura de produção:** não contratar nem configurar agora; essa etapa fica próxima do lançamento.
- **Frontend recomendado:** React + TypeScript + Vite, sujeito à validação técnica durante a fundação.
- **Offline recomendado:** PWA, Service Worker e IndexedDB.
- A preferência por Supabase não significa que um projeto já foi criado, conectado ou contratado.

## 3. Stack proposta

| Camada | Recomendação | Estado |
|---|---|---|
| Frontend | React + TypeScript + Vite | Proposta a validar |
| Interface | CSS modular; Tailwind é opção | Pendente |
| PWA/offline | Service Worker + IndexedDB | Proposta |
| Backend e serviços | Supabase | Preferência confirmada; não integrado |
| Banco de dados | PostgreSQL via Supabase | Direção recomendada |
| Autenticação | Supabase Auth | Proposta de integração |
| Arquivos | Supabase Storage privado | Proposta de integração |
| Operações protegidas | Supabase Edge Functions e/ou backend dedicado | Proposta |
| IA | Serviço chamado somente pelo backend | Requisito de segurança |
| Hospedagem frontend | Cloudflare Pages/Vercel ou equivalente | Escolher perto do lançamento |
| Domínio/produção | Configuração próxima ao lançamento | Adiado |
| Observabilidade | Logs, métricas e alertas | Necessário antes da produção |

## 4. Conceito das camadas
1. **Interface:** mostra telas, navegação, atividades, painéis, redações e rankings.
2. **Lógica do produto:** regras de aprendizagem, tentativas, pontuação, limites semanais, atribuições e permissões.
3. **Backend:** valida identidade, autorização e regras sensíveis; executa operações privilegiadas.
4. **Banco:** mantém registros centrais e relações entre usuários, atividades, progresso e demais módulos.
5. **Armazenamento local:** mantém conteúdos baixados e tentativas pendentes para uso offline.
6. **Serviços externos:** IA, pagamentos, e-mail e verificação documental, sempre integrados por camada protegida.

Vite é ferramenta de desenvolvimento/build do frontend; não é banco de dados, servidor de produção nem backend.

## 5. Visão lógica

Navegador / PWA
- Interface do estudante
- Área do professor
- Área do responsável (quando aplicável)
- Cache de recursos
- IndexedDB (dados offline)
- Fila de sincronização
          |
          v
Camada de aplicação
- Regras de aprendizagem
- Validação de tentativas
- Adaptação e recomendações
- XP / Ranked / Tokens
- Fluxos de redação
          |
          v
Supabase (quando integrado)
- Auth
- PostgreSQL
- Storage privado
- Row Level Security (RLS)
- Edge Functions
          |
          +-- Provedor de IA
          +-- Pagamentos
          +-- E-mail/notificações
          +-- Verificação documental, se contratada

## 6. Organização dos domínios
1. **Identidade e acesso:** contas, sessões, métodos de login, idade e permissões.
2. **Aprendizagem:** disciplinas, assuntos, questões, alternativas, tentativas e explicações.
3. **Adaptação:** domínio por assunto, histórico, revisão recomendada e sinais de esquecimento.
4. **Gamificação:** XP, patentes, medalhas, missões, streak e Ranked Points.
5. **Redação:** rascunhos, envios semanais, avaliações de IA, notas por competência e comentários.
6. **Professores:** perfil profissional, documentos de verificação, aprovação, disponibilidade e capacidade.
7. **Privacidade e consentimentos:** finalidade, versão do termo, responsável, data, revogação e trilha de auditoria.
8. **Monetização:** plano, assinatura, tokens, custos, transações e anúncios.
9. **Conteúdo offline:** pacotes baixados, versão do conteúdo e fila de sincronização.

## 7. Banco de dados — entidades iniciais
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
- ranking_seasons
- achievements
- token_transactions
- subscriptions
- audit_events

Separar XP, Ranked Points e Tokens em registros e regras distintas. Dados pessoais, documentos, redações e dados de aprendizagem exigem políticas próprias de acesso, retenção e exclusão.

## 8. Segurança essencial
- Aplicar autorização no servidor em toda operação sensível; esconder botão na interface não é segurança.
- Usar RLS em tabelas expostas ao cliente, com políticas específicas por papel e propriedade do registro.
- Revisar políticas de Storage; documentos e redações privados por padrão.
- Princípio do menor privilégio e separação de estudante/professor/responsável/administrador.
- Documentos de identidade e formação com acesso restrito.
- Não expor nome civil em rankings ou páginas públicas por padrão.
- Não permitir contato privado livre entre professor e aluno fora dos canais moderados.
- Proteger dados de menores e implementar fluxos legais aplicáveis antes de liberar funcionalidades correspondentes.
- Separar consentimento para avaliação, publicação e uso de conteúdo para melhoria/treinamento de IA.
- Chaves e segredos somente no backend; nunca incluir service-role key ou segredo de provedor de IA no frontend.
- Rate limiting, proteção contra abuso, logs de auditoria e monitoramento.
- Procedimentos de exportação, correção e exclusão de dados.
- Supabase não é automaticamente seguro: RLS, permissões, Storage, funções e configurações devem ser revisados e testados.

## 9. Estratégia offline
- Cachear shell do aplicativo e recursos estáticos.
- Armazenar localmente somente dados necessários ao uso offline.
- Disponibilizar conteúdos baixados e tentativas locais.
- Cada tentativa deve possuir identificador único para evitar duplicação na sincronização.
- Manter fila de operações pendentes e estados de sincronização.
- Sincronizar quando houver conexão.
- Resolver conflitos com regras explícitas e preservar histórico.
- Não executar avaliação avançada de IA offline como se o serviço estivesse disponível; informar quando a conexão for necessária.
- Avaliação de redação, publicação, pagamentos e envio para professor exigem conexão.
- Planejar uso em múltiplos aparelhos e reenvio idempotente.

## 10. Ambientes e estratégia de servidor
A construção do produto não deve depender de contratar servidor de produção no início.

### Durante desenvolvimento
- Trabalhar com código versionado e ambientes locais.
- Quando necessário, utilizar ambiente gratuito/de teste do Supabase ou banco local compatível.
- Utilizar dados fictícios; não colocar dados reais de estudantes em ambientes de teste.
- Manter migrações e configurações versionadas sem incluir segredos.

### Próximo do lançamento
- Avaliar volume esperado, custos, região, backups, disponibilidade e requisitos legais.
- Configurar projeto Supabase de produção, hospedagem, domínio, variáveis e monitoramento.
- Testar RLS, Storage, funções, recuperação e migração antes de abrir ao público.
- Separar desenvolvimento, teste e produção.
- Não escolher plano pago ou servidor maior sem estimativa de uso e necessidade.

## 11. Critérios mínimos de qualidade
- TypeScript com verificação de tipos, se adotado.
- Lint e formatação consistentes.
- Testes unitários para regras de negócio.
- Testes de integração para autenticação, autorização e persistência.
- Testes ponta a ponta para fluxos principais.
- Revisão de segurança antes de produção.
- CI para executar verificações em cada pull request.
- Ambientes separados para desenvolvimento, teste e produção.
- Nenhuma chave secreta em commits ou arquivos públicos.

## 12. Decisões técnicas ainda pendentes
1. Validar React + TypeScript + Vite e a estrutura de pastas.
2. Definir desenho final das tabelas, índices e migrações.
3. Definir autenticação, recuperação de conta e passkeys.
4. Definir região e configuração de dados, considerando requisitos legais.
5. Definir política de backup e recuperação.
6. Definir modelo de sincronização e resolução de conflitos.
7. Definir provedor de IA, limites, logs e custos.
8. Definir solução de pagamento e anúncios apropriada para menores.
9. Definir estratégia de testes automatizados e deploy.
10. Escolher plano, hospedagem, domínio e infraestrutura de produção perto do lançamento.

# Revise — Registro de Decisões, Preferências e Pendências
**Atualizado:** 07/12/2026  
Este arquivo registra o que foi decidido pelo responsável pelo produto e o que ainda é apenas recomendação. Não representa implementação de código.

## 1. Decisões confirmadas
- Revise é um produto educacional independente e privado, com acesso direto do estudante.
- Não será aplicativo governamental nem dependerá de escolas para operar.
- Parcerias institucionais podem apoiar verificação, segurança ou expansão, sem controlar o produto.
- Direção de plataforma: mobile e desktop, com experiência PWA e uso offline.
- O estudante pode baixar conteúdos para estudar offline.
- Aprendizagem adaptativa é prioridade central.
- Pomodoro foi descartado como sistema principal; usar metas diárias personalizáveis, streak e tempo de aprendizagem de qualidade.
- XP, Ranked Points e Tokens são sistemas separados.
- Redação tem Laboratório livre e Avaliação de Redação separados.
- O limite é de até cinco envios semanais para avaliação da IA; o Laboratório não consome essas vagas.
- Somente redação que receber nota 1000 da IA é encaminhada a professor verificado para avaliação humana.
- Professores se cadastram no mesmo produto; Revise Educadores é uma área/perfil, não um aplicativo separado.
- Cadastro simples, com autorização de responsável quando legalmente necessária ou exigida por uma função.
- A identidade civil deve ser protegida em rankings e áreas públicas.
- Monetização planejada: Free + Premium; anúncios voluntários podem oferecer tokens, sem influenciar pontuação.
- Preferência de infraestrutura: Supabase.
- Prioridade arquitetural: equilíbrio entre custo, simplicidade, segurança e crescimento.
- Contratação/configuração do servidor de produção deve ficar para uma das últimas etapas.

## 2. Preferências e propostas técnicas
- React + TypeScript + Vite para frontend: recomendação, ainda a validar.
- PostgreSQL via Supabase como banco relacional: recomendação alinhada à preferência Supabase.
- Supabase Auth, Storage e Edge Functions: proposta de integração, ainda não conectada.
- PWA + Service Worker + IndexedDB: proposta para offline.
- Hospedagem frontend Cloudflare Pages ou Vercel: não escolhida.
- Plano Supabase pago e domínio: não contratar/configurar agora.

## 3. Gamificação e rankings
- Ciclo regional semanal (7 dias).
- Ciclo estadual trimestral (3 meses).
- Ciclo nacional semestral (6 meses).
- Categorias: Matemática e Exatas; Ciências da Natureza; Ciências Humanas; Linguagens e Comunicação.
- Desempenho/percentual de acerto, e não apenas tempo, determina pontuação.
- Níveis separados são direção aprovada; regras exatas pendentes.
- Escopo de “regional”, regras antifraude e volume mínimo de atividades ainda pendentes.
- Medalhas Top 1 estadual e nacional são desejadas.
- Programa de bolsas é visão futura.

## 4. Redação e professores
- Temas semanais comuns nacionalmente e liberados simultaneamente.
- Temas autorais e inspirados em provas anteriores; origem e direitos de uso precisam ser registrados/verificados.
- Nota de IA é estimativa, não nota oficial.
- Avaliação humana é necessária para validar redações com nota máxima da IA.
- Biblioteca pública depende de autorização expressa e anonimização.
- Treinamento/melhoria de IA exige consentimento específico separado.
- Professor solicita download pelo sistema, informa finalidade e aguarda autorização.
- Verificação de identidade/formação dos professores é necessária.
- Distribuição de redações deve respeitar capacidade e diversidade regional.
- Política de devolução de vaga semanal quando envio pendente é removido ainda pendente.

## 5. Segurança, LGPD e confiança
- Separar dados privados de identidade e identificador público.
- Permissões por papel e menor privilégio.
- Dados de menores exigem análise jurídica especializada e fluxos de proteção.
- Consentimentos para avaliação, publicação e treinamento de IA não devem ser agrupados.
- Documentos e redações privados por padrão.
- Nunca colocar chaves secretas no frontend.
- Supabase RLS e políticas de Storage devem ser desenhadas e testadas.
- gov.br não é integração presumida; depende de elegibilidade e autorização formal.

## 6. Estado técnico auditado
- A auditoria inicial encontrou index.html e README.md na main.
- index.html contém interface de login responsiva, mas não autenticação real.
- Botões de login e opções de e-mail/biometria/passkey eram apenas visuais ou indicavam integração pendente.
- Não foi identificada implementação de backend, OAuth, banco de dados ou módulos educacionais na auditoria.
- A documentação de fundação está na branch docs/fundacao-revise, separada da main.
- Não afirmar que módulos estão implementados ou testados sem evidência no código e testes.

## 7. Pendências prioritárias
1. Aprovar stack e organização de frontend.
2. Definir fluxos de cadastro, login, recuperação e idade.
3. Modelar banco e migrações.
4. Definir sincronização offline e conflitos entre aparelhos.
5. Definir critérios exatos de Ranked.
6. Definir custos/limites Free, Premium, tokens e IA.
7. Definir fila, capacidade e distribuição de professores.
8. Definir retenção, exclusão, exportação e consentimentos.
9. Preparar testes e critérios de aceite.
10. Planejar infraestrutura de produção perto do lançamento, não no início.

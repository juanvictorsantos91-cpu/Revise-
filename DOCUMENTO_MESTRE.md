# Revise — Documento Mestre
**Versão:** 0.2 — 07/12/2026  
**Status:** consolidação dos requisitos e decisões do produto. Este documento descreve o que foi planejado; não significa que as funcionalidades já estejam implementadas.

## 1. Identidade e objetivo
O Revise é uma plataforma educacional independente e privada, voltada diretamente aos estudantes. Inspira-se em experiências gamificadas como Duolingo, mas terá identidade, conteúdo, regras e produto próprios. Não será um aplicativo do Governo nem dependerá de escolas ou instituições para que o aluno possa utilizá-lo.

**Objetivo:** ajudar estudantes a aprender, revisar e evoluir por meio de aprendizagem adaptativa, exercícios, explicações, gamificação e ferramentas de redação.

**Princípios:** acessibilidade, experiência simples, aprendizagem baseada em evidências, privacidade, segurança, transparência, motivação sem pressão excessiva e evolução contínua.

## 2. Público, acesso e plataformas
- Estudantes que utilizam a plataforma diretamente, sem exigência de vínculo escolar.
- Professores verificados, com área própria dentro do mesmo produto.
- Responsáveis legais, quando houver necessidade de participação ou autorização.
- Administradores com permissões específicas.
- Experiência desejada em celulares e computadores.
- Direção de produto: aplicação web instalável (PWA), com recursos offline e sincronização quando houver internet.
- Conteúdos poderão ser baixados seletivamente; o estudante poderá escolher baixar muitos ou todos os conteúdos disponíveis, conforme espaço do aparelho.

### 2.1 Menores de idade e privacidade
- Cadastro simples e proporcional à idade.
- Data de nascimento orienta proteções e fluxos aplicáveis.
- Autorização do responsável deve ser solicitada quando for legalmente necessária ou quando uma funcionalidade específica exigir.
- Não solicitar autorizações desnecessárias, mas nunca adiar uma autorização exigida por lei.
- Nome civil e dados de identidade real permanecem privados; rankings e áreas públicas usam apelido ou identificador público.
- Contato entre professor e estudante deve ocorrer em canais controlados e moderados pela plataforma.
- Requisitos legais e fluxos de consentimento precisam de revisão especializada antes do lançamento.
- Revise deve prever controles de acesso, correção, exportação, retenção e exclusão de dados.

## 3. Aprendizagem
### 3.1 Recursos planejados
- Banco de questões por disciplina e assunto.
- Correção com explicações.
- Aprendizagem adaptativa baseada em acertos, erros, tentativas, dificuldades, tempo de resolução, evolução e conteúdos esquecidos.
- Revisões recomendadas e conteúdos a reforçar.
- Flashcards com repetição espaçada.
- Caderno de erros.
- Simulados, incluindo preparação para o ENEM.
- Histórico e relatórios de evolução.
- Recursos de áudio/pronúncia e tarefas, conforme priorização.
- Conteúdos selecionáveis para download e uso offline.

Tempo de resolução é apenas um sinal de aprendizagem, não uma medida absoluta de conhecimento. A adaptação deve considerar também qualidade das respostas, dificuldade, repetição e retenção.

### 3.2 Offline e sincronização
- Atividades e conteúdos previamente baixados devem funcionar sem internet.
- Tentativas offline ficam armazenadas localmente e são sincronizadas quando a conexão retorna.
- O sistema deve evitar duplicações e perda de registros, inclusive quando o estudante usa mais de um aparelho.
- IA avançada, pagamentos, publicação e avaliação por professores exigem conexão.
- O armazenamento local não substitui o banco central: é uma cópia de trabalho para uso offline.

### 3.3 Metas e rotina
- Não utilizar Pomodoro como sistema principal.
- Usar meta diária de estudo personalizável, sequência de dias (streak) e acompanhamento de tempo de aprendizagem de qualidade.
- Cronômetro deve acompanhar sessões reais, lidar com pausas/inatividade e sincronizar dados offline.
- A experiência deve incentivar, não punir excessivamente quem interrompe uma sequência.

## 4. Redação
Existem dois espaços separados, com regras distintas.

### 4.1 Laboratório de Redação
- Espaço livre para escrever, praticar, receber correções e orientações da IA e reescrever.
- Não consome as cinco vagas semanais de avaliação.
- Pode orientar gramática, ortografia, estrutura, coerência, argumentação e competências do ENEM.
- Não equivale a avaliação humana nem a nota oficial.

### 4.2 Avaliação de Redação
- Cada estudante poderá enviar até **5 redações por semana para avaliação da IA**.
- A IA analisa as cinco competências do ENEM e produz nota estimada, comentários e sugestões.
- Se uma redação entre as cinco avaliadas receber **nota 1000 da IA**, somente essa redação será encaminhada a um professor verificado para avaliação humana.
- As cinco redações não são enviadas automaticamente aos professores.
- A nota da IA é estimativa educacional, não nota oficial. Não anunciar uma nota máxima como validada antes da avaliação humana.
- A política de devolução de vaga quando um envio pendente é retirado ainda precisa ser definida.

### 4.3 Temas
- Tema semanal comum aos estudantes do Brasil, liberado simultaneamente.
- Temas podem ser inspirados em provas anteriores do ENEM e outros concursos, além de temas autorais.
- Registrar origem, ano, instituição e assunto.
- Verificar direitos de uso antes de reproduzir enunciados completos.
- Revisar temas para evitar favorecimento regional e garantir contexto acessível nacionalmente.

### 4.4 Professores e exemplos
- Cadastro de professor dentro do mesmo aplicativo/site, por opção “Cadastrar-se como professor” na tela de login.
- “Revise Educadores” identifica a área/perfil de professores, não um aplicativo separado.
- Verificação de identidade e formação profissional antes da atuação.
- Distribuição de avaliações deve equilibrar disponibilidade, capacidade e diversidade regional, sem sobrecarregar professores.
- Biblioteca pública de redações de destaque depende de autorização expressa do estudante, anonimização e revisão.
- Uso de redações para treinamento/aprimoramento de IA exige autorização específica e separada da autorização de publicação.
- Professor não terá download livre: deve solicitar pelo sistema, indicar finalidade e receber autorização do estudante; aplicar salvaguardas adicionais para menores.
- Identificar possíveis dados pessoais. Quando um nome puder ser referência legítima (por exemplo, autor citado), perguntar ao aluno em vez de remover automaticamente.
- Selo de avaliação pode identificar exemplos avaliados por professor, desde que o significado do selo seja claro.

## 5. Gamificação e progresso
Manter três sistemas independentes:
- **XP:** progressão permanente do estudante.
- **Ranked Points:** pontuação competitiva.
- **Tokens:** créditos para recursos de IA.

Outros recursos planejados:
- 12 patentes (quantidade ainda sujeita a revisão de balanceamento).
- Medalhas e conquistas.
- Missões e desafios.
- Sequência de dias (streak).
- Meta diária de tempo personalizável e acompanhamento de tempo de aprendizagem de qualidade.
- Placar e histórico de temporadas.

### 5.1 Ranked
- Regional: ciclo semanal de 7 dias.
- Estadual: ciclo trimestral de 3 meses.
- Nacional: ciclo semestral de 6 meses.
- Categorias: Matemática e Exatas; Ciências da Natureza; Ciências Humanas; Linguagens e Comunicação.
- Pontuação baseada no desempenho/percentual de acerto em atividades, e não apenas no tempo de estudo.
- Considerar dificuldade, volume mínimo de questões válidas e consistência.
- Prevenir repetição abusiva, farming, bots e contas falsas.
- Separação por nível é uma direção aprovada, mas critérios precisam ser definidos.
- Escopo geográfico do ranking regional ainda está pendente.
- Medalhas de destaque para Top 1 estadual e Top 1 nacional, guardadas no histórico.
- Anúncios não aumentam XP nem pontuação Ranked.
- Benefícios de tokens para usuários Free em posições de destaque foram discutidos, mas precisam de regra final e não podem distorcer o ranking.
- Programa de bolsas é visão futura e não faz parte do MVP.

## 6. Monetização
Modelo planejado: **Free + Premium**, mantendo o Revise como produto independente.
- Recursos essenciais de estudo e apoio básico não devem ficar inacessíveis por pagamento.
- Premium poderá oferecer limites ampliados e recursos adicionais, com experiência sem anúncios.
- Free poderá oferecer anúncios voluntários para ganhar tokens.
- Mostrar o custo em tokens antes de uma ação de IA; permitir cancelar sem custo.
- Correção e explicações básicas devem estar disponíveis sem tokens sempre que possível.
- Anúncios não aumentam XP nem pontuação Ranked.
- Preços, limites, custos de IA e benefícios finais ainda precisam ser definidos.
- A experiência publicitária deve respeitar a idade e as regras aplicáveis.

## 7. Parcerias e identidade
- Parcerias com empresas, universidades ou órgãos públicos podem apoiar verificação, segurança, pesquisa ou expansão.
- O Revise permanece independente e não será dependente de parceria governamental.
- Integração com gov.br não deve ser considerada disponível por padrão; depende de elegibilidade e autorização formal.
- Alternativa inicial: verificação própria ou fornecedor especializado.
- Nome civil pode ser utilizado na conta, com proteção e separação da identidade pública.

## 8. Direção visual e experiência
A interface deve ter identidade original, sob medida e de alta conversão, sem aparência genérica de template de IA.
- Layout limpo/editorial, espaços bem utilizados, hierarquia tipográfica forte e textos diretos.
- Paleta intencional e consistente.
- Cards somente quando tiverem função real; não colocar todo o conteúdo em cartões.
- Evitar fundos creme, gradientes neon azul/roxo escuro, brilho atrás de títulos, bordas luminosas, padrões de pontinhos, ícones de brilho, indicadores verdes piscantes e excesso de tags/pílulas decorativas.
- Evitar três cartões de ícones lado a lado como solução padrão.
- Login já existente: conceito de arte em tela cheia com sobreposição escura inferior e ações na zona inferior de alcance do polegar; opções Apple/Google e acesso por e-mail. A tela atual é apenas visual e ainda não autentica.
- Detalhes e referências devem ser mantidos em DIRETRIZES_VISUAIS.md.

## 9. Arquitetura e infraestrutura — decisão atual
- **Preferência confirmada pelo responsável:** Supabase.
- **Prioridade:** equilíbrio entre custo, simplicidade, segurança e capacidade de crescimento.
- **Direção recomendada:** PostgreSQL no Supabase, com React + TypeScript + Vite para a interface, PWA/IndexedDB para offline e funções protegidas no backend para operações sensíveis.
- React, TypeScript, Vite, PWA e demais escolhas de implementação ainda precisam de validação técnica durante a fundação.
- **Decisão explícita de cronograma:** contratação e configuração do servidor/infraestrutura de produção devem ficar entre as últimas etapas do projeto.
- Não contratar plano pago ou assumir custos de produção antecipadamente. Durante desenvolvimento, preferir ambiente local e/ou camada gratuita de testes, quando apropriado.
- Preparar a arquitetura e o código desde cedo para a integração futura; isso não significa provisionar servidor de produção agora.
- Banco local de desenvolvimento/testes não substitui o banco central de produção.
- Nunca expor chaves secretas no frontend.
- RLS e políticas de Storage precisam ser configuradas e testadas; Supabase não é automaticamente seguro apenas por ser escolhido.

## 10. Estado real do produto e repositório
A auditoria inicial encontrou na branch principal uma tela de login em index.html e README.md. A tela é responsiva e visual, mas os botões não realizam autenticação real. Não foi identificada implementação de backend, OAuth, banco de dados ou módulos educacionais na auditoria registrada.

A branch docs/fundacao-revise contém a documentação de fundação. Ela não foi integrada à main. A documentação não deve ser confundida com funcionalidades implementadas.

## 11. Gestão dos requisitos
Cada item deve receber um estado:
- **DEFINIDO:** decisão confirmada pelo responsável pelo produto.
- **PREFERÊNCIA CONFIRMADA:** direção escolhida, ainda sujeita à validação técnica de implementação.
- **PROPOSTA:** sugestão ainda não aprovada.
- **PENDENTE:** precisa de decisão ou detalhamento.
- **IMPLEMENTADO:** existe no código.
- **TESTADO:** foi validado por teste reproduzível.

Não marcar uma funcionalidade como implementada ou testada apenas porque está descrita neste documento.

## 12. Pendências principais
1. Validar stack de frontend e estrutura de pastas.
2. Definir fluxos de autenticação, recuperação de conta e verificação etária.
3. Definir requisitos legais e de privacidade para menores, com revisão especializada.
4. Modelar banco de dados e estratégia de sincronização offline.
5. Definir critérios de nível, pontuação e região do Ranked.
6. Definir custos, limites e benefícios Free/Premium.
7. Definir política de devolução das vagas semanais de redação.
8. Definir capacidade e fluxo de distribuição de avaliações humanas.
9. Definir retenção, exportação, exclusão e consentimento para dados e redações.
10. Definir critérios de aceite e testes de cada módulo.
11. Planejar contratação/configuração de infraestrutura de produção somente perto do lançamento.

# Revise — Documento Mestre
**Versão:** 0.1 — 02/12/2026  
**Status:** Documento inicial de consolidação. Requisitos marcados como definidos refletem decisões já tomadas; propostas técnicas ainda precisam de validação.

## 1. Identidade e objetivo

O Revise é uma plataforma educacional independente, de propriedade privada, com experiência direta ao estudante e inspiração de produto em plataformas gamificadas como Duolingo. Não será um aplicativo do Governo nem dependerá de escolas ou instituições para que o aluno possa utilizá-lo.

**Objetivo:** ajudar estudantes a aprender, revisar e evoluir por meio de aprendizagem adaptativa, exercícios, explicações, gamificação e ferramentas de redação.

**Princípios:** acessibilidade, experiência simples, aprendizagem baseada em evidências, privacidade, segurança, transparência e evolução contínua.

## 2. Público e acesso

- Estudantes que utilizam a plataforma diretamente.
- Professores verificados, com área própria dentro do mesmo produto.
- Responsáveis legais, quando houver necessidade de participação ou autorização.
- A experiência deve funcionar em celulares e computadores.
- Direção desejada: aplicação web instalável (PWA), com recursos offline e sincronização quando houver internet.

### Menores de idade

- O cadastro deve ser simples e proporcional à idade.
- A data de nascimento orienta as proteções aplicáveis.
- A autorização do responsável deve ser solicitada quando for legalmente necessária ou quando uma funcionalidade específica exigir.
- A experiência não deve solicitar autorizações desnecessárias, mas nunca pode adiar uma autorização exigida por lei.
- Dados de identidade real devem permanecer privados; não expor automaticamente nomes civis em rankings ou áreas públicas.
- Requisitos legais e fluxos de consentimento precisam de revisão especializada antes do lançamento.

## 3. Aprendizagem

### Recursos planejados
- Banco de questões por disciplina e assunto.
- Correção com explicações.
- Aprendizagem adaptativa baseada em acertos, erros, tentativas, dificuldades, tempo de resolução e evolução.
- Revisões e conteúdos esquecidos.
- Flashcards com repetição espaçada.
- Caderno de erros.
- Simulados, incluindo preparação para o ENEM.
- Histórico e relatórios de evolução.
- Recursos de áudio/pronúncia e tarefas, conforme priorização.
- Conteúdos selecionáveis para download e uso offline.

Tempo de resolução é apenas um sinal de aprendizagem, não uma medida absoluta de conhecimento.

## 4. Redação

Existem dois espaços separados:

### 4.1 Laboratório de Redação
- Espaço para escrever, praticar, receber correções e orientações da IA.
- O aluno pode revisar e aprimorar seus textos sem consumir as vagas semanais de avaliação.
- Orientações podem incluir gramática, ortografia, estrutura, coerência, argumentação e competências do ENEM.
- O laboratório não equivale à avaliação humana nem a uma nota oficial.

### 4.2 Avaliação de Redação
- Cada aluno poderá enviar até **5 redações por semana para avaliação da IA**.
- A IA analisa as cinco competências do ENEM e produz nota estimada, comentários e sugestões.
- Se uma redação entre as cinco avaliadas receber **nota 1000 da IA**, ela será encaminhada a um professor verificado para avaliação humana.
- A nota da IA é estimativa educacional, não nota oficial.
- A avaliação humana verifica a qualidade e a consistência da nota máxima; não se deve anunciar uma nota máxima como validada antes dessa etapa.
- Não enviar automaticamente todas as cinco redações aos professores.
- A política de devolução de vaga quando um envio é retirado ainda precisa ser definida.

### 4.3 Temas e seleção
- Tema semanal comum aos estudantes do Brasil, liberado simultaneamente.
- Temas podem ser inspirados em provas anteriores do ENEM e outros concursos, além de temas autorais.
- Registrar origem, ano, instituição e assunto.
- Verificar direitos de uso antes de reproduzir enunciados completos.
- Revisar temas para evitar favorecimento regional e garantir contexto acessível nacionalmente.

### 4.4 Professores e exemplos
- Cadastro de professor dentro do mesmo aplicativo/site, por opção na tela de login: “Cadastrar-se como professor”.
- “Revise Educadores” pode identificar a área/perfil de professores, não um aplicativo separado.
- Verificação de identidade e formação profissional antes da atuação.
- A distribuição deve equilibrar disponibilidade, capacidade e diversidade regional.
- A biblioteca pública de redações de destaque depende de autorização expressa do estudante, anonimização e revisão.
- Uso de redações para treinamento/aprimoramento de IA exige autorização específica e separada da autorização de publicação.
- Professor não terá download livre: deve solicitar pelo sistema, indicar finalidade e receber autorização do estudante; regras adicionais para menores.
- Identificação de possíveis dados pessoais antes do envio; quando um nome puder ser referência legítima (por exemplo, autor citado), perguntar ao aluno em vez de remover automaticamente.

## 5. Gamificação e progresso

Sistemas independentes:
- **XP:** progressão permanente.
- **Ranked Points:** pontuação competitiva.
- **Tokens:** créditos para recursos de IA.

Outros recursos planejados:
- 12 patentes.
- Medalhas e conquistas.
- Missões e desafios.
- Sequência de dias (streak).
- Meta diária de tempo personalizável e acompanhamento de tempo de aprendizagem de qualidade.
- Placar semanal.

### Ranked
- Regional: ciclo semanal de 7 dias.
- Estadual: ciclo trimestral de 3 meses.
- Nacional: ciclo semestral de 6 meses.
- Categorias: Matemática e Exatas; Ciências da Natureza; Ciências Humanas; Linguagens e Comunicação.
- Pontuação baseada no desempenho/percentual de acerto em atividades, e não apenas no tempo de estudo.
- Considerar dificuldade, volume mínimo de questões válidas e consistência.
- Prevenir repetição abusiva, farming, bots e contas falsas.
- Separação por nível foi aprovada como direção, mas critérios precisam ser definidos.
- Escopo geográfico do ranking regional ainda está pendente.
- Medalhas de destaque para Top 1 estadual e Top 1 nacional, guardadas no histórico.
- Programa de bolsas é uma visão futura e não faz parte do MVP.

## 6. Monetização

Modelo planejado: **Free + Premium**, mantendo o Revise como produto independente.

- Recursos essenciais de estudo e apoio básico não devem ficar inacessíveis por pagamento.
- Premium poderá oferecer limites ampliados e recursos adicionais, com experiência sem anúncios.
- Free poderá oferecer anúncios voluntários para ganhar tokens.
- Mostrar o custo em tokens antes de uma ação de IA; permitir cancelar sem custo.
- Correção e explicações básicas devem estar disponíveis sem tokens sempre que tecnicamente possível.
- Anúncios não aumentam XP nem pontuação Ranked.
- Preços, limites, custos de IA e benefícios finais ainda precisam ser definidos.

## 7. Parcerias e identidade

- Parcerias com empresas, universidades ou órgãos públicos podem apoiar verificação, segurança, pesquisa ou expansão.
- O Revise permanece independente e não será dependente de uma parceria governamental.
- Integração com gov.br não deve ser considerada disponível por padrão; depende de elegibilidade e autorização formal.
- Alternativa inicial: verificação própria ou fornecedor especializado para identidade e documentos.
- Nome civil pode ser utilizado na conta, com proteção e separação da identidade pública.

## 8. Estado do produto

No início desta documentação, o repositório contém uma tela visual de login e README. A autenticação ainda não está conectada. Não há backend ou funcionalidades educacionais implementadas no repositório auditado.

## 9. Regras de gestão dos requisitos

Cada item deve receber um estado:
- **DEFINIDO:** decisão confirmada pelo responsável pelo produto.
- **PROPOSTA:** sugestão ainda não aprovada.
- **PENDENTE:** precisa de decisão ou detalhamento.
- **IMPLEMENTADO:** existe no código.
- **TESTADO:** foi validado por teste reproduzível.

Não marcar uma funcionalidade como implementada ou testada apenas porque está descrita neste documento.

## 10. Pendências críticas

1. Aprovar arquitetura e tecnologias.
2. Definir autenticação, recuperação de conta e verificação etária.
3. Definir regras legais e de privacidade para menores.
4. Definir modelo de dados e estratégia offline/sincronização.
5. Definir critérios de nível e pontuação Ranked.
6. Definir custos, limites e benefícios Free/Premium.
7. Definir capacidade, fluxo e política de distribuição de avaliações humanas.
8. Definir política de retenção, exclusão, exportação e consentimento de redações/dados.

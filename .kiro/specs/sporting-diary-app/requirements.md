# Requirements Document

## Introduction

Esta aplicação é um diário desportivo e centro de estatísticas pessoais mobile-first para acompanhar a época do Sporting Clube de Portugal. O objetivo é permitir ao utilizador registar, avaliar e anotar cada jogo, acompanhar o desempenho coletivo e individual, fazer previsões de resultados e definir metas de época. A aplicação deve ser expansível no futuro para outros clubes e modalidades desportivas.

## Requirements

### Requirement 1

**User Story:** Como adepto do Sporting, quero registar e gerir todos os jogos da época, para ter um acompanhamento completo de todas as competições.

#### Acceptance Criteria

1. WHEN o utilizador acede à aplicação THEN o sistema SHALL apresentar uma lista de jogos organizados por competição
2. WHEN o utilizador importa um calendário CSV/Google Sheets THEN o sistema SHALL criar automaticamente todos os jogos da época
3. WHEN o utilizador aplica filtros THEN o sistema SHALL mostrar jogos filtrados por competição, jornada, casa/fora ou resultado
4. IF um jogo ainda não foi disputado THEN o sistema SHALL mostrar o estado "Por disputar"
5. IF um jogo já foi disputado THEN o sistema SHALL mostrar o resultado final

### Requirement 2

**User Story:** Como adepto, quero fazer previsões dos resultados dos jogos antes de serem disputados, para acompanhar a minha taxa de acerto.

#### Acceptance Criteria

1. WHEN um jogo ainda não foi disputado THEN o sistema SHALL permitir registar uma previsão (Vitória/Empate/Derrota)
2. WHEN o resultado real é inserido THEN o sistema SHALL comparar automaticamente com a previsão
3. WHEN o utilizador acede às estatísticas THEN o sistema SHALL mostrar a taxa de acerto global das previsões
4. IF uma previsão já foi feita THEN o sistema SHALL permitir alterá-la até ao início do jogo

### Requirement 3

**User Story:** Como adepto, quero avaliar o desempenho da equipa e dos jogadores após cada jogo, para manter um registo das performances.

#### Acceptance Criteria

1. WHEN um jogo termina THEN o sistema SHALL permitir inserir uma nota da equipa (escala 1-9)
2. WHEN o utilizador avalia jogadores THEN o sistema SHALL permitir notas individuais com sistema de bónus
3. WHEN um jogador é MVP THEN o sistema SHALL atribuir automaticamente nota 10
4. WHEN são aplicados bónus THEN o sistema SHALL calcular automaticamente a nota final (base + bónus)
5. IF existem bónus configurados THEN o sistema SHALL permitir aplicá-los (golo, assistência, jogada fenomenal, erro grave)

### Requirement 4

**User Story:** Como adepto, quero acompanhar a performance individual de cada jogador ao longo da época, para analisar a evolução e consistência.

#### Acceptance Criteria

1. WHEN o utilizador acede à performance do plantel THEN o sistema SHALL mostrar cards com foto, média da época e consistência
2. WHEN o utilizador visualiza um jogador THEN o sistema SHALL mostrar sparkline dos últimos 5 jogos
3. WHEN o utilizador acede ao detalhe de um jogador THEN o sistema SHALL mostrar gráfico por jornada e breakdown Base vs Bónus
4. WHEN o utilizador aplica filtros THEN o sistema SHALL filtrar por competição, posição ou jornada
5. IF um jogador foi MVP THEN o sistema SHALL contar e mostrar o número total de MOTM

### Requirement 5

**User Story:** Como adepto, quero definir e acompanhar previsões individuais de época para cada jogador, para ver se as minhas expectativas se cumprem.

#### Acceptance Criteria

1. WHEN o utilizador define metas THEN o sistema SHALL permitir inserir golos, assistências, minutos e MOTM esperados
2. WHEN a época progride THEN o sistema SHALL mostrar barras de progresso das metas
3. WHEN uma meta é atingida THEN o sistema SHALL marcar como "Cumprida"
4. IF uma meta está em progresso THEN o sistema SHALL mostrar ritmo atual e ETA estimado
5. WHEN o utilizador define uma meta THEN o sistema SHALL permitir atribuir nível de confiança (1-5 estrelas)

### Requirement 6

**User Story:** Como adepto, quero registar a minha experiência pessoal de cada jogo, para guardar memórias e contexto.

#### Acceptance Criteria

1. WHEN o utilizador regista experiência THEN o sistema SHALL permitir marcar se viu ou não o jogo
2. WHEN o utilizador viu o jogo THEN o sistema SHALL permitir registar onde (estádio/casa/bar/trabalho)
3. WHEN o utilizador estava acompanhado THEN o sistema SHALL permitir registar com quem (com avatar)
4. WHEN o utilizador quer adicionar fotos THEN o sistema SHALL permitir upload e associação ao jogo
5. WHEN o utilizador quer fazer anotações THEN o sistema SHALL permitir texto livre
6. IF existem dados de experiência THEN o sistema SHALL associá-los automaticamente ao jogo e época

### Requirement 7

**User Story:** Como adepto, quero registar notícias relevantes do clube e associá-las aos jogos, para manter contexto histórico.

#### Acceptance Criteria

1. WHEN o utilizador adiciona notícia THEN o sistema SHALL permitir inserir título, resumo, fonte e link
2. WHEN o utilizador categoriza notícia THEN o sistema SHALL permitir definir relevância (baixa/média/alta/crítica)
3. WHEN o utilizador adiciona tags THEN o sistema SHALL permitir categorização livre
4. IF uma notícia impacta um jogo específico THEN o sistema SHALL permitir associação direta
5. WHEN o utilizador acede às notícias THEN o sistema SHALL mostrar feed cronológico

### Requirement 8

**User Story:** Como adepto, quero gerar cards visuais de cada jogo para partilhar nas redes sociais, para mostrar o meu acompanhamento.

#### Acceptance Criteria

1. WHEN um jogo tem dados completos THEN o sistema SHALL gerar automaticamente um card visual
2. WHEN o card é gerado THEN o sistema SHALL usar template SCP (off-white + verde musgo)
3. WHEN o card é criado THEN o sistema SHALL incluir resultado, marcadores, MVP e ícones de contexto
4. WHEN o utilizador quer partilhar THEN o sistema SHALL permitir export como imagem
5. IF existem dados de experiência THEN o sistema SHALL incluir ícones (onde viu, com quem, competição)

### Requirement 9

**User Story:** Como adepto, quero aceder a estatísticas e insights da minha época, para analisar padrões e tendências.

#### Acceptance Criteria

1. WHEN o utilizador acede às estatísticas THEN o sistema SHALL mostrar taxa de acerto dos predicts
2. WHEN o utilizador visualiza tendências THEN o sistema SHALL mostrar evolução da média da equipa e jogadores
3. WHEN o utilizador consulta rankings THEN o sistema SHALL mostrar plantel ordenado por média
4. WHEN o utilizador verifica previsões THEN o sistema SHALL listar metas de época cumpridas
5. IF existem dados suficientes THEN o sistema SHALL calcular métricas de consistência

### Requirement 10

**User Story:** Como adepto, quero exportar um resumo completo da época, para ter um registo permanente da temporada.

#### Acceptance Criteria

1. WHEN a época termina THEN o sistema SHALL permitir gerar export em PDF
2. WHEN o PDF é gerado THEN o sistema SHALL incluir todos os cards dos jogos
3. WHEN o export é criado THEN o sistema SHALL incluir estatísticas principais e destaques
4. WHEN o utilizador solicita export THEN o sistema SHALL processar e disponibilizar download
5. IF existem fotos pessoais THEN o sistema SHALL incluí-las no documento final

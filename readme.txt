Criar uma web app mobile-first que funcione como um diário desportivo e centro de estatísticas pessoais para acompanhar a época do Sporting Clube de Portugal.
O foco é registar, avaliar e anotar cada jogo, desempenho coletivo e individual, e prever resultados e metas de época.
No futuro, expandir para outros clubes, modalidades (F1, NBA, etc.) e permitir múltiplos utilizadores.

2. Objetivos principais
Registar todos os jogos da época, cobrindo todas as competições (Liga, Taça, Europa, Amigáveis…).

Avaliar desempenho da equipa e de cada jogador (com sistema de bónus dinâmico).

Guardar previsões de resultados de jogo e metas individuais por jogador.

Anotar experiências pessoais (onde vi, com quem, fotos, notas).

Registar notícias relevantes do clube e associá-las a jogos/época.

Gerar cartões visuais de cada jogo para partilha.

Analisar estatísticas pessoais (acertos, médias, consistência, previsões cumpridas).

Preparar base de dados e UI para expandir para outros clubes/desportos.

3. Funcionalidades detalhadas
A) Gestão de Época
Importar calendário (CSV/Google Sheets) com todos os jogos e competições.

Lista/grelha de jogos por competição, com filtros (jornada, casa/fora, resultado).

B) Predicts de Jogo
Antes do jogo: escolha de resultado (Vitória/Empate/Derrota).

Pós-jogo: comparação com resultado real e cálculo de taxa de acerto.

C) Avaliação Pós-Jogo
Nota da equipa (1–9; MVP recebe 10).

Notas individuais com bónus automáticos e de impacto.

Sistema de bónus configurável (golo, assistência, jogada fenomenal, erro grave…).

MVP(s) por jogo.

D) Performance do Plantel
Cards com foto do jogador, média da época, consistência, sparkline últimos 5 jogos, contagem de MOTM.

Filtros por competição, posição, jornada.

Detalhe com gráfico por jornada e breakdown Base vs Bónus.

E) Previsões Individuais de Época
Metas por jogador (golos, assistências, minutos, MOTM…).

Barras de progresso e status (“Em curso”, “Cumprida”).

Ritmo e ETA estimado (opcional).

Confiança (1–5 estrelas).

F) Experiência Pessoal
Campos: vi/não vi, onde (estádio/casa/bar/trabalho), com quem (avatar), fotos.

Anotações livres.

Associações automáticas ao jogo e época.

G) Notícias Relevantes
Registo manual com título, resumo, fonte, link, tags e relevância (baixa/média/alta/crítica).

Possibilidade de associar impacto num jogo específico.

Feed por ordem cronológica.

H) Cards Visuais de Jogos
Template SCP (off-white + verde musgo).

Inclui resultado, marcadores, MVP, ícones (onde vi, com quem, competição).

Exportável como imagem para partilha.

I) Estatísticas e Insights
Taxa de acerto dos teus predicts.

Tendência de média da equipa e dos jogadores.

Ranking do plantel por média.

Lista de previsões de época cumpridas.

J) Export de Época
PDF com todos os cards dos jogos, estatísticas e destaques.

4. Arquitetura técnica
Frontend

Next.js + Tailwind CSS (com shadcn/ui para componentes).

Mobile-first, com fluxos rápidos de 10–20s por ação.

Backend & Base de Dados

Firebase (Firestore + Storage + Auth).

Cloud Functions para:

Calcular ratings finais com bónus.

Agregar médias por época/jogador.

Atualizar metas das previsões.

Gerar cards visuais.

Exportar PDF.

Storage

Firebase Storage para fotos pessoais e imagens dos cards.

Import de dados

Upload de CSV/Google Sheets para jogos e plantel.

5. UI/UX (primeiras abas)
Home

Próximos jogos (CTA para Predict).

Últimos jogos (CTA para Avaliação).

Últimas notícias relevantes.

Época

Grelha/lista de jogos.

Filtros por competição, casa/fora, resultado.

Jogo

Resumo (card visual, stats principais).

Avaliação (equipa + jogadores + bónus).

Experiência pessoal.

Performance

Cards do plantel (média, sparkline, MOTM).

Filtros e detalhe do jogador.

Previsões

Cards por jogador (metas, progresso, confiança).

Estado e ritmo.

Notícias

Lista com relevância e tags.

Detalhe com impacto.
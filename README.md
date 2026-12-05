# Dashboard das Eleições Legislativas 2025

Site: https://pittachuu.github.io/PCM-TP4/elections_dashboard_53912_53797/dashboard.html

## Autores

- **Eduardo Navalho - 53797**

- **Gabriel Siopa - 53912**

## Instruções de Execução:

### Pré-requisitos

Para visualizar e compilar este dashboard, certifica-te de que tens instalado:

- [Quarto CLI](https://quarto.org/)

- Um navegador web (Chrome, Firefox, Edge, Safari)

### Como Compilar e Executar:

1. **Clonar/Transferir o repositório:**
   Garante que todos os ficheiros do projeto (incluindo o `.qmd` e a pasta `dados/`) estão na mesma diretoria.

2. **Renderizar o Dashboard:**
   Abre o terminal na pasta do projeto e executa o seguinte comando:

   ```
   quarto render dashboard.qmd

   ```

   _Alternativamente, se estiveres a utilizar o **RStudio** ou **VS Code**, basta clicar no botão **Render**._

3. **Visualizar no Navegador:**
   Após a compilação, será gerado o ficheiro `dashboard.html`. Abre este ficheiro diretamente no teu navegador ou utiliza o comando preview do Quarto:

   ```
   quarto preview dashboard.qmd

   ```

## Descrição das Funcionalidades Implementadas:

### 1. Métricas Gerais (Coluna Esquerda)
 
- **Taxa de Abstenção:** percentagem de eleitores inscritos que não votou a nível nacional, calculada como 100 − (votantes ÷ inscritos × 100) com os totais do ficheiro de resultados. Valor apresentado: 41,75%.
 
- **Total de Inscritos:** número total de eleitores inscritos (10 848 816).
 
- **Destaques Regionais:** distrito com a menor taxa de abstenção (Braga). É calculado percorrendo todos os locais do ficheiro de resultados, exceto a linha "Total", e guardando aquele com a taxa mais baixa.
 
### 2. Visualizações Cartográficas (Coluna Central)
 
- **Mapa Geral de Resultados:** mapa Leaflet com os 18 distritos do continente coloridos pelo partido mais votado. As cores de cada partido estão definidas na função `getPartyColors()`. Ao passar o rato num distrito, aparece o nome, o partido mais votado e o número de votos. Ao clicar num distrito, este fica selecionado e a tabela de partidos (coluna da direita) atualiza-se. O mapa não permite arrastar nem fazer zoom, para servir só de painel de leitura, e o cartão pode ser expandido a ecrã inteiro.
 
- **Filtro Dinâmico por Partido:** um dropdown com todos os partidos que concorreram (por defeito, o PS). O mapa é pintado com a cor do partido escolhido e a opacidade de cada distrito é proporcional à percentagem de votantes que votou nesse partido (votos do partido ÷ votantes do distrito), com um mínimo para os distritos com pouco peso continuarem visíveis. O tooltip mostra os votos do partido no distrito. Ao mudar o partido, o mapa e a tabela de distritos atualizam-se.
 
### 3. Tabelas de Dados e Estatísticas (Coluna Direita)
 
- **Tabela de Votação por Partido:** votos de cada partido no distrito selecionado no mapa (Aveiro ao abrir), ordenados do mais votado para o menos votado.
 
- **Tabela de Distribuição por Distrito:** votos do partido escolhido no dropdown em cada local, ordenados do maior para o menor. Inclui também as Regiões Autónomas e os círculos da emigração (Europa e Fora da Europa), que não aparecem no mapa, e exclui a linha "Total".
 
### 4. Gráfico Sunburst (página Piechart)
 
Gráfico circular hierárquico com a estrutura Portugal -> Partidos -> Distritos. O anel interior tem os partidos e o exterior os distritos, e o tamanho de cada fatia é proporcional aos votos. Os partidos usam as mesmas cores dos mapas, e os distritos aparecem numa versão mais clara da cor do partido. Ao passar o rato numa fatia, aparece o caminho e o número de votos. Ao clicar num partido, o gráfico faz zoom e mostra só os distritos dele, e clicar no círculo do centro volta ao nível anterior. Os locais com 0 votos ficam de fora.
 
### 5. Tratamento de Dados
 
- **Dados:** o ficheiro de resultados tem linhas que não são partidos (Brancos, Nulos e Votos Válidos Expressos), que são excluídas das listas de partidos, e um valor de texto ("c.r.") que é tratado como 0. Os nomes dos distritos no GeoJSON estão em maiúsculas e são convertidos para o formato do ficheiro de resultados.

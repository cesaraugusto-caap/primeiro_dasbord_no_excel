# primeiro_dasbord_no_excel
# 🎮 Xbox Ecosystem Sales Dashboard — Documentação Completa

Este repositório contém a documentação técnica e estratégica do **Dashboard de Vendas do Ecossistema Xbox**. O projeto foi concebido para transformar dados brutos de assinaturas em inteligência de negócios, estruturando um fluxo de trabalho profissional dividido estritamente em três camadas: dados brutos (`Bases`), processamento dinâmico (`Calculos`) e visualização executiva (`Dashboard`).

O grande diferencial deste projeto foi o desafio de arquitetar uma interface limpa, moderna e responsiva utilizando o **Microsoft Excel 2010** (com diretrizes adaptáveis ao Excel Online), superando travas nativas de versões clássicas por meio de engenharia de fórmulas e boas práticas de design.

---

## 📝 Descrição do Projeto
Um Dashboard de Business Intelligence desenvolvido no **Excel 2010** para analisar as vendas e assinaturas do ecossistema Xbox. O painel transforma uma base de dados bruta em indicadores visuais estratégicos, cobrindo o faturamento de planos, o sucesso de vendas casadas (*cross-selling*) do **EA Play** e **Minecraft**, e taxas de retenção de clientes. O principal diferencial técnico foi superar as limitações da versão clássica do Excel, utilizando modelagem avançada e design minimalista para entregar um relatório executivo dinâmico, moderno e focado em tomada de decisão.

---

## 📈 Engenharia de Perguntas de Negócio & Estrutura de Campos

O painel foi desenhado orientando-se por perguntas críticas que mapeiam a saúde financeira e o comportamento do consumidor. Abaixo estão listadas todas as perguntas abordadas e a configuração exata aplicada na lista de **Campos da Tabela Dinâmica**:

### 💰 Bloco 1: Desempenho Financeiro
* **P1: Qual o faturamento total de vendas de planos anuais (contendo todas as assinaturas agregadas)?**
  * *Filtros:* `Subscription Type` (Filtro fixo em: *Annual*)
  * *Valores:* `Total Value` (Configurado para **Soma**, Formato: *Contabilidade*)
  * *Visual:* Exibido como um grande Cartão de KPI em destaque no topo esquerdo.
* **P2: Qual o faturamento total por tipo de plano?**
  * *Linhas:* `Plan` (*Core, Standard, Ultimate*)
  * *Valores:* `Total Value` (Configurado para **Soma**, Formato: *Contabilidade*)
  * *Visual:* Gráfico de Barras Horizontais (facilita a leitura dos rótulos de texto).
* **P3: Qual a representatividade dos serviços adicionais no faturamento em relação ao preço base das assinaturas?**
  * *Linhas:* Vazio
  * *Valores:* `Subscription Price`, `EA Play Season Pass Price` e `Minecraft Season Pass Price` (Todos configurados para **Soma**, Formato: *Contabilidade*)
  * *Visual:* Gráfico de Rosca mostrando a divisão do "bolo" de receitas.

### 👥 Bloco 2: Comportamento e Segmentação do Cliente
* **P4: Qual o plano mais popular em quantidade absoluta de assinantes?**
  * *Linhas:* `Plan`
  * *Valores:* `Subscriber ID` (Configurado obrigatoriamente para **Contagem**)
  * *Visual:* Gráfico de Rosca com rótulos em porcentagem.
* **P5: Qual a periodicidade de pagamento preferida pelos usuários?**
  * *Linhas:* `Subscription Type` (*Annual, Monthly, Quarterly*)
  * *Valores:* `Subscriber ID` (Configurado para **Contagem**)
  * *Visual:* Gráfico de Colunas Verticais.
* **P6: Cruzamento de Vendas: Clientes do plano de entrada (Core) compram passes adicionais?**
  * *Filtros:* `Plan` (Filtrado apenas para *Core*)
  * *Linhas:* `EA Play Season Pass` (*Yes/No*)
  * *Colunas:* `Minecraft Season Pass` (*Yes/No*)
  * *Valores:* `Subscriber ID` (Configurado para **Contagem**)
  * *Visual:* Gráfico de Barras Empilhadas.

### 🔄 Bloco 3: Retenção e Saúde do Modelo (*Churn & Risk*)
* **P7: Qual o percentual geral de auto-renovação ativa na base?**
  * *Linhas:* `Auto Renewal` (*Yes/No*)
  * *Valores:* `Subscriber ID` (Configurado para **Contagem**)
  * *Visual:* Gráfico de Pizza (Destaque em verde para *Yes*, cinza para *No*).
* **P8: Qual a taxa de renovação por tipo de contrato (Onde está o risco de cancelamento)?**
  * *Linhas:* `Subscription Type`
  * *Colunas:* `Auto Renewal`
  * *Valores:* `Subscriber ID` (Configurado para **Contagem**)
  * *Visual:* Gráfico de Colunas Empilhadas 100% (ideal para comparar proporções de risco).
* **P9: Qual a média de desconto (cupons) concedida por status de renovação?**
  * *Linhas:* `Auto Renewal`
  * *Valores:* `Coupon Value` (Configurado estrategicamente para **Média**, Formato: *Contabilidade*)
  * *Visual:* Gráfico de Colunas.

### 📅 Bloco 4: Análise Temporal (Sazonalidade)
* **P10: Qual o ritmo de crescimento de novos assinantes mês a mês?**
  * *Linhas:* `Start Date` (Agrupado por *Meses*)
  * *Valores:* `Subscriber ID` (Configurado para **Contagem**)
  * *Visual:* Gráfico de Linhas com Marcadores.
* **P11: Qual a evolução do faturamento mensal geral da plataforma?**
  * *Linhas:* `Start Date` (Agrupado por *Meses*)
  * *Valores:* `Total Value` (Configurado para **Soma**, Formato: *Contabilidade*)
  * *Visual:* Gráfico de Linhas Contínuas ou Área.

### 🎯 Adição Especial: Bloco Unificado de Cross-Selling
* **P12 & P13: Qual o faturamento total acumulado especificamente com as vendas do EA Play vs. Minecraft?**
  * *Linhas / Colunas:* Vazio (Mantendo o gráfico enxuto e direto)
  * *Valores:* `EA Play Season Pass Price` e `Minecraft Season Pass Price` (Ambos em **Soma** e formato *Contabilidade*)
  * *Visual:* Gráfico de Colunas Simples contendo apenas duas barras para comparação de faturamento bruto absoluto.

---

## 🛠️ Desafios Técnicos Superados & Soluções Aplicadas

Durante o desenvolvimento no **Excel 2010**, foram aplicadas soluções de contorno para bugs comuns e travas de sistema:

1. **Correção de Dados Mistos (O Erro do Valor Rígido):** Ao arrastar os valores de *EA Play* e *Minecraft*, o Excel interpretou células em branco ou com traços (`-`) como texto, forçando o campo para *Contagem* e exibindo valores zerados ou irreais (como `5880`). A solução foi alterar manualmente as configurações de valor para **Soma**, forçando o Excel a calcular os valores financeiros reais acumulados ($33.600,00 e $44.460,00).
2. **O Truque da Célula Espelho para o KPI da P1:**
   O Excel 2010 impede o vínculo direto de formas ou células grandes a tabelas dinâmicas devido à inserção automática da fórmula `=INFODADOSTABELADINÂMICA`. Criou-se uma célula comum isolada na aba de cálculos apontando de forma simples para a tabela (`=B4`). Essa célula neutra serviu de ponte para alimentar o cartão do Dashboard sem erros de referência.
3. **Travamento do Agrupamento de Datas:**
   Para os gráficos temporais (P10 e P11), contornou-se a plotagem caótica de dias individuais aplicando o recurso **Agrupamento > Meses** via clique direito na tabela do Excel 2010. Para compatibilidade com o Excel Online, mapeou-se a alternativa de criar a coluna de apoio contendo a fórmula `=TEXTO(D2; "mmm")` na aba de dados originais.

---

## 🎨 Design, Layout e Práticas de Visualização

O layout foi organizado respeitando a regra de leitura em "Z" (padrão executivo), estruturando a tela de forma equilibrada:
* **Faixa Superior (KPIs):** Espaço limpo e consolidado com fundo cinza neutro (`#E8E6E9`), exibindo grandes números em destaque vinculados diretamente. O faturamento de planos anuais ganhou destaque com fonte ampliada (tamanho 24) no **Verde Xbox** (`#22C55E`).
* **Metade Esquerda (Foco Financeiro):** Posicionamento do gráfico unificado de faturamento de serviços adicionais (EA Play vs. Minecraft), fornecendo resposta visual imediata sobre as maiores fontes de receita complementar da plataforma.
* **Metade Direita (Foco Comportamental):** Alocação de gráficos volumétricos (como o de rosca para popularidade de planos e colunas para contratos).
* **Base (Foco Temporal):** Espaço estendido horizontalmente para os gráficos de linhas (P10 e P11), permitindo que a visualização dos meses não fique espremida.

### 🏷️ Refinamento de Rótulos de Dados (Data-Ink Ratio)
Para profissionalizar os gráficos e reduzir a poluição visual, aplicou-se a seguinte cartilha de acabamento:
1. Em gráficos de barras e colunas, as **Linhas de Grade de fundo e o Eixo Vertical foram deletados**, trazendo os **Rótulos de Dados ativos diretamente no topo de cada barra**.
2. Em gráficos de rosca e pizza, os rótulos foram configurados para exibir o **Nome da Categoria e a Porcentagem**, permitindo a **exclusão total das legendas laterais**, o que otimizou o espaço em tela.
3. Remoção de contornos e bordas de todos os gráficos, permitindo que os elementos flutuem harmoniosamente sobre o fundo limpo da planilha.

---

## 🚀 Próximas Melhorias e Evolução do Dashboard

Como plano de evolução e maturidade para futuras versões do painel, mapeou-se o seguinte roadmap de melhorias:

1. **Implementação de Segmentação de Dados (Slicers) Conectada:**
   Criar botões de filtro rápido para `Subscription Type` e `Plan` no topo da tela. No Excel 2010 ou Online, a melhoria consiste em conectar esses filtros a todas as tabelas dinâmicas simultaneamente através do menu *Conexões de Relatório*, permitindo que o usuário filtre todo o painel com um único clique.
2. **Cálculo da Taxa de Churn Ativa:**
   Evoluir a análise de retenção gerando uma medida calculada que aponte a taxa de cancelamento em tempo real, dividindo os clientes com auto-renovação desativada pelo total geral, permitindo ações preventivas de marketing.
3. **Automação via Power Query / Atualização em Nuvem:**
   Substituir o processo de cópia e cola manual na aba `Bases` por uma conexão automatizada via Power Query ou integrando o arquivo diretamente ao OneDrive/Excel Online, garantindo que o dashboard se atualize sozinho assim que novas vendas forem registradas no sistema.

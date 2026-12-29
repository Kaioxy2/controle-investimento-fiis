# 📊 Controle de Investimentos em Fundos Imobiliários (FIIs)

## 📌 Sobre o projeto

Este projeto consiste em uma planilha desenvolvida no Microsoft Excel para simulação, planejamento e acompanhamento de investimentos em Fundos Imobiliários (FIIs).

A ferramenta permite que o usuário informe alguns dados básicos, como valor que deseja investir, período de investimento e taxa de rendimento mensal, obtendo automaticamente projeções sobre o crescimento do patrimônio e os possíveis dividendos mensais.

Além disso, a planilha oferece sugestões de investimento com base no salário informado, apresenta diferentes cenários de alocação de recursos de acordo com o perfil do investidor e permite comparar os resultados estimados com outras modalidades de investimento.

O projeto foi desenvolvido como atividade prática de um curso de Excel, buscando aplicar conhecimentos de fórmulas, funções, tabelas e gráficos.

## ⚙️ Funcionalidades

### 1. Configurações iniciais
O usuário pode informar:
- Salário mensal.
- Rendimento mensal estimado da carteira.
- Percentual sugerido do salário destinado aos investimentos.

Com essas informações, a planilha calcula automaticamente uma sugestão de valor mensal para investir.

### 2. Simulação de investimentos
Permite personalizar uma simulação informando:
- Valor do investimento mensal.
- Tempo de investimento em meses.
- Taxa de rendimento mensal estimada.

A partir desses dados, a planilha apresenta:
- Patrimônio acumulado ao final do período.
- Estimativa de dividendos mensais.
- Projeção de crescimento do patrimônio.

### 3. Projeção de cenários futuros
Apresenta simulações de crescimento do patrimônio em diferentes períodos:

- 2 anos.
- 5 anos.
- 10 anos.
- 20 anos.
- 30 anos.

Também apresenta uma estimativa dos dividendos mensais que poderiam ser recebidos em cada cenário.

### 4. Sugestão de distribuição entre tipos de FIIs
A planilha apresenta sugestões de distribuição dos investimentos de acordo com três perfis:

- Conservador.
- Moderado.
- Agressivo.

Os investimentos são distribuídos entre seis categorias de Fundos Imobiliários:

- Papel.
- Tijolo.
- Híbridos.
- Fundos de Fundos (FOFs).
- Desenvolvimento.
- Hotelaria.

A planilha calcula automaticamente quanto do valor mensal destinado aos investimentos seria direcionado para cada categoria, de acordo com os percentuais sugeridos.

### 5. Comparação entre investimentos
Uma funcionalidade adicional desenvolvida para o projeto foi a comparação entre o rendimento estimado da carteira de FIIs e outras alternativas de investimento.

São apresentados os seguintes comparativos:

- Carteira de FIIs.
- Tesouro Selic.
- Poupança.
- IPCA.
- CDI.

A comparação permite visualizar quanto o patrimônio poderia acumular utilizando diferentes taxas de rendimento como referência.

### 6. Gráfico informativo
Foi desenvolvido um gráfico de colunas para facilitar a visualização e comparação dos resultados das diferentes modalidades de investimento.

O gráfico utiliza os valores calculados na tabela de comparação, permitindo identificar visualmente as diferenças entre os rendimentos estimados.

## 🧮 Fórmulas e funções utilizadas

Durante o desenvolvimento da planilha, foram utilizadas diferentes funções do Microsoft Excel para automatizar os cálculos.

| Função | Aplicação no projeto |
|---|---|
| VF | Cálculo do valor futuro e patrimônio acumulado nas simulações. |
| PROCV | Busca de taxas de rendimento e informações em uma tabela de apoio. |
| Operações matemáticas | Cálculos de aportes, percentuais e dividendos. |
| Referências entre células | Integração dos dados e atualização automática dos resultados. |

### Função VF (Valor Futuro)

Utilizada para calcular o patrimônio acumulado ao longo do tempo, considerando os aportes periódicos e uma taxa de rendimento.

Também foi aplicada nas simulações dos diferentes cenários e na comparação com outras modalidades de investimento.

### Função PROCV

Utilizada para buscar automaticamente os percentuais de rendimento e as informações dos investimentos em uma tabela de apoio separada.

Dessa forma, foi possível centralizar as taxas utilizadas e facilitar a atualização dos dados na planilha.

## ⭐ Diferenciais adicionados ao projeto

Além das funcionalidades apresentadas no modelo de referência disponibilizado pelo professor, foram desenvolvidas duas funcionalidades adicionais:

- **Comparação entre investimentos:** permite comparar o patrimônio estimado da carteira de FIIs com alternativas como Tesouro Selic, Poupança, IPCA e CDI.
- **Gráfico informativo:** apresenta visualmente os resultados da comparação, facilitando a interpretação dos dados.

Essas adições tiveram como objetivo ampliar as funcionalidades da planilha e tornar a análise dos resultados mais intuitiva.

## 🛠️ Ferramentas utilizadas

- Microsoft Excel
- Fórmulas financeiras e matemáticas.
- Funções VF e PROCV.
- Tabelas de apoio.
- Formatação personalizada.
- Gráficos de comparação.

## 🎯 Objetivo do projeto

O principal objetivo foi desenvolver uma ferramenta automatizada que reunisse cálculos financeiros, simulações e visualização de dados em uma única planilha.

O projeto também teve como finalidade colocar em prática os conhecimentos adquiridos durante o curso de Excel, explorando recursos que permitem criar planilhas mais completas, organizadas e funcionais.

## 🖥️ Visualização da planilha

### Painel de investimentos

![Painel de investimentos](imagens/Controle%20de%20Investimento.xlsx%20-%20Excel%2029_12_2026%2013_46_09.png)

### Comparação entre investimentos

![Comparação de investimentos](imagens/Controle%20de%20Investimento.xlsx%20-%20Excel%2029_12_2026%2013_46_13.png)




## ⚠️ Observação

Esta planilha possui finalidade educacional e de simulação. Os resultados apresentados são estimativas baseadas nas taxas informadas ou cadastradas na tabela de apoio, não representando garantia de rentabilidade futura.

As simulações não consideram necessariamente todos os custos, impostos, oscilações de mercado ou riscos envolvidos nos investimentos reais.

---

**Desenvolvido como projeto prático de Excel.**

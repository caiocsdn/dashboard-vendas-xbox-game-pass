# Dashboard de vendas: Xbox Game Pass

Dashboard interativo em Excel que transforma uma base de 295 assinaturas em indicadores e gráficos para responder quanto foi vendido, o que mais vende e quem renova.

![Dashboard](images/dashboard.png)

**[Baixar a planilha](dashboard-vendas-xbox-game-pass.xlsx)**

## Perguntas que ele responde

| Pergunta | Onde ver |
|---|---|
| Quanto foi vendido no ano e em cada mês? | Cartão Faturamento e gráfico mensal |
| Qual plano traz mais dinheiro? | Faturamento por plano |
| Quanto vem de quem renova automaticamente? | Faturamento por tipo e renovação automática |
| Quanto rendem o EA Play e o Minecraft Season Pass? | Cartões e gráfico "De onde vem o faturamento" |
| Quanto os cupons descontam? | Cartão Descontos em cupons |

Os filtros à esquerda (plano, tipo de assinatura, renovação e trimestre) atualizam todos os cartões e gráficos. Exemplo com o filtro **Anual**:

![Dashboard filtrado por assinaturas anuais](images/dashboard-filtro-anual.png)

## O que os dados mostram

- **O plano Ultimate concentra a receita:** são 71% do faturamento (R$ 5.388 de R$ 7.633) com 33% das assinaturas.
- **Os passes extras pesam mais que a assinatura:** EA Play e Minecraft somam 70% do valor bruto.
- **Assinatura mais longa, mais renovação automática:** ela responde por 21% do faturamento mensal, 65% do trimestral e 88% do anual.
- **Os cupons custam caro:** R$ 2.122, ou 22% do valor bruto.
- **As vendas são estáveis de março a novembro:** entre R$ 770 e R$ 832 por mês. Janeiro e fevereiro têm só duas assinaturas cada, e os dados de dezembro vão até o dia 16. Por isso, esses três meses não devem ser comparados com os demais.

**Possíveis decisões:** oferecer planos mais longos a quem assina o mensal sem renovação, e testar cupons menores para medir o efeito nas vendas.

## Dados utilizados

A base foi fornecida como material de apoio do desafio. Tem 295 assinaturas iniciadas entre 01/01/2024 e 16/12/2024.

| Coluna | Significado |
|---|---|
| ID | Identificador do assinante |
| Plano | Core, Standard ou Ultimate |
| Início | Data de início da assinatura |
| Mês e Trimestre | Calculados a partir do início |
| Renovação automática | Sim ou Não |
| Tipo de assinatura | Mensal, Trimestral ou Anual |
| Preço da assinatura | Valor do plano |
| EA Play e Minecraft | Valor dos passes extras, zero quando não contratados |
| Cupom | Desconto aplicado |
| Valor total | Preço + passes - cupom |

Tratamento feito na base original:
- Colunas e categorias traduzidas para o português.
- Traços na coluna de preço do EA Play trocados por zero.
- Mês e trimestre criados, e valor total recalculado por fórmula. Os 295 totais coincidem com os originais.
- Nomes dos assinantes removidos, pois não são necessários para a análise.

"Faturamento" é a soma da coluna Valor total. A base não informa quantas cobranças cada assinatura gerou, então o valor de cada linha foi contado uma única vez. A moeda segue o modelo do desafio, em reais.

## Estrutura da planilha

| Aba | Função |
|---|---|
| Dashboard | Cartões, gráficos e filtros |
| Cálculos | Organiza os números que alimentam o dashboard |
| Dinâmicas | Quatro tabelas dinâmicas ligadas aos mesmos filtros |
| Dados | Base tratada, na tabela `tb_vendas` |

O caminho é **Dados → Dinâmicas → Cálculos → Dashboard**. A aba Cálculos lê as dinâmicas com `INFODADOSTABELADINÂMICA` e mostra zero quando o filtro deixa uma categoria vazia. Assim, os gráficos não mudam de formato ao filtrar.

![Aba de cálculos](images/calculos.png)

## Como usar

1. Baixe o arquivo e abra no Excel para computador. Se aparecer, clique em **Habilitar Edição**.
2. Clique nos filtros da esquerda. Use Ctrl + clique para marcar mais de uma opção.
3. Para limpar um filtro, clique no funil com X.
4. Para incluir vendas, acrescente linhas na aba Dados e use **Dados > Atualizar Tudo**.

## Como reproduzir

1. Trate a base e transforme-a em tabela com **Ctrl + T**.
2. Crie as tabelas dinâmicas por mês, plano, tipo com renovação e totais.
3. Insira as segmentações de dados e ligue cada uma a todas as dinâmicas em **Conexões de Relatório**.
4. Monte a aba de cálculos com `INFODADOSTABELADINÂMICA` dentro de `SEERRO`.
5. Crie os cartões e gráficos apontando para a aba de cálculos.

## Testes

No Excel para Windows, 336 valores foram comparados com cálculos feitos fora da planilha, em 12 situações com e sem filtros. Todos coincidiram, e nenhuma fórmula apresentou erro.

---

Projeto de estudo, sem vínculo com a Microsoft, a Electronic Arts ou a Mojang.

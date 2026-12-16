# Painel de RH em Excel

Dashboard de indicadores de RH para uma distribuidora fictícia, a **Meridional Distribuidora**, com cerca de 110 colaboradores ativos em seis departamentos.

Ele parte de uma única base de colaboradores e responde às perguntas de rotina da área:

- Quantas pessoas temos e como o quadro mudou nos últimos 24 meses?
- Quantas pessoas entram e saem?
- Qual é o turnover em 12 meses?
- Quanto pesa a folha?
- Onde estão as faltas e as horas extras?

Um filtro por departamento no topo recalcula os cartões e os gráficos mensais.

![Dashboard do Painel de RH](docs/dashboard.png)

## Abas

| Aba | O que tem |
|---|---|
| **Dashboard** | Cartões, quatro gráficos e o resumo por departamento. Tem o filtro de departamento. |
| **Dados** | Tabela `tbColaboradores`, com uma linha por pessoa. Duas colunas calculadas: tempo de casa e alerta de cadastro. |
| **Indicadores** | Todos os cálculos: mês de referência, série dos últimos 24 meses, quadro por departamento e faixas salariais. |
| **Parâmetros** | Mês de referência, metas, faixas salariais, feriados e as listas usadas na validação e nas fórmulas. |
| **Qualidade** | Contagem dos problemas de cadastro encontrados na base. |
| **Dicionário** | Descrição das colunas da aba Dados. |
| **README** | Resumo de uso dentro do próprio arquivo. |

## Fórmulas principais

Todas as fórmulas usam referências estruturadas da tabela ou nomes definidos, então linhas novas em `Dados` entram nos cálculos sem ajuste de intervalo. As fórmulas abaixo aparecem com os nomes das funções em português; em um Excel em inglês elas aparecem como `COUNTIFS`, `EOMONTH`, `IF` e `NETWORKDAYS`.

**Headcount ao fim de cada mês**, calculado pelas datas de admissão e desligamento:

```
=CONT.SES(tbColaboradores[Data de admissão];"<="&FIM.MÊS(A29;0);tbColaboradores[Departamento];critDepto)
-CONT.SES(tbColaboradores[Data de desligamento];"<="&FIM.MÊS(A29;0);tbColaboradores[Departamento];critDepto)
```

**Turnover em 12 meses:** desligados nos últimos 12 meses divididos pelo headcount médio do período (headcount de 12 meses atrás somado ao atual, dividido por dois):

```
=SE(H29=0;0;G29/H29)
```

**Absenteísmo do mês de referência**, com os dias úteis descontando os feriados da aba Parâmetros:

```
=SE(B12*B8=0;0;B20/(B12*B8))
=DIATRABALHOTOTAL(dtIni;dtFim;feriados)
```

**Filtro de departamento:** ele entra nas fórmulas por `critDepto`, que vale `*` quando o filtro está em "Todos" e o nome do departamento nos demais casos.

## Como atualizar

1. Cole os novos registros logo abaixo da última linha da tabela na aba `Dados`.
2. Troque o mês de referência na aba `Parâmetros` e atualize as colunas `Horas extras` e `Faltas` em `Dados` para esse mês.
3. Confira a aba `Qualidade`.

O Dashboard recalcula sozinho.

## Sobre a base

Os dados são **sintéticos**, gerados por script, com tamanhos de departamento desiguais, faixas salariais por cargo e nível e picos de desligamento no fim do ano. Nomes, valores e datas não correspondem a pessoas ou empresas reais.

Alguns erros de cadastro foram deixados **de propósito** para a aba `Qualidade` encontrar. Por isso, no resumo por departamento do Dashboard, o total de ativos (109) é maior que a soma das linhas: há um ativo com departamento fora da lista, e o rodapé do quadro avisa isso.

## Autora

Vitória Tayná Regis

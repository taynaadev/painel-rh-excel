# Painel de RH em Excel

Dashboard de indicadores de RH para uma distribuidora fictícia, a Meridional Distribuidora, com cerca de 110 colaboradores ativos em seis departamentos. Ele parte de uma única base de colaboradores e responde a perguntas de rotina da área: quantas pessoas temos, quantas entram e saem, qual é o turnover em 12 meses, quanto pesa a folha e onde estão as faltas e as horas extras. Um filtro por departamento no topo recalcula os cartões e os gráficos mensais.

![Dashboard](img/dashboard.png)

## Abas

- **Dashboard**: cartões, quatro gráficos e o resumo por departamento. Tem o filtro de departamento.
- **Dados**: tabela `tbColaboradores`, com uma linha por pessoa. Duas colunas calculadas: tempo de casa e alerta de cadastro.
- **Indicadores**: todos os cálculos. Mês de referência, série dos últimos 24 meses, quadro por departamento e faixas salariais.
- **Parâmetros**: mês de referência, metas, faixas salariais, feriados e as listas usadas na validação e nas fórmulas.
- **Qualidade**: contagem de problemas de cadastro encontrados na base.
- **Dicionário**: colunas da aba Dados.
- **README**: resumo de uso dentro do próprio arquivo.

## Fórmulas principais

Todas as fórmulas usam referências estruturadas da tabela ou nomes definidos, então linhas novas em `Dados` entram nos cálculos sem ajuste de intervalo.

Headcount ao fim de cada mês, calculado pelas datas de admissão e desligamento:

```excel
=CONT.SES(tbColaboradores[Data de admissão];"<="&FIM.MÊS(A29;0);tbColaboradores[Departamento];critDepto)
-CONT.SES(tbColaboradores[Data de desligamento];"<="&FIM.MÊS(A29;0);tbColaboradores[Departamento];critDepto)
```

Turnover em 12 meses: desligados nos últimos 12 meses divididos pelo headcount médio do período (headcount de 12 meses atrás somado ao atual, dividido por dois):

```excel
=SE(H29=0;0;G29/H29)
```

Absenteísmo do mês de referência, com dias úteis descontando os feriados da aba Parâmetros:

```excel
=SE(B12*B8=0;0;B20/(B12*B8))
=DIATRABALHOTOTAL(dtIni;dtFim;feriados)
```

O departamento filtrado entra nas fórmulas por `critDepto`, que vale `*` quando o filtro está em "Todos" e o nome do departamento nos demais casos.

## Como atualizar

1. Cole os novos registros logo abaixo da última linha da tabela em `Dados`.
2. Troque o mês de referência em `Parâmetros` e atualize `Horas extras` e `Faltas` para esse mês.
3. Confira a aba `Qualidade`.

## Sobre a base

Os dados são sintéticos, gerados por script com tamanhos de departamento desiguais, faixas salariais por cargo e nível, picos de desligamento no fim do ano e alguns erros de cadastro deixados de propósito para a aba Qualidade encontrar. Nomes, valores e datas não correspondem a pessoas ou empresas reais.

Autora: Vitória Tayná Regis

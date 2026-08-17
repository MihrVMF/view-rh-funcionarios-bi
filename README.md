# Projeto RH — Acompanhamento de Funcionários

Painel de Power BI para acompanhamento de indicadores de Recursos
Humanos de uma empresa com atuação nacional.

🔗 [Ver relatório publicado](https://app.powerbi.com/view?r=eyJrIjoiNWFjMGNmYWItMjg0YS00OGMxLWJmOGUtZjhhYmY5Yjk2ZGQxIiwidCI6IjY1OWNlMmI4LTA3MTQtNDE5OC04YzM4LWRjOWI2MGFhYmI1NyJ9)

---

## O Problema

O RH acompanhava admissões, desligamentos, absenteísmo e turnover por
relatório mensal manual. Isso significava que qualquer problema — uma
área com rotatividade alta, por exemplo — só aparecia depois que o
mês já tinha fechado, sem espaço pra correção a tempo.

## A Solução

Um dashboard consolidando as bases de folha, ponto e clima
organizacional num modelo único, com medidas em DAX para:

- Turnover (% de rotatividade) e headcount ativo
- Índice de absenteísmo por área
- Admissões e desligamentos por área, motivo e período
- Comparativos por unidade, cargo e tempo de empresa

Filtros dinâmicos por unidade, cargo, área e tempo de casa, com
atualização periódica pra manter os números vivos ao longo do mês, e
não só no fechamento.

## Resultado

A liderança passou a enxergar rotatividade e absenteísmo em tempo
real, em vez de descobrir só no relatório de fim de mês — o que deu
espaço pra agir antes do problema virar tendência. As reuniões de
gestão de pessoas passaram a rodar em cima do dashboard, não de
planilha solta.

## Stack

| Camada | Tecnologia |
|---|---|
| Modelagem | Power BI Service, DAX |
| Fontes de dados | Excel, banco SQL (folha, ponto, clima) |

# Projeto RH: Acompanhamento de Funcionários

Painel de Power BI para acompanhamento de indicadores de Recursos
Humanos de uma empresa com atuação nacional.

🔗 [Ver relatório publicado](https://app.powerbi.com/view?r=eyJrIjoiNWFjMGNmYWItMjg0YS00OGMxLWJmOGUtZjhhYmY5Yjk2ZGQxIiwidCI6IjY1OWNlMmI4LTA3MTQtNDE5OC04YzM4LWRjOWI2MGFhYmI1NyJ9)

---

## O Problema

O RH acompanhava admissões, desligamentos, absenteísmo e turnover por
relatório mensal manual. Isso significava que qualquer problema, uma
área com rotatividade alta, por exemplo, só aparecia depois que o mês
já tinha fechado, sem espaço pra correção a tempo.

## Dados

- **Sistema de folha**: admissões, desligamentos, cargo, área, tempo
  de empresa
- **Sistema de ponto**: registros usados na apuração de absenteísmo
- **Pesquisa de clima organizacional**: engajamento por área

## Tratamento e Modelagem

Consolidação das três bases (folha, ponto, clima) num modelo único,
com medidas em DAX para:

- Turnover (% de rotatividade) e headcount ativo
- Índice de absenteísmo por área
- Admissões e desligamentos por área, motivo e período
- Comparativos por unidade, cargo e tempo de empresa

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Modelagem | Power BI Service, DAX |
| Fontes de dados | Excel, banco SQL (folha, ponto, clima) |

## Dashboard

Filtros dinâmicos por unidade, cargo, área e tempo de casa, com
atualização periódica pra manter os números vivos ao longo do mês, e
não só no fechamento.

## Principais Insights

A liderança passou a enxergar rotatividade e absenteísmo em tempo
real, em vez de descobrir só no relatório de fim de mês, o que deu
espaço pra agir antes do problema virar tendência. As reuniões de
gestão de pessoas passaram a rodar em cima do dashboard, não de
planilha solta.

## Imagens

![Acompanhamento de RH: gênero, salário por filial e por departamento](imagens/acompanhamento-funcionarios.png)

## Como Reproduzir

Este painel foi construído no Power BI a partir de dados internos de
RH (folha, ponto e clima organizacional, não públicos). Não há
pipeline de código associado, o relatório publicado acima permite
exploração interativa completa dos filtros e visualizações.

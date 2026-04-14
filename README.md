# olist-dax-analytics
Projeto de análise de dados da Olist utilizando Power BI e DAX para monitoramento de OKRs operacionais.
# Projeto Olist - Análise DAX

## Q30. % Entregas no Prazo
**Etapa A — Raciocínio:** Para calcular o percentual de entregas no prazo, primeiro identificamos os pedidos onde a data de entrega real é menor ou igual à data estimada. Depois, dividimos essa contagem pelo total de pedidos realizados.

**Etapa B — DAX:**
```dax
% Entregas no Prazo = 
VAR PedidosNoPrazo = CALCULATE(COUNTROWS(f_pedidos), f_pedidos[data_entrega] <= f_pedidos[data_entrega_estimada])
VAR TotalPedidos = COUNTROWS(f_pedidos)
RETURN
DIVIDE(PedidosNoPrazo, TotalPedidos, 0)

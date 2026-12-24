# Revisão cruzada entre agentes

Versão: 1.1.0 · Licença: MIT
Quando usar: Usar em código/dado crítico construído por outro agente.
Quando não usar: Não usar para opinião rápida sem evidência.
Exemplo mínimo: Dono entrega pacote; verificador roda testes próprios antes de ler a conclusão.
Quem constrói não aprova o próprio trabalho em tema crítico.
## Protocolo
1. Dono entrega pacote: código/arquivos, testes, relatório e limites conhecidos.
2. Verificador executa, não só lê: roda suíte, probes fora da suíte e casos negativos.
3. Achados viram lista numerada com severidade; correção exige regressão para cada achado.
4. Reverificação confirma fechamento item a item; resíduo fora de escopo fica registrado, não some.
5. Só então integra. Divergência sobe para o humano com as duas leituras.

- Verificador roda os próprios testes antes de ler a conclusão do dono, para não ancorar.

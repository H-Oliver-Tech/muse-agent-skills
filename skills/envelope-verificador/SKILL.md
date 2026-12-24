# Envelope com verificador diferente do dono

Versão: 1.1.0 · Licença: MIT
Quando usar: Usar ao delegar tarefa entre agentes.
Quando não usar: Não usar para tarefa trivial de um agente só.
Exemplo mínimo: Envelope: objetivo X, dono A, verificador B, teto T, pronto quando teste Y passa.
Toda tarefa entre agentes nasce com envelope: objetivo, escopo, fora de escopo, dono, verificador (≠ dono), teto de tokens/custo, critério de pronto, evidência exigida e prazo.
## Regras
- Sem envelope, sem execução em frente nova.
- Verificador roda testes próprios, tenta quebrar, confere hash/contagem quando houver arquivo/dado.
- Custo, irreversível, externo ou segredo: para e sobe para o humano.
- Fechamento só com evidência: teste, log, hash, print ou número medido. "Feito" sem prova não fecha.
- Medir retrabalho por envelope para ajustar teto e escopo.

- Severidade: baixa segue, média verificador decide, alta/irreversível/custo sobe para o humano antes de executar.

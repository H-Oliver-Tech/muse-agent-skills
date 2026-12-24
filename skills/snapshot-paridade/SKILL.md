# Snapshot e paridade entre máquinas

Versão: 1.1.0 · Licença: MIT
Quando usar: Usar ao copiar dado de origem autoritativa para réplica.
Quando não usar: Não usar como sincronização contínua em tempo real.
Exemplo mínimo: Snapshot 10:00, 100 registros, hash H, health 200, rollback pronto.
Mover dado entre coletor autoritativo e réplica sem declarar tempo real o que é foto.
## Protocolo
1. Declarar origem autoritativa, horário do snapshot e contagem.
2. Gerar snapshot com hash; guardar backup da réplica anterior.
3. Instalar só com aprovação quando houver humano dono da decisão.
4. Conferir health, contagem, horário do último scan e hash idêntico ao declarado.
5. Reportar frescor real: idade do snapshot, nunca "real time" sem prova.
6. Rollback: restaurar backup anterior e reconferir health/hash.

- Hash canônico sobre conteúdo ordenado; troca atômica do arquivo; horário do último scan monotônico, nunca volta.

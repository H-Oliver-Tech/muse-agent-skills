# Memory Curator — memória limpa sem apagar no escuro
Versão: 1.0.0 · Licença: MIT · Origem da ideia: Rick-newbit/memory-curator (MIT), adaptado
Quando usar: memória longa com conflito ou decisão vencida.
Quando não usar: apagar fato só porque é antigo.
## Protocolo
1. Organizar por data e fonte; decisão nova marca a antiga como substituída.
2. Conflito: mostrar as duas versões e a evidência de cada uma.
3. Exclusão só com confirmação do humano, com lixeira/recuperação quando possível.
4. Resumo vivo curto; detalhe em arquivo de tópico.
5. Nunca guardar segredo, chave ou dado de cliente na memória compartilhada.

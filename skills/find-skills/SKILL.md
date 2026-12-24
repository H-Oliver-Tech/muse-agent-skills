# Find Skills — buscar skill antes de inventar
Versão: 1.0.0 · Licença: MIT · Fonte: vercel-labs/skills (CLI MIT, skills.sh)
Quando usar: falta capacidade reutilizável e pode existir skill pronta.
Quando não usar: instalar direto sem auditar; tarefa única simples.
## Protocolo
1. Buscar: `npx skills find <termo>` ou skills.sh, por popularidade e manutenção.
2. Auditar antes de instalar: repo, licença, autor, arquivos, scripts executáveis, rede, segredos pedidos.
3. Skill de terceiro roda com acesso do agente: nada de chave, cliente ou dado privado nela.
4. Instalar só com OK do humano: `npx skills add <repo> --skill <nome>`.
5. Adaptar para custom-skills local quando o agente não é alvo suportado pela CLI; registrar origem e licença.
6. Testar em tarefa pequena, verificador diferente do dono.
Exemplo mínimo: `npx skills find pdf` → auditar top 3 → propor 1 com risco/custo → instalar com OK.

# Skills da versão de teste do Gestor PrintAR

Skills são manuais de instrução que o Claude Code lê quando trabalha neste repositório.
Elas não mudam o Gestor sozinhas: mudam a forma como o Claude trabalha.

Instaladas em 07/12/2026, aprovadas pelo André. Ficam só neste repositório (gestor-teste),
nunca no Gestor oficial.

| Skill | Como chamar | Para que serve | Origem |
|---|---|---|---|
| impeccable | `/impeccable audit`, `/impeccable critique`, `/impeccable polish` | Revisar e melhorar o visual (cores, letras, espaçamento, celular) | pbakaus/impeccable @ 2c8eadf (Apache 2.0) |
| grill-me | `/grill-me` | Antes de uma mudança, o Claude faz perguntas até o plano ficar claro | mattpocock/skills @ 3e16bfa (MIT) |
| grilling | (usada pela grill-me) | O método de perguntas | mattpocock/skills @ 3e16bfa (MIT) |
| diagnosing-bugs | automática, ou peça "use diagnosing-bugs" | Método passo a passo para achar defeitos difíceis | mattpocock/skills @ 3e16bfa (MIT) |
| wait-what | `/wait-what` | Pedir para o Claude reexplicar de forma simples | mattpocock/skills @ 3e16bfa (MIT) |
| handoff | `/handoff` | Resumir a conversa para continuar em outra sessão | mattpocock/skills @ 3e16bfa (MIT) |

Observações:
- Da Impeccable foi copiada só a skill, sem os "hooks" (scripts que rodam sozinhos a cada edição).
  Na primeira vez que for usada, ela pode baixar um programa auxiliar do GitHub dela, conferido
  por uma assinatura (engine-checksums.txt). Se não conseguir baixar, ela segue lendo o código direto.
- Para atualizar, baixar de novo dos repositórios de origem e substituir as pastas.

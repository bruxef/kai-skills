---
name: diagnostico
description: Use quando uma medição falhar, der resultado estranho ou você for concluir "está fora / não existe / não funciona". Não use para decisões nem para tarefas sem falha.
---

# Diagnóstico

1. Separe a saída literal do que você concluiu.
2. Liste até 3 hipóteses, sempre incluindo "o instrumento está errado".
3. Para cada medição, pergunte: ela daria o mesmo resultado se a hipótese fosse falsa? Se sim, não é prova. "Está fora" nunca se prova por ping, `nc -z` ou `/dev/tcp`; use o handshake do protocolo real (ssh, http).
4. Valide o instrumento: rode o comando de checagem contra um alvo sabidamente vivo e confirme que ele responde certo neste ambiente (ex.: `tailscale` em userspace exige `--socket=$HOME/ts-state/ts.sock`; ICMP do Windows costuma estar bloqueado).
5. Rode o teste mais barato que separa as hipóteses e registre a saída.
6. Pare em 6 chamadas. Entregue: o que mediu, o que não testou, próximo teste. Nada destrutivo, de rede ou de memória em nome do diagnóstico sem o "sim" do usuário.

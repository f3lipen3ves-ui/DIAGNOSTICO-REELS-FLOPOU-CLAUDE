# DIAGNOSTICO-REELS-FLOPOU-CLAUDE

Sistema de diagnóstico de Reels do History Zone, aprendido do vídeo do @rafaelkiso (23/12/2026) e adaptado sem depender de isca de comentário.

## As 3 réguas de um Reel que performa
1. Tempo médio assistido acima de 15 segundos
2. Taxa de likes de 6% ou mais (likes ÷ views)
3. Taxa de compartilhamento de 3% ou mais (compartilhamentos ÷ views)

Reel abaixo numa régua não é "ruim" inteiro: a régua que falhou diz onde corrigir.
- Tempo médio baixo = gancho/abertura não segurou
- Likes baixos = assunto não gerou identificação
- Compartilhamento baixo = ninguém teve motivo para mandar para alguém (CTA e ângulo)

## Como usar no Claude
1. Cole o prompt de `PROMPT-DIAGNOSTICO.md` com os dados do reel (views, tempo médio, likes, compartilhamentos, gancho, assunto, CTA, dia/hora).
2. Compare com os 3 melhores reels do canal e com concorrentes que foram bem no mesmo tema.
3. Saída obrigatória: diagnóstico por régua, o que os melhores fizeram diferente (gancho, assunto, CTA, horário), gancho novo, ângulo novo e veredito de repostar ou não, com dia/hora.
4. Toda sexta, rode `PROMPT-RELATORIO-SEMANAL.md` com os reels da semana e feche com 3 regras para a semana seguinte.

## Regras do History Zone neste diagnóstico
- Nunca inventar métrica: views/likes/compartilhamentos de terceiros só os públicos; compartilhamento de terceiro inacessível entra como "não acessível", nunca estimado.
- Gancho novo segue a voz do canal: tese na primeira frase, número absurdo documentado, direto e explicativo.
- CTA de compartilhamento nomeia a pessoa: "manda pra quem..." em vez de "compartilha".
- Horário é hipótese a testar nos dados do próprio canal, não regra importada.

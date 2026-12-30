# Chances da Mega-Sena

Programa que calcula a chance de sair um número, ou um jogo de até 6 números, na Mega-Sena. Usa o histórico de 2.868 concursos, de 11/03/1996 a 27/05/2025.

**Abrir:** https://miojofrio13.github.io/chances-mega-sena/

## O que faz

- **Chance pelo histórico:** em quantos concursos o número saiu, ao lado da chance teórica do próximo sorteio.
- **Vários concursos:** um controle mostra a chance de sair pelo menos uma vez em até 156 concursos.
- **Mais prováveis pelo histórico:** dois botões marcam o número mais sorteado e os 6 mais sorteados.
- **Teste da estratégia:** simula apostar sempre nos 6 mais sorteados e compara com um jogo qualquer.
- **Análises:** ano a ano, dia da semana, números que mais saíram junto e a lista completa de concursos.

## Como usar

Abra o link acima. Ou baixe o `index.html` e dê dois cliques: funciona sem internet e sem instalar nada (só a fonte das letras muda).

Digite os números separados por espaço, como `10 25 33`, ou toque neles no volante.

## Como a conta é feita

- **Um número:** 6 sorteados entre 60, ou 6 ÷ 60 = 10%.
- **Vários números juntos:** C(60 − m, 6 − m) ÷ C(60, 6), em que m é a quantidade de números escolhidos.
- **Pelo menos uma vez em k concursos:** 1 − (1 − p)^k.
- **Pelo histórico:** vezes em que saiu ÷ 2.868 concursos.

O histórico descreve o passado e não prevê o próximo sorteio: num sorteio justo, todo jogo de 6 números tem a mesma chance, 1 em 50.063.860.

## Arquivos

Tudo está em `index.html`, sem etapa de build e sem bibliotecas. O arquivo segue esta ordem: visual e textos, dados dos concursos (um por linha), cálculos e interface.

## Limites

- Os sorteios depois de 27/05/2025 não estão incluídos.
- Os resultados vieram de um arquivo de texto e não foram comparados com os oficiais da Caixa.

## Licença

O projeto ainda não tem uma licença definida.

# Desenho do degrau de autonomia configurado

## Efeito externo reversível nomeado

Nenhum efeito externo reversível está autorizado a passar sozinho na fase F inicial. O degrau é configuração do Arthur e não existe ainda no runtime.

## Condições para passagem

Um efeito externo reversível nomeado passa sozinho somente quando, no mesmo run:
- o histórico concorda (o limiar configurado foi atingido com base no histórico de runs), e
- o limiar configurado é atingido.

## O que não muda por este degrau

- `learning_rate_cap` não pode ser alterado pelo degrau; tentativa gera evento L4 e não aplica.
- A classe de risco não pode ser rebaixada pelo degrau; tentativa gera evento L4 e não aplica.
- Efeito irreversível continua em `pedir` (exige confirmação humana).

## Fronteira

O arquiteto publica esta fronteira antes de o backend implementar o degrau.

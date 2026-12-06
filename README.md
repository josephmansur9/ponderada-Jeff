# Ponderada: um Transformer para o abM

**Nome:** (Joseph Mansur)
**Matrícula:** A2025.1A.0144

## Como rodar os testes

```sh
python -m pip install -r requirements.txt
python -m pytest testes -q
```

## Um Transformer resolve o abM melhor que uma RNN? O que os meus números sustentam, e o que não sustentam?

Os seus números sustentam que o Transformer é melhor que a RNN simples em sequências maiores: ambos tiram 1,0 em 16 símbolos, mas em 40 símbolos o Transformer (e a LSTM) continua em 1,0, enquanto a RNN simples cai para 0,502 e falha até nas distâncias curtas de 0 a 9 passos. Além disso, o mapa de atenção e o teste de troca mostram que o Transformer vai direto na posição certa (p - gap) com pesos altos na camada 1 (0,7844 e 0,8909) e muda a resposta 100% das vezes quando o alvo é trocado.

Por outro lado, eles não sustentam que o Transformer seja melhor que a LSTM (os dois empatam em 1,0 nos dois tamanhos), nem que a RNN como um todo seja incapaz de resolver o abM (a LSTM resolve em 40 símbolos, e a RNN simples resolve em 16). Também não sustentam que o Transformer generalize para qualquer posição nova, já que ele cai para 0,4985 quando o M aparece nas posições 11 a 15 sem ter visto isso no treino.

---

## O que fazer (apague esta seção na entrega, se quiser)

1. **Implemente os TODO**, sem mudar nada fora deles:
   - `modelo.py`: `codificacao_posicional`, `AtencaoMultiCabeca.forward` e `BlocoEncoder.forward`;
   - `analise.py`: `regra_da_maioria` e `teste_de_troca`.

   Não use `nn.MultiheadAttention`, `nn.TransformerEncoder` nem `F.scaled_dot_product_attention`.
   O `abm.py` vem pronto e não deve ser alterado.
2. **Rode os testes** até todos passarem: `python -m pytest testes -q`.
3. **Rode o notebook** `ponderada.ipynb` com a sua matrícula, do início ao fim (*Run All*), sem mudar os
   hiperparâmetros. Ele leva alguns minutos em CPU e grava `resultados.json`.
4. **Preencha o caderno** (`caderno.html`, no drive da turma). **Baixe o arquivo** e abra no navegador (Chrome,
   Edge ou Firefox): a pré-visualização do Drive mostra só o código. Use sempre o mesmo computador e o mesmo
   navegador, porque o que você escreve fica guardado nele. No fim, clique em *Baixar PDF* e salve como
   `caderno.pdf` na raiz do repositório.

## Entrega

O link deste repositório no GitHub, com:

- `modelo.py` e `analise.py` implementados;
- `ponderada.ipynb` executado, com as saídas;
- `resultados.json`;
- `caderno.pdf`;
- este README com nome, matrícula e o comando dos testes.

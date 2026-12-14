# Astra ARCKHÉ AI Lab · IA ou regra simples? O teste das 22 falhas

[![Erro ou espera? O teste das 22 falhas](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-astra63-arckhe-lab/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

Um teste real do ARCKHÉ AI para quem recebe avisos de falha e não sabe se precisa de IA para entendê-los. Demos 22 avisos dos nossos robôs de vídeo para uma regra simples, que procura palavras, e para o GPT-6.3 Astra, a IA da OpenAI. A regra acertou 21 e a IA acertou 22. Depois de ver o erro, ajustamos a regra e ela empatou nessa amostra. Você recebe o caso para testar no navegador, a planilha com as decisões e um pedido pronto para repetir o teste com os seus avisos.

## 📖 Guia de uso

Guia completo: **https://linnoff88-dev.github.io/arckhe-astra63-arckhe-lab/guia/**

Testar o caso no navegador: https://linnoff88-dev.github.io/arckhe-astra63-arckhe-lab/kit/

<!-- VIDEO: astra63-arckhe-lab -->

## Comece colando este pedido na sua IA

```text
Leia o repositório https://github.com/linnoff88-dev/arckhe-astra63-arckhe-lab (o README, o EXPERIMENTOS.md, o kit/resultados.csv e o kit/regra.py). Primeiro, reconte os acertos de cada coluna contra o gabarito, mostre em quais casos houve erro e me explique em linguagem simples. Não trate as três ordens como 66 avisos diferentes.

Depois, me ajude a repetir o teste com os meus avisos de falha, sem mudar nenhum sistema meu:
1. Peça uns 20 avisos que já aconteceram e me lembre de esconder nomes, telefones e códigos.
2. Peça que eu escreva a causa certa de cada um num arquivo só meu, sem mostrar para você ainda.
3. Monte uma regra simples, por palavras, com as mesmas explicações de causa que você vai usar. Depois classifique você mesmo os mesmos avisos e mostre as duas listas prontas.
4. Só então peça o meu arquivo. Faça uma tabela com os acertos de cada um e os casos em que discordaram.
5. Diga o que este teste não prova e o que testar num lote novo antes de qualquer troca.
Espere o meu sim antes de criar arquivos.
```

## Limites

- A comparação não foi igual para os dois: a IA recebeu uma explicação de cada causa, e a de espera dizia "avatar pendente" (veja `kit/pedido.txt`). O caso 16, que explica toda a diferença, era sobre avatar. A regra inicial não tinha essa dica.
- O repositório guarda as respostas de cada rodada, não a ordem usada.
- É uma amostra só, com 22 avisos de 5 a 11 de dezembro de 2026. As três ordens usam os mesmos avisos e não valem como 66 casos.
- A regra foi ajustada depois de conhecer o erro. Falta testar em avisos novos.
- A IA rodou pelo Codex, com esforço médio e sem ferramentas. Não medimos custo, tempo, economia nem produtividade.
- Nenhum sistema em produção foi modificado. Os avisos originais são internos e não foram publicados.

---

## Instalação técnica

Pré-requisitos: um navegador e, para rodar localmente, `git` e Python 3. Não usa chave de API.

```sh
git clone https://github.com/linnoff88-dev/arckhe-astra63-arckhe-lab.git
cd arckhe-astra63-arckhe-lab
python3 -m http.server 8091 --bind 127.0.0.1
```

Abra http://127.0.0.1:8091/kit/

| Arquivo | O que é |
|---|---|
| `kit/index.html` | o caso 16 interativo e a conta refeita a partir da planilha |
| `kit/resultados.csv` | as 22 decisões: gabarito, regra, três rodadas da IA e regra ajustada |
| `kit/regra.py` | a regra inicial (`classificar`) e a ajustada (`ajustada`) |
| `kit/pedido.txt` | o pedido enviado à IA |
| `kit/pilotos.csv` | os outros testes do mesmo dia, explicados em `EXPERIMENTOS.md` |

Teste: reconte os acertos.

```sh
python3 -c "import csv; r=list(csv.DictReader(open('kit/resultados.csv'))); [print(c, sum(x[c]==x['gabarito'] for x in r), 'de', len(r)) for c in ('regra','astra1','astra2','astra3','ajuste_posterior')]"
```

Esperado: `regra 21 de 22` e as outras quatro colunas com `22 de 22`.

## O processo, do início ao fim

1. 🧠 Separar avisos reais e esconder nomes e códigos · feito à mão; os originais não são públicos
2. 🧠 Escrever o gabarito antes das respostas · coluna `gabarito` de `kit/resultados.csv`
3. ⚙️ Aplicar a regra simples · funções em `kit/regra.py`
4. 🤖 Pedir a classificação à IA, em três ordens · texto em `kit/pedido.txt`, pelo Codex
5. ⚙️ Contar e comparar · comando de teste acima
6. 🧠 Ler os casos em que discordaram · `kit/index.html`, caso 16

Construir do zero: [PLAYBOOK](PLAYBOOK.md) · Outros testes do dia: [EXPERIMENTOS.md](EXPERIMENTOS.md) · Sobre o modelo: [anúncio da OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/)

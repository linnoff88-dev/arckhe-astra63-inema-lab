# Astra ARCKHÉ AI Lab · AI or a simple rule? The 22 failure alerts test

[![Error or wait? The 22 failure alerts test](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-astra63-arckhe-lab/guia/en/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## What it is

ARCKHÉ AI ran this test for anyone who receives failure alerts and wonders whether they need AI to make sense of them. We gave 22 alerts from our video bots to a simple rule that looks for keywords and to GPT-6.3 Astra, OpenAI’s AI model. The rule got 21 right, and the AI got all 22 right. After looking at the one mistake, we adjusted the rule, and it matched the AI’s score on this sample. You can try the case in your browser, see the spreadsheet with the results, and use a ready-made prompt to repeat the test with your own alerts.

## 📖 User guide

[Full guide](https://linnoff88-dev.github.io/arckhe-astra63-arckhe-lab/guia/en/)

[Try the case in your browser](https://linnoff88-dev.github.io/arckhe-astra63-arckhe-lab/kit/) (the kit and `EXPERIMENTOS.md` are in Portuguese)

<!-- VIDEO: astra63-arckhe-lab -->

## Start by pasting this prompt into your AI tool

```text
Read the repository at https://github.com/linnoff88-dev/arckhe-astra63-arckhe-lab, including README, EXPERIMENTOS.md, kit/resultados.csv and kit/regra.py. First, check each column against the answer key and count the correct answers. Show me which cases were wrong and explain them in plain language. The three orders use the same alerts, so don't count them as 66 different alerts.

Then help me repeat the test with my own failure alerts, without changing any of my systems:
1. Ask me for about 20 real alerts and remind me to hide names, phone numbers and codes.
2. Ask me to write the correct cause of each alert in a file of my own, without showing it to you yet.
3. Build a simple keyword rule, using the same cause explanations you will use. Then classify the same alerts yourself and show me both finished lists.
4. Only then ask for my file. Make a table with how many each method got right and the cases where they disagreed.
5. Explain what conclusions this test supports and where the evidence stops. Tell me what to test on a new batch before making any changes.
Wait for me to say yes before creating any files.
```

## Limitations

- The comparison was not equal: the AI got an explanation of each cause, and the one for waiting said "avatar pending" (see `kit/pedido.txt`, in Portuguese). Case 16, which accounts for the whole difference, was about an avatar. The initial rule had no such hint.
- The repository keeps the answers from each run, not the order used.
- The sample contains 22 alerts from 5 to 11 December 2026. All three runs used the same alerts in different orders, so the total is still 22 cases.
- We adjusted the rule after seeing the mistake. It still needs to be tested on new alerts.
- We ran the AI through Codex with medium reasoning effort and no tools. We did not measure cost, time, savings, or productivity.
- We made no changes to production systems. The original alerts are internal and remain unpublished.

---

## Technical installation

You need a browser. To run the kit locally, you also need `git` and Python 3. No API key is required.

```sh
git clone https://github.com/linnoff88-dev/arckhe-astra63-arckhe-lab.git
cd arckhe-astra63-arckhe-lab
python3 -m http.server 8091 --bind 127.0.0.1
```

Open http://127.0.0.1:8091/kit/

| File | What it contains |
|---|---|
| `kit/index.html` | Interactive case 16 and the scores recalculated from the spreadsheet |
| `kit/resultados.csv` | The answer key and the results for all 22 alerts from the original rule, the three AI runs, and the adjusted rule |
| `kit/regra.py` | The original rule (`classificar`) and the adjusted rule (`ajustada`) |
| `kit/pedido.txt` | The prompt we sent to the AI |
| `kit/pilotos.csv` | The other tests from the same day, explained in `EXPERIMENTOS.md` |

Run this command to count the correct answers again.

```sh
python3 -c "import csv; r=list(csv.DictReader(open('kit/resultados.csv'))); [print(c, sum(x[c]==x['gabarito'] for x in r), 'de', len(r)) for c in ('regra','astra1','astra2','astra3','ajuste_posterior')]"
```

You should see `regra 21 de 22` and `22 de 22` for each of the other four columns.

## The process from start to finish

1. 🧠 Select real alerts and hide names and codes · done by hand, with the original alerts kept private
2. 🧠 Write the answer key before collecting the results · see the `gabarito` column in `kit/resultados.csv`
3. ⚙️ Apply the simple rule · use the functions in `kit/regra.py`
4. 🤖 Ask the AI to classify the alerts in three different orders · run the prompt in `kit/pedido.txt` through Codex
5. ⚙️ Count and compare the results · run the test command above
6. 🧠 Review where the rule and the AI disagreed · see case 16 in `kit/index.html`

[Build it from scratch with the PLAYBOOK](PLAYBOOK.en.md) · [See the other tests from that day in EXPERIMENTOS.md](EXPERIMENTOS.md) (in Portuguese) · [Read OpenAI’s announcement about the model](https://openai.com/index/introducing-gpt-6-3-astra/)

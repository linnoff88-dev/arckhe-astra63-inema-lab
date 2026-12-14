# Build from scratch · What did the AI notice?

In a sample of 22 records, a missing word changed the decision. See how a simple adjustment matched the AI.

```text
Make a prediction → kit/index.html → See the result in the kit → Check the limit
```

## Build

Create an empty folder. Save the entire block below as index.html in that folder. Open the file in your browser. If you want to rebuild the page instead of copying it, give your agent the prompt below and the code block as a reference. The page data is already embedded in the code. For the spreadsheet links to work, save the files from the download list in the same folder.

1. Create kit/index.html and a table using the columns from resultados.csv. For each prediction column, compare each cell with the answer key in the same row. Award one point for each match. Check that there are 22 unique IDs.
2. Show the total for each method and list the discrepancies. To test it, change a correct prediction in a copy and confirm that the total drops by one point. The file regra.py contains the original and adjusted logic. The internal texts were not published. The spreadsheet lets you verify the scores without rerunning the private inference.

## 1 · 🧠 Open the example in your browser

Copy the example below to build the page. For the ready-to-use version, go to the repository. Run it locally from the project root. Open the address below.

```sh
git clone https://github.com/linnoff88-dev/arckhe-astra63-arckhe-lab.git
cd arckhe-astra63-arckhe-lab
python3 -m http.server 8091 --bind 127.0.0.1
```

[http://127.0.0.1:8091/kit/](http://127.0.0.1:8091/kit/)

## 2 · ⚙️ Build

- [kit/index.html](kit/index.html) · HTML + CSS + JavaScript. We selected 22 incidents across eight categories from December 5 to 11, 2026. The model received the possible categories and excerpts that were up to 122 characters long before anonymization. The message was cut off before the word “pending.” The model inferred a waiting state from the avatar context. The original rule classified the case as a technical error.
- [guia/en/index.html](guia/en/index.html) · Step by step
- [guia/assets/](guia/assets/) · JPG

## 3 · 🤖 Prompt for the agent

> Attach kit/resultados.csv. Count the correct entries in each column against the answer key. Show the IDs where results differ and report the later adjustment separately. Do not treat the three orderings as 66 independent records.

## 4 · ⚙️ Acceptance test

Choose an answer and reveal the explanation. Open the CSV and compare case 16 across the five prediction columns.

| Scenario | Result | Interpretation |
|---|---|---|
| Original rule|21 of 22|One error |
| Astra · medium effort|22 of 22|Three orderings |

## 5 · 🧠 Limits

The revised rule also got all 22 right after we used the error to revise it. Reordering the same rows doesn't create independent cases. We need new data. We ran the test with Codex at medium effort and with no tools available for the task. We did not measure subscription savings, video recovery, or productivity gains. No production systems were modified.
<!-- local-kit -->
## Full code

> Build a standalone HTML page with the data and interactions shown in the reference. Use only local HTML, CSS, and JavaScript. Before you finish, run the acceptance test below on both small and large screens.

Files to download · [index.html](kit/index.html) · [pedido.txt](kit/pedido.txt) · [regra.py](kit/regra.py) · [resultados.csv](kit/resultados.csv)

```html
<!doctype html><html lang="pt-BR"><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>O que a IA percebeu?</title><style>
*{box-sizing:border-box}body{background:#0c0c10;color:#f7f6f1;font:18px/1.5 system-ui;margin:0}main{max-width:1020px;margin:auto;padding:4vw 5vw}header{display:flex;justify-content:space-between;border-bottom:1px solid #3a3a40;padding-bottom:14px;font:700 14px monospace;letter-spacing:1px}a,strong,output,b{color:#facc15}h1{font:800 clamp(36px,6vw,70px)/1.05 Sora,system-ui;letter-spacing:-.045em;margin:48px 0 15px}p{max-width:720px;color:#c6c8cf}section{margin:24px 0;background:#18191f;border-radius:18px;padding:clamp(14px,3vw,32px)}label{display:inline-grid;grid-template-columns:minmax(0,1fr);gap:6px;margin:5px 12px 10px 0;max-width:calc(100% - 12px)}button,select,input{font:inherit;min-width:0;max-width:100%;border:1px solid #696970;background:#272932;color:white;padding:10px;border-radius:8px}input{width:110px}button{cursor:pointer;background:#facc15;color:#111;font-weight:700}article{border-bottom:1px solid #424249;padding:16px 0}i{display:block;border-radius:6px;height:9px;margin-top:10px;background:linear-gradient(90deg,#51c9c2,#facc15)}output{display:block;font-size:clamp(21px,3vw,30px);font-weight:bold;margin:18px 0}small,footer{color:#acb0b9;font-size:15px}canvas{display:block;width:100%}summary{cursor:pointer}footer{padding:14px 0}a{overflow-wrap:anywhere}button:focus-visible{outline:3px solid white}
</style><main><header><span>ARCKHÉ AI / ASTRA</span><span>04 — 04</span></header><h1>O que a IA percebeu?</h1><p>Em 22 registros selecionados, uma palavra ausente mudou a decisão. Veja onde um ajuste simples alcançou a IA.</p><section><b>Trecho didático do caso 16</b><p>Falhou o download do avatar. O vídeo […] segue…</p><label>Como classificar?<select id="resp"><option>Erro técnico</option><option>Espera externa</option><option>Dados insuficientes</option></select></label><button id="go">Ver a explicação</button><output id="out"></output><p id="why"></p></section><details><summary>Editar a planilha e recalcular</summary><p>Na primeira linha de dados, troque a terceira coluna de apelo para espera. A regra cai para 20 acertos. Cole outra cópia do CSV para testar.</p><textarea id="plan" aria-label="Planilha CSV" style="width:100%" rows="9">caso,gabarito,regra,astra1,astra2,astra3,ajuste_posterior
0,apelo,apelo,apelo,apelo,apelo,apelo
1,apelo,apelo,apelo,apelo,apelo,apelo
2,publicacao,publicacao,publicacao,publicacao,publicacao,publicacao
3,espera,espera,espera,espera,espera,espera
4,prazo,prazo,prazo,prazo,prazo,prazo
5,apelo,apelo,apelo,apelo,apelo,apelo
6,fatos,fatos,fatos,fatos,fatos,fatos
7,apelo,apelo,apelo,apelo,apelo,apelo
8,sem_recibo,sem_recibo,sem_recibo,sem_recibo,sem_recibo,sem_recibo
9,tecnico,tecnico,tecnico,tecnico,tecnico,tecnico
10,espera,espera,espera,espera,espera,espera
11,revisao,revisao,revisao,revisao,revisao,revisao
12,apelo,apelo,apelo,apelo,apelo,apelo
13,apelo,apelo,apelo,apelo,apelo,apelo
14,sem_recibo,sem_recibo,sem_recibo,sem_recibo,sem_recibo,sem_recibo
15,prazo,prazo,prazo,prazo,prazo,prazo
16,espera,tecnico,espera,espera,espera,espera
17,apelo,apelo,apelo,apelo,apelo,apelo
18,apelo,apelo,apelo,apelo,apelo,apelo
19,prazo,prazo,prazo,prazo,prazo,prazo
20,apelo,apelo,apelo,apelo,apelo,apelo
21,apelo,apelo,apelo,apelo,apelo,apelo</textarea><button id="resetCsv">Restaurar planilha</button></details><section aria-live="polite" id="rows"></section>
<p>O gabarito foi definido antes da avaliação com base nos registros completos. A classificação foi feita sobre trechos truncados. A regra revisada foi ajustada depois de ver o erro. Uma nova amostra é necessária para avaliar se o ajuste generaliza.</p><a href="resultados.csv">Conferir 22 decisões sem dados privados</a> · <a href="../guia/#comecar">Voltar ao guia e copiar o pedido</a>
<script>go.onclick=()=>{out.textContent=['A falha parecia técnica.','Você acertou: era espera.','Boa cautela. O trecho era ambíguo.'][resp.selectedIndex];why.textContent='O registro completo dizia que o avatar seguia pendente. O Astra respondeu espera, mas com uma dica: o pedido dele já dizia “espera (avatar pendente)”. A regra inicial buscava a palavra pending (pendente), ausente no trecho. Consulte o estado existente antes de decidir se é preciso tentar de novo.'};const labels=['Regra inicial','Astra 6.3 · rodada 1','Astra 6.3 · rodada 2','Astra 6.3 · rodada 3','Regra ajustada na amostra']
function recalc(){
 const [head,...lines]=plan.value.trim().split(/\r?\n/), data=lines.map(l=>l.split(','))
 if(head!==plan.defaultValue.split('\n')[0]||data.length!==22||new Set(data.map(r=>r[0])).size!==22||data.some(r=>r.length!==7||!/^(\d|1\d|2[01])$/.test(r[0])||r.some(v=>!v.trim()))){rows.textContent='Confira o cabeçalho e os 22 IDs únicos de 0 a 21, com sete campos por linha.';return}
 rows.innerHTML=labels.map((m,i)=>{const diff=data.filter(r=>r[1]!==r[i+2]).map(r=>Number(r[0])),n=data.length-diff.length;return '<article>'+m+' · <b>'+n+'/22</b> · '+(diff.length?'Divergências nos IDs '+diff.join(', '):'Sem divergências')+'<i style="width:'+100*n/22+'%"></i></article>'}).join('')
}
plan.oninput=recalc; resetCsv.onclick=()=>{plan.value=plan.defaultValue;recalc()};recalc()
</script><footer>ARCKHÉ AI · Estudo de 12/12/2026 · <a href="https://openai.com/index/introducing-gpt-6-3-astra/">Anúncio do modelo pela OpenAI</a></footer></main></html>
```

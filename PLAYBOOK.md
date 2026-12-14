# Construir do zero · O que a IA percebeu?

Em 22 registros selecionados, uma palavra ausente mudou a decisão. Veja onde um ajuste simples alcançou a IA.

```text
Faça uma previsão → kit/index.html → Veja o resultado no kit → Confira o limite
```

## Construção

Crie uma pasta vazia. Dentro dela, salve o bloco completo abaixo como index.html. Abra esse arquivo no navegador. Se quiser reconstruir em vez de copiar, entregue o pedido abaixo e o bloco como referência ao seu agente. Os dados usados pela página já estão dentro do código. Os links de planilhas exigem os arquivos da lista de downloads, na mesma pasta.

1. Crie kit/index.html e uma tabela com as colunas do arquivo resultados.csv. Para cada coluna de previsão, compare cada célula com o gabarito da mesma linha. Some um ponto por igualdade. Verifique se há 22 identificadores únicos.
2. Mostre a soma de cada método e a lista de divergências. Para testar, mude uma previsão correta em uma cópia e confirme que o total cai um ponto. O arquivo regra.py contém a lógica original e a ajustada. Os textos internos não foram publicados. A planilha permite conferir as notas, sem repetir a inferência privada.

## 1 · 🧠 Abra o exemplo no navegador

Copie o exemplo abaixo para construir a página. Para obter a versão pronta, use o repositório. Execute localmente a partir da raiz do projeto. Abra o endereço abaixo.

```sh
git clone https://github.com/linnoff88-dev/arckhe-astra63-arckhe-lab.git
cd arckhe-astra63-arckhe-lab
python3 -m http.server 8091 --bind 127.0.0.1
```

[http://127.0.0.1:8091/kit/](http://127.0.0.1:8091/kit/)

## 2 · ⚙️ Construção

- [kit/index.html](kit/index.html) · HTML + CSS + JavaScript. Selecionamos 22 ocorrências de oito tipos, de 5 a 11 de dezembro de 2026. O modelo recebeu trechos de até 122 caracteres antes da anonimização e as classes possíveis. A mensagem foi cortada antes da palavra pending. O modelo inferiu espera pelo contexto do avatar. A regra inicial tratou o caso como erro técnico.
- [guia/index.html](guia/index.html) · Passo a passo
- [guia/assets/](guia/assets/) · JPG

## 3 · 🤖 Pedido para o agente

> Anexe kit/resultados.csv. Conte os acertos de cada coluna em relação ao gabarito. Mostre os IDs divergentes e separe o ajuste posterior. Não trate as três ordens como 66 registros independentes.

## 4 · ⚙️ Teste de aceitação

Escolha uma resposta e revele a explicação. Abra o CSV e compare o caso 16 nas cinco colunas de previsão.

| Cenário | Resultado | Leitura |
|---|---|---|
| Regra inicial|21 de 22|Um erro |
| Astra · médio|22 de 22|Três ordens |

## 5 · 🧠 Limites

A regra revisada também acertou os 22 depois de conhecer o erro. Repetir as mesmas linhas em outra ordem não cria casos independentes. Precisamos de dados novos. O teste foi feito pelo Codex com esforço médio e sem ferramentas na tarefa. Não medimos economia de assinatura, recuperação de vídeos ou aumento de produtividade. Nenhum sistema de produção foi modificado.
<!-- local-kit -->
## Código completo

> Construa uma página HTML independente com os dados e a interação da referência. Use apenas HTML, CSS e JavaScript local. Antes de concluir, reproduza o teste de aceitação abaixo em tela pequena e grande.

Arquivos para baixar · [index.html](kit/index.html) · [pedido.txt](kit/pedido.txt) · [regra.py](kit/regra.py) · [resultados.csv](kit/resultados.csv)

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

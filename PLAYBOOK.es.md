# Construir desde cero · ¿Qué detectó la IA?

En 22 registros seleccionados, una palabra ausente cambió la decisión. Mira en qué caso un ajuste sencillo igualó el resultado de la IA.

```text
Haz una predicción → kit/index.html → Mira el resultado en el kit → Comprueba el límite
```

## Construcción

Crea una carpeta vacía. Guarda en ella el bloque completo de abajo como index.html. Abre el archivo en el navegador. Si prefieres reconstruir la página en lugar de copiarla, dale a tu agente la solicitud de abajo y el bloque de código como referencia. Los datos de la página ya están incluidos en el código. Para que funcionen los enlaces a las hojas de cálculo, guarda los archivos de la lista de descargas en la misma carpeta.

1. Crea kit/index.html y una tabla con las columnas del archivo resultados.csv. Para cada columna de predicción, compara cada celda con la respuesta correcta de la misma fila. Suma un punto por cada coincidencia. Comprueba que haya 22 identificadores únicos.
2. Muestra el total de cada método y la lista de discrepancias. Para hacer la prueba, cambia una predicción correcta en una copia y comprueba que el total baje un punto. El archivo regra.py contiene la lógica original y la ajustada. Los textos internos no se publicaron. La hoja de cálculo permite comprobar las puntuaciones sin repetir la inferencia privada.

## 1 · 🧠 Abre el ejemplo en el navegador

Copia el ejemplo de abajo para crear la página. Para obtener la versión lista para usar, ve al repositorio. Ejecuta el comando localmente desde la raíz del proyecto. Abre la dirección que aparece abajo.

```sh
git clone https://github.com/linnoff88-dev/arckhe-astra63-arckhe-lab.git
cd arckhe-astra63-arckhe-lab
python3 -m http.server 8091 --bind 127.0.0.1
```

[http://127.0.0.1:8091/kit/](http://127.0.0.1:8091/kit/)

## 2 · ⚙️ Construcción

- [kit/index.html](kit/index.html) · HTML + CSS + JavaScript. Seleccionamos 22 incidencias de ocho tipos, del 5 al 11 de diciembre de 2026. El modelo recibió fragmentos que tenían hasta 122 caracteres antes de la anonimización, junto con las clases posibles. El mensaje se cortó antes de la palabra pending. El modelo dedujo por el contexto del avatar que había una espera. La regla inicial clasificó el caso como un error técnico.
- [guia/es/index.html](guia/es/index.html) · Paso a paso
- [guia/assets/](guia/assets/) · JPG

## 3 · 🤖 Solicitud para el agente

> Adjunta kit/resultados.csv. Cuenta los aciertos de cada columna comparándola con las respuestas correctas. Muestra los identificadores donde hay discrepancias y presenta por separado el ajuste posterior. No trates los tres ordenamientos como 66 registros independientes.

## 4 · ⚙️ Prueba de aceptación

Elige una respuesta y revela la explicación. Abre el CSV y compara el caso 16 en las cinco columnas de predicción.

| Escenario | Resultado | Interpretación |
|---|---|---|
| Regla inicial|21 de 22|Un error |
| Astra · medio|22 de 22|Tres órdenes |

## 5 · 🧠 Límites

La regla revisada también acertó los 22 casos después de conocer el error. Repetir las mismas filas en otro orden no crea casos independientes. Necesitamos datos nuevos. La prueba se hizo con Codex en el nivel de esfuerzo medio y sin usar herramientas para la tarea. No medimos el ahorro en la suscripción, la recuperación de videos ni el aumento de productividad. No se modificó ningún sistema de producción.
<!-- local-kit -->
## Código completo

> Crea una página HTML independiente con los datos y las interacciones de la referencia. Usa únicamente HTML, CSS y JavaScript locales. Antes de terminar, ejecuta la prueba de aceptación de abajo en pantallas pequeñas y grandes.

Archivos para descargar · [index.html](kit/index.html) · [pedido.txt](kit/pedido.txt) · [regra.py](kit/regra.py) · [resultados.csv](kit/resultados.csv)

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

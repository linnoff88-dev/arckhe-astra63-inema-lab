# Astra ARCKHÉ AI Lab · ¿IA o una regla simple? La prueba de las 22 fallas

[![¿Error o espera? La prueba de las 22 fallas](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-astra63-arckhe-lab/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

Una prueba real de ARCKHÉ AI para quienes reciben avisos de falla y no saben si necesitan IA para entenderlos. Les dimos 22 avisos de nuestros robots de video a una regla simple que busca palabras y a GPT-6.3 Astra, la IA de OpenAI. La regla acertó 21 y la IA acertó 22. Después de ver el error, ajustamos la regla y ambas empataron en esta muestra. Tienes el caso para probarlo en el navegador, la hoja de cálculo con las decisiones y una instrucción lista para repetir la prueba con tus propios avisos.

## 📖 Guía de uso

Guía completa **https://linnoff88-dev.github.io/arckhe-astra63-arckhe-lab/guia/es/**

[Prueba el caso en el navegador](https://linnoff88-dev.github.io/arckhe-astra63-arckhe-lab/kit/) (el kit y `EXPERIMENTOS.md` están en portugués).

<!-- VIDEO: astra63-arckhe-lab -->

## Empieza pegando esta instrucción en tu IA

```text
Lee el repositorio https://github.com/linnoff88-dev/arckhe-astra63-arckhe-lab (README, EXPERIMENTOS.md, kit/resultados.csv y kit/regra.py). Primero, vuelve a contar los aciertos de cada columna comparándola con la clave de respuestas. Muéstrame en qué casos hubo errores y explícamelos con palabras sencillas. No cuentes los tres órdenes como si fueran 66 avisos distintos.

Luego, ayúdame a repetir la prueba con mis avisos de falla, sin cambiar ninguno de mis sistemas:
1. Pídeme unos 20 avisos de fallas que ya ocurrieron y recuérdame que oculte los nombres, teléfonos y códigos.
2. Pídeme que escriba la causa correcta de cada aviso en un archivo solo mío, sin mostrártelo todavía.
3. Crea una regla simple basada en palabras, con las mismas explicaciones de causa que usarás tú. Después, clasifica tú también los mismos avisos y muéstrame las dos listas terminadas.
4. Solo entonces pídeme mi archivo. Haz una tabla con los aciertos de cada uno y los casos en que no coincidieron.
5. Dime qué no demuestra esta prueba y qué habría que probar con un grupo nuevo de avisos antes de hacer cualquier cambio.
Espera a que te diga que sí antes de crear archivos.
```

## Límites

- La comparación no fue igual para los dos: la IA recibió una explicación de cada causa, y la de espera decía "avatar pendiente" (ver `kit/pedido.txt`, en portugués). El caso 16, que explica toda la diferencia, era sobre un avatar. La regla inicial no tenía esa pista.
- El repositorio guarda las respuestas de cada ronda, no el orden usado.
- Es una sola muestra con 22 avisos del 5 al 11 de diciembre de 2026. Los tres órdenes usan los mismos avisos y no cuentan como 66 casos.
- Ajustamos la regla después de conocer el error. Falta probarla con avisos nuevos.
- Usamos la IA a través de Codex, con esfuerzo medio y sin herramientas. No medimos costos, tiempo, ahorro ni productividad.
- No modificamos ningún sistema en producción. Los avisos originales son internos y no se publicaron.

---

## Instalación técnica

Necesitas un navegador. Para ejecutar el kit de forma local, también necesitas `git` y Python 3. No se usa ninguna clave de API.

```sh
git clone https://github.com/linnoff88-dev/arckhe-astra63-arckhe-lab.git
cd arckhe-astra63-arckhe-lab
python3 -m http.server 8091 --bind 127.0.0.1
```

Abre http://127.0.0.1:8091/kit/

| Archivo | Qué es |
|---|---|
| `kit/index.html` | el caso 16 interactivo y el recuento hecho a partir de la hoja de cálculo |
| `kit/resultados.csv` | las 22 decisiones, con las respuestas correctas, la regla, las tres rondas de la IA y la regla ajustada |
| `kit/regra.py` | la regla inicial (`classificar`) y la ajustada (`ajustada`) |
| `kit/pedido.txt` | la instrucción enviada a la IA |
| `kit/pilotos.csv` | las otras pruebas del mismo día, explicadas en `EXPERIMENTOS.md` |

Vuelve a contar los aciertos para verificar el resultado.

```sh
python3 -c "import csv; r=list(csv.DictReader(open('kit/resultados.csv'))); [print(c, sum(x[c]==x['gabarito'] for x in r), 'de', len(r)) for c in ('regra','astra1','astra2','astra3','ajuste_posterior')]"
```

El resultado esperado es `regra 21 de 22` y `22 de 22` en las otras cuatro columnas.

## El proceso, de principio a fin

1. 🧠 Seleccionar avisos reales y ocultar nombres y códigos · se hizo a mano y los originales son internos
2. 🧠 Escribir las respuestas correctas antes de recibir las de la regla y la IA · columna `gabarito` de `kit/resultados.csv`
3. ⚙️ Aplicar la regla simple · funciones en `kit/regra.py`
4. 🤖 Pedirle a la IA que clasifique los avisos en tres órdenes diferentes · texto en `kit/pedido.txt`, a través de Codex
5. ⚙️ Contar y comparar · comando de prueba de arriba
6. 🧠 Revisar dónde discreparon · caso 16 en `kit/index.html`

[PLAYBOOK](PLAYBOOK.es.md) para construir desde cero · Otros experimentos del día en [EXPERIMENTOS.md](EXPERIMENTOS.md) (en portugués) · Más sobre el modelo en el [anuncio de OpenAI](https://openai.com/index/introducing-gpt-6-3-astra/)

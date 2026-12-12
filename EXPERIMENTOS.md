# O que estes testes permitem decidir?

Em 12/12/2026 usamos o Codex com GPT-6.3 Astra, esforço médio, em leitura. Usamos trechos de registros e casos simulados. Nenhum dos testes reenviou um trabalho ou mudou uma fila. A recomendação é manter o processo atual e medir em casos novos.

| Teste | Referência e resultado | Limite |
|---|---|---|
| A · Vídeos | Em dez falhas selecionadas, o Astra identificou sete problemas de apelo, dois de montagem e um de revisão independente. Acertou 10/10 com texto e repetiu com a imagem do teste D presente. | Identificou a frente de correção. Não medimos recuperação. Há sobreposição com B. |
| B · Vigia | Regra inicial 21/22. Astra 22/22 em três ordens. Regra ajustada 22/22 depois de ver a resposta. | Uma ocorrência ambígua de espera por avatar explica toda a diferença. Não somar as rodadas. O pedido à IA explicava a classe como "espera (avatar pendente)", uma dica ligada ao caso 16 que a regra inicial não tinha. |
| C · EXB simulado | Acertou as seis rotas descritas no pedido. Somar CSV e contar linhas são locais, resumo usa execução normal, render e avatar em andamento aguardam, capa reprovada vai à revisão. | As regras foram fornecidas. Não medimos roteamento real, custo ou latência. |
| D · Revisão visual | O texto de teste dizia 21. Sem imagem, o modelo indicou falta de evidência. Com a captura da fila, respondeu 20, consistente com dez minutos de seis entradas e quatro saídas. | Uma imagem estática com o valor escrito. Não mede contagem visual independente, áudio, movimento ou sincronização. |

## Como conferir

Em [A, C e D](kit/pilotos.csv), a, m e r indicam apelo, montagem e revisão. Em D, −1 significa ausência de evidência visual. A, C e D compartilharam um pedido por condição. Recrie a imagem abrindo a [simulação](https://linnoff88-dev.github.io/arckhe-astra63-criatividade/kit/) com 6 e 4. Em [B](kit/resultados.csv), compare cada coluna com o gabarito fixado antes das rodadas. Consulte a [regra](kit/regra.py) e o [pedido](kit/pedido.txt). A entrada foi limitada aos primeiros 122 caracteres com identificadores mascarados. O CSV permite recontar as decisões. As mensagens internas ficam privadas.

## Antes de mudar qualquer serviço

Congele a regra revisada e compare os dois métodos em um lote posterior, sem exemplos repetidos. Um segundo leitor deve rotular as causas sem ver as previsões. Registre erros por classe, reenvios indevidos, minutos de revisão e entregas aceitas. Para vídeo, inclua pares iguais com som adiantado ou atrasado e meça o desvio em segundos. Interrompa se a proposta duplicar envios ou omitir uma falha crítica.

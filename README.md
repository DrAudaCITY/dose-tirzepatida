# Calculadora de dose — tirzepatida (Mounjaro)

Site: **https://draudacity.github.io/dose-tirzepatida/**

Converte a dose de tirzepatida de miligramas para **unidades de seringa de insulina (UI)** e mililitros, em qualquer apresentação: caneta de dose única, KwikPen multidose, frasco-ampola ou solução manipulada.

Página única, HTML + JavaScript puro, sem dependências e sem nenhuma requisição externa — abre offline.

## Por que essa conta não é óbvia

A bula rotula a caneta pela **dose entregue**, não pela concentração. Como o volume por aplicação muda entre os formatos (0,5 mL na dose única, 0,6 mL na multidose), a mesma marcação de mg corresponde a concentrações diferentes:

| Rótulo | Caneta / frasco de dose única (0,5 mL) | KwikPen / frasco multidose (0,6 mL por dose) |
| --- | --- | --- |
| 2,5 mg | 5,00 mg/mL | 4,17 mg/mL |
| 5 mg | 10,00 mg/mL | 8,33 mg/mL |
| 7,5 mg | 15,00 mg/mL | 12,50 mg/mL |
| 10 mg | 20,00 mg/mL | 16,67 mg/mL |
| 12,5 mg | 25,00 mg/mL | 20,83 mg/mL |
| 15 mg | 30,00 mg/mL | 25,00 mg/mL |

Quem aspira 0,5 mL de um KwikPen de 5 mg supondo que está pegando 5 mg pega na verdade **4,17 mg** — 17% a menos. A calculadora exige a escolha do formato antes de qualquer conta.

O KwikPen contém 2,4 mL e entrega 4 doses de 0,6 mL. No Brasil, a Anvisa registrou a versão multidose em 18/03/2026, nas seis concentrações de 2,5 a 15 mg.

## O que a ferramenta faz

- Conversão nos dois sentidos: **mg → UI** e **UI → mg**
- Seringas de 0,3 mL (30 UI), 0,5 mL (50 UI), 1 mL (100 UI) e tuberculina, com o traço mínimo selecionável (0,5 / 1 / 2 / 5 UI)
- Arredonda para o traço que existe de verdade na seringa e mostra a **dose realmente aplicada** e o desvio percentual em relação ao alvo
- Desenho da seringa com o êmbolo na posição calculada, na escala da seringa escolhida
- Doses por dispositivo e sobra, com ajuste para o volume que se consegue aspirar na prática (sobrepreenchimento e espaço morto)
- Custo por mg e por aplicação, opcional
- Avisos automáticos: volume acima da capacidade da seringa, dose pequena demais para leitura confiável, desvio maior que 5% por limitação do traço, dose acima do máximo de 15 mg/semana, e fracionamento de dispositivo de dose única (que não tem conservante)
- Tabela comparativa das apresentações e o esquema de escalonamento de bula

## Aviso

Ferramenta de apoio ao cálculo, **sem valor de prescrição**. A tirzepatida é medicamento sob prescrição com retenção de receita. Aspirar o conteúdo de canetas com seringa **não é o modo de uso aprovado em bula** e envolve risco de erro de dose, perda de esterilidade e de estabilidade do produto. Confirme toda dose com médico ou farmacêutico.

Projeto independente, sem qualquer vínculo com a Eli Lilly. Mounjaro é marca registrada de seu titular, citada apenas para identificar o produto.

## Fontes

- [DailyMed — Mounjaro / Mounjaro KwikPen](https://dailymed.nlm.nih.gov/dailymed/drugInfo.cfm?setid=d2d7da5d-ad07-4228-955f-cf7e355c8cc0)
- [EMA — informação do produto](https://www.ema.europa.eu/en/documents/product-information/mounjaro-epar-product-information_en.pdf)
- [Bula Mounjaro (Brasil)](https://consultaremedios.com.br/mounjaro/bula)
- [Anvisa aprova a versão multidose](https://guiadafarmacia.com.br/anvisa-aprova-mounjaro-com-multiplas-doses-em-uma-unica-caneta/)

## Build

O fonte é `../index.html`, já standalone. `node build.js` copia para `dist/`, escreve o `.nojekyll` e falha se alguma requisição externa tiver entrado na página.

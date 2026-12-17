# Museu Bíblico 3D · Modelos abertos de Blender

<p align="center"><a href="README.md">English</a> · <a href="README.he.md">עברית</a> · <a href="README.el.md">Ελληνικά</a> · <a href="README.de.md">Deutsch</a> · <a href="README.es.md">Español</a> · <b>Português</b> · <a href="README.fr.md">Français</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.zh-CN.md">简体中文</a></p>

[![License: CC BY-SA 4.0](https://img.shields.io/badge/license-CC%20BY--SA%204.0-blue.svg)](LICENSE)

Modelos editáveis de Blender de lugares da Bíblia e dos primeiros séculos da história da Igreja. Cada obra citada tem o respetivo crédito e uma ligação para o original. São os modelos do museu em linha **[3dbiblemuseum.org](https://3dbiblemuseum.org/?lang=pt)**.

**[Visitar o museu](https://3dbiblemuseum.org/?lang=pt)** · **[Percorrer o Segundo Templo](https://3dbiblemuseum.org/jerusalem?lang=pt)** · **[Verificar, corrigir ou contribuir](#verificar-corrigir-ou-contribuir)**

![O vestíbulo e o átrio interior do Segundo Templo](previews/second-temple.jpg)

| O Grande Teatro, meados do século I | O Grande Teatro, meados do século II | A Basílica de São João, finais do século VI |
| --- | --- | --- |
| ![O teatro de Éfeso no tempo de Paulo](previews/great-theatre-1st-century.jpg) | ![O teatro romano depois da remodelação](previews/great-theatre-2nd-century.jpg) | ![A basílica com cúpulas na colina de Ayasuluk](previews/basilica-of-st-john.jpg) |

## Modelos

| Lugar | Edifício | Com a envolvente | Créditos |
| --- | --- | --- | --- |
| Jerusalém, c. 66 d.C. | [second-temple.blend](models/01-jerusalem-second-temple/second-temple.blend) | [second-temple-surroundings.blend](models/01-jerusalem-second-temple/second-temple-surroundings.blend) | [Obras citadas](models/01-jerusalem-second-temple/CREDITS.md) |
| Éfeso, meados do século I | [great-theatre-1st-century.blend](models/02-ephesus/great-theatre-1st-century.blend) | [great-theatre-1st-century-surroundings.blend](models/02-ephesus/great-theatre-1st-century-surroundings.blend) | [Obras citadas](models/02-ephesus/CREDITS.md) |
| Éfeso, meados do século II | [great-theatre-2nd-century.blend](models/02-ephesus/great-theatre-2nd-century.blend) | [great-theatre-2nd-century-surroundings.blend](models/02-ephesus/great-theatre-2nd-century-surroundings.blend) | [Obras citadas](models/02-ephesus/CREDITS.md) |
| Éfeso, finais do século VI | [basilica-of-st-john.blend](models/02-ephesus/basilica-of-st-john.blend) | [basilica-of-st-john-surroundings.blend](models/02-ephesus/basilica-of-st-john-surroundings.blend) | [Obras citadas](models/02-ephesus/CREDITS.md) |

O Segundo Templo e [Éfeso](https://3dbiblemuseum.org/ephesus?lang=pt) já podem ser visitados no sítio. Também pode descarregar aqui os modelos.

O sítio, o audioguia e os filmes estão disponíveis em nove línguas: inglês, hebraico, grego, alemão, espanhol, português, francês e chinês, em escrita tradicional e simplificada.

## Abrir um modelo

Na [página principal do repositório](https://github.com/leveo/3dbiblemuseum-open-source), prima **Code › Download ZIP** para descarregar todos os modelos (cerca de 200 MB). Não precisa do Git. Para obter um único ficheiro, escolha-o na tabela acima e prima **Download raw file**. Utilize o Blender 5.2 ou uma versão posterior. As texturas estão incluídas em cada ficheiro de edifício. O ficheiro com a envolvente está ligado ao do edifício que o acompanha, por isso guarde ambos na mesma pasta.

- Uma unidade corresponde a um metro e o eixo Z aponta para cima.
- As coleções (collections) separam as partes reconstituídas dos acréscimos conjeturais e dos elementos expositivos.
- Nos ficheiros de edifícios, cada objeto tem nas propriedades personalizadas um identificador `id`, o elemento a que pertence, `component`, e um título, `title`.
- No Segundo Templo, mostre apenas uma entrada do vestíbulo de cada vez: `B · 14A` ou as duas coleções `14B`. Seguem relatos antigos diferentes. O ficheiro abre com `14A`.
- No mesmo ficheiro, **Scene › Custom Properties › Walk openings** abre as portas do Templo e afasta o véu da frente.
- O interior do Santo dos Santos segue a Mishná: dois véus, paredes cobertas com placas de ouro e uma pedra baixa. Onde o texto não indica medidas nem padrões, os pormenores são proposta nossa.
- Na sala anterior estão o candelabro, a mesa com os pães e o altar do incenso. A Bíblia e os textos rabínicos indicam a sua ordem. As distâncias exatas são escolha nossa.
- O sumo sacerdote aparece junto ao grande altar, com uma ovelha para o holocausto, e outra vez na sala. Outras seis ofertas estão ocultas em `B · 11B`. Mostre uma de cada vez e oculte a ovelha.
- Nos ficheiros com a envolvente, a linha de tempo tem marcadores para as estações e as horas de luz solar.

## Até que ponto são fiáveis

São reconstituições baseadas na investigação, não levantamentos. Grande parte de cada edifício perdeu-se. Onde faltam dados, a forma é proposta nossa, e em algumas partes sobre as quais os especialistas divergem tivemos de escolher uma solução. As casas, as árvores e a vegetação da envolvente são ilustrativas. Nenhum dos autores ou instituições dos créditos reviu ou aprovou este trabalho, e nenhum especialista independente reviu ainda os modelos.

Os modelos foram feitos para o Museu Bíblico 3D com OpenAI Codex, Claude da Anthropic, Blender e Python. No Segundo Templo, o sumo sacerdote, alguns animais e os recipientes de farinha partiram de malhas geradas com o Tripo Studio. A ovelha e o touro adaptam modelos CC0 da Grab3D, e as árvores de todas as envolventes foram geradas com o ProcThreeTree. Os [créditos](models/01-jerusalem-second-temple/CREDITS.md) indicam este material e as suas condições.

Esta tradução foi feita com o apoio de inteligência artificial. Aguarda ainda a revisão de especialistas independentes e de falantes nativos.

## Verificar, corrigir ou contribuir

Gostaríamos que especialistas pusessem estes modelos à prova. Se trabalha em arqueologia, história antiga, estudos bíblicos ou judaicos, arquitetura ou conservação, a sua opinião é a que mais nos pode ajudar. Os museus e os modeladores experientes também são muito bem-vindos.

- **Verificar.** Compare com os dados uma medida, uma parede ou um edifício inteiro. Diga-nos o que se confirma e também o que não se confirma.
- **Corrigir.** Diga-nos o que está errado e que fonte o demonstra.
- **Contribuir.** Traga uma publicação que nos tenha escapado, a sua própria investigação, uma leitura melhor de uma planta ou uma ideia para um novo lugar.

[Abra uma issue](https://github.com/leveo/3dbiblemuseum-open-source/issues/new) e indique o modelo, o `id` do objeto e uma fonte que possamos consultar. Para nos escrever em privado, utilize o [formulário do sítio](https://3dbiblemuseum.org/about?lang=pt&kind=review#contribute) ou o endereço [contributions@3dbiblemuseum.org](mailto:contributions@3dbiblemuseum.org).

No modo [Investigação](https://3dbiblemuseum.org/jerusalem?lang=pt&audience=research) do Segundo Templo, cada parte apresenta os seus fundamentos, as outras interpretações e o que ainda se desconhece. A página [Sobre](https://3dbiblemuseum.org/about?lang=pt) explica como trabalhamos e o que a IA fez.

**O que acontece a seguir.** Verificamos cada comentário na respetiva fonte. As edições concluídas são exportadas para aqui a partir da oficina do museu, pelo que uma correção surge na edição seguinte. Pela mesma razão, proponha as alterações a um `.blend` através de uma issue e não de um pull request.

Se quiser, indicamos o seu nome nos créditos. O que enviar continua a ser seu. Ao enviá-lo, permite-nos utilizá-lo nas exposições, nas nossas publicações e nestes modelos, de acordo com a licença de cada um.

## Licença

Copyright (C) 2026 3dbiblemuseum.

Os modelos, as texturas e as imagens de pré-visualização estão licenciados nos termos da [Creative Commons Atribuição-CompartilhaIgual 4.0 Internacional](https://creativecommons.org/licenses/by-sa/4.0/deed.pt) (CC BY-SA 4.0). Pode partilhá-los e adaptá-los, também para fins comerciais, desde que:

- indique os créditos e inclua uma ligação para a licença
- diga o que alterou
- partilhe o modelo adaptado com a mesma licença.

Um crédito que pode copiar:

> 3dbiblemuseum, CC BY-SA 4.0, https://github.com/leveo/3dbiblemuseum-open-source

**As imagens e os vídeos só precisam do crédito.** Trata-se de uma autorização adicional que concedemos: o que renderizar a partir dos modelos, como um diapositivo, um vídeo ou uma página impressa, não tem de ter a mesma licença.

Este resumo não constitui aconselhamento jurídico. O texto que prevalece é o de [`LICENSE`](LICENSE).

As obras dos créditos pertencem aos seus autores e mantêm as suas próprias condições. Cada `.blend` contém os mesmos créditos num bloco de texto chamado `LICENCE AND CREDITS`.

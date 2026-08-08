# Sequência de Recamán — Visualizador Animado

Uma animação interativa que desenha, arco por arco, uma das sequências numéricas mais estranhas e bonitas da matemática.

---

## Índice

- [O que é isso?](#o-que-é-isso)
- [A regra, em português claro](#a-regra-em-português-claro)
- [Vendo a regra funcionar](#vendo-a-regra-funcionar)
- [Por que vira um desenho?](#por-que-vira-um-desenho)
- [Como usar](#como-usar)
- [As configurações, uma a uma](#as-configurações-uma-a-uma)
- [Controles durante a animação](#controles-durante-a-animação)
- [O painel de informações (HUD)](#o-painel-de-informações-hud)
- [Perguntas frequentes](#perguntas-frequentes)
- [Como funciona por dentro (parte técnica)](#como-funciona-por-dentro-parte-técnica)

---

## O que é isso?

Imagine uma régua numerada — 0, 1, 2, 3, 4... — desenhada na horizontal.

Agora imagine um saltador parado no zero. Ele vai dar uma série de saltos ao longo dessa régua, e cada salto é desenhado como um **semicírculo**: metade de uma circunferência, ligando o ponto de partida ao ponto de chegada.

O primeiro salto tem tamanho 1. O segundo tem tamanho 2. O terceiro, tamanho 3. E assim por diante, para sempre — os saltos vão ficando cada vez maiores.

A única decisão que o saltador precisa tomar a cada rodada é: **para frente ou para trás?**

A resposta a essa única pergunta gera um desenho que parece uma espiral de conchas entrelaçadas, com uma complexidade que ninguém esperaria de uma regra tão simples. Essa é a **sequência de Recamán**, descoberta pelo matemático colombiano Bernardo Recamán Santos.

---

## A regra, em português claro

A cada rodada, o saltador tenta **voltar** (ir para trás). Ele só volta se as duas condições abaixo forem verdadeiras:

1. **O ponto de chegada é positivo.** Ele não pode cair em número negativo — a régua começa no zero e não existe nada à esquerda dele.
2. **Ele nunca esteve nesse ponto antes.** Cada casa da régua só pode ser pisada uma única vez na vida.

Se qualquer uma das duas falhar, ele **avança** (vai para frente).

E só. Essa é a regra inteira.

Escrita de forma mais compacta:

> **Se `posição atual − tamanho do salto` for um número positivo E ainda não visitado, vá para lá.**
> **Caso contrário, vá para `posição atual + tamanho do salto`.**

Em notação matemática (a mesma coisa, só que enxuta):

```
a(0) = 0

a(n) = a(n−1) − n    se esse valor for > 0 e ainda não usado
a(n) = a(n−1) + n    caso contrário
```

Onde `a(n)` é a posição depois do salto número `n`, e `n` é também o **tamanho** desse salto. Repare que o índice do salto e o tamanho dele são o mesmo número: o salto nº 5 tem tamanho 5.

---

## Vendo a regra funcionar

Vamos acompanhar os primeiros saltos com calma. A régua marca as posições; a coluna "tentou voltar?" mostra o raciocínio.

| Salto | Estou em | Tamanho | Tentativa de voltar | Deu certo? | Vou para |
|:-----:|:--------:|:-------:|:-------------------|:-----------|:--------:|
| 1 | 0 | 1 | 0 − 1 = **−1** | Não, é negativo | **1** |
| 2 | 1 | 2 | 1 − 2 = **−1** | Não, é negativo | **3** |
| 3 | 3 | 3 | 3 − 3 = **0** | Não, o 0 já foi usado (é onde começamos) | **6** |
| 4 | 6 | 4 | 6 − 4 = **2** | Sim! Positivo e nunca visitado | **2** |
| 5 | 2 | 5 | 2 − 5 = **−3** | Não, é negativo | **7** |
| 6 | 7 | 6 | 7 − 6 = **1** | Não, o 1 já foi usado (salto 1) | **13** |
| 7 | 13 | 7 | 13 − 7 = **6** | Não, o 6 já foi usado (salto 3) | **20** |
| 8 | 20 | 8 | 20 − 8 = **12** | Sim! Positivo e nunca visitado | **12** |

O caminho até aqui:

```
0 → 1 → 3 → 6 → 2 → 7 → 13 → 20 → 12 → 21 → 11 → 22 → 10 → 23 → 9 → 24 → 8 → 25 → 43 → ...
```

Repare no comportamento do trecho `20 → 12 → 21 → 11 → 22 → 10 → 23 → 9 → 24 → 8 → 25`: a sequência entra num vaivém, alternando entre voltar e avançar, e cada volta cai um número mais à esquerda que a anterior. É esse padrão de "costura" que produz as conchas aninhadas no desenho.

E note o salto 3, que é o mais instrutivo de todos: `3 − 3 = 0` é um resultado perfeitamente positivo... **não, na verdade não é.** Zero não é positivo. Mas mesmo que a regra permitisse zero, ele já estaria descartado pela segunda condição — o zero é o ponto de partida, já foi visitado. As duas condições barram o mesmo movimento aqui, por motivos diferentes.

---

## Por que vira um desenho?

Cada salto vira um semicírculo. Três detalhes transformam a lista de números numa imagem:

**1. O tamanho do salto define o tamanho do arco.**
Um salto de 0 para 1 tem largura 1, então o semicírculo tem raio 0,5 — minúsculo. Um salto de 20 para 12 tem largura 8, raio 4 — oito vezes maior. Como os saltos crescem indefinidamente, os arcos também crescem, e é por isso que o desenho começa apertadinho e vai se abrindo.

**2. Os arcos alternam entre cima e embaixo.**
Se todos fossem desenhados para cima, eles se empilhariam num borrão. Alternando — um em cima, um embaixo, um em cima — o desenho ganha aquele efeito de fita entrelaçada, costurando a régua. É por isso que existem duas cores: uma para os arcos de cima, outra para os de baixo.

**3. Os arcos se cruzam — e isso é normal.**
Um arco grande passa por cima de uma região onde vários arcos menores já vivem. Eles se cruzam visualmente sem que nenhum ponto da régua seja pisado duas vezes. É a mesma coisa que duas pontes de alturas diferentes cruzando o mesmo rio: elas se sobrepõem no mapa, mas não se tocam. Se você vir linhas se cruzando na animação, a sequência não está errada — é assim mesmo.

---

## Como usar

1. Abra o arquivo `.html` em qualquer navegador moderno (Chrome, Firefox, Edge, Safari). Não precisa instalar nada nem rodar servidor.
2. A tela de configuração aparece primeiro. Você pode simplesmente clicar em **Iniciar** para usar os valores padrão.
3. A animação começa: os arcos são desenhados um por vez, e a câmera vai se afastando sozinha conforme o desenho cresce.
4. Use as **setas do teclado** para acelerar ou desacelerar (veja abaixo).
5. Aperte **Esc** ou clique no botão **config** para voltar às configurações e recomeçar com outros valores.

---

## As configurações, uma a uma

### Valor máximo (limite da régua)

Até onde a régua vai. Se você colocar 1000, a animação desenha todos os saltos que couberem sem ultrapassar a posição 1000.

Note que isso **não** é o número de arcos desenhados. Como os saltos crescem, poucos saltos já cobrem muito terreno — chegar até a posição 1000 leva bem menos de 1000 arcos.

- **Valores baixos (50 a 200):** ótimo para entender a regra, dá pra acompanhar cada salto.
- **Valores médios (500 a 2000):** o padrão, mostra bem a estrutura de conchas.
- **Valores altos (10000+):** vira uma textura densa e hipnótica, mas os detalhes individuais somem.

### Duração por arco (ms)

Quanto tempo cada semicírculo leva para ser desenhado, em milissegundos, na velocidade normal (1x). O padrão é 3000, ou seja, 3 segundos por arco.

Esse valor é a base do cronômetro. A velocidade que você controla com as setas é um **multiplicador** em cima dele: a 10x, cada arco leva 300ms.

### Velocidade máxima

O teto do multiplicador. Por padrão 512, o que significa que segurando a seta para cima você pode chegar a 512 vezes a velocidade normal — cada arco em menos de 6 milissegundos.

Aumente se quiser chegar rapidamente ao fim de uma régua muito longa. Em velocidades muito altas, vários arcos são concluídos no mesmo quadro de vídeo, então você vê o desenho crescer aos blocos em vez de traço a traço.

### Itens sempre visíveis (zoom máx.)

Quantas casas da régua ficam garantidamente visíveis na tela. Isso existe para resolver um problema específico do começo da animação.

O primeiro arco vai de 0 a 1 — é minúsculo. Sem esse limite, a câmera daria um zoom absurdo nele para preencher a tela, e você veria uma curva gigante sem nenhum contexto ao redor, sem entender o que está olhando.

Com o valor em 24, a câmera nunca aproxima mais do que o necessário para mostrar 24 casas. Você enxerga os primeiros saltinhos **com a régua em volta**, entendendo o que está acontecendo.

- **Menor (10):** câmera mais próxima, arcos iniciais maiores na tela.
- **Maior (60):** câmera mais distante, mais contexto, arcos iniciais menores.

### Regra de lado do arco

Como o programa decide se um arco vai para cima ou para baixo.

- **Alternado (par/ímpar):** um arco em cima, o próximo embaixo, o próximo em cima. É o modo clássico, e o que produz o entrelaçamento mais bonito.
- **Por direção:** todos os saltos para frente ficam em cima, todos os saltos para trás ficam embaixo. Como as cores são separadas por lado, esse modo faz as cores contarem uma história: rosa é avanço, azul é retrocesso.

Nenhum dos dois modos elimina os cruzamentos entre arcos — eles são inerentes à sequência, como explicado acima. A regra só muda **onde** os cruzamentos acontecem.

### Cor de cima / Cor de baixo

Autoexplicativo — a cor dos arcos de cada lado da régua. O fundo é preto, então cores saturadas e claras funcionam melhor.

---

## Controles durante a animação

| Tecla | O que faz |
|:------|:----------|
| **↑** (seta para cima) | Acelera (multiplica a velocidade por 1,5 a cada toque) |
| **↓** (seta para baixo) | Desacelera (divide por 1,5 a cada toque) |
| **Esc** | Volta para a tela de configuração |

A mudança de velocidade não é brusca: ao apertar a seta, a velocidade **desliza** suavemente até o novo valor em vez de trocar de uma vez. Por isso o painel mostra dois números.

---

## O painel de informações (HUD)

No canto superior esquerdo:

```
12.45x / 512x  |  zoom 0.0834  |  arco 87/213  |  ticks de 10
```

- **`12.45x / 512x`** — velocidade atual e velocidade alvo. Quando você aperta a seta, o alvo muda na hora e o número da esquerda corre atrás dele.
- **`zoom 0.0834`** — o quanto a cena está reduzida. Valores menores que 1 significam que o desenho está sendo encolhido para caber na tela; no começo esse número é bem maior que 1 (câmera aproximada).
- **`arco 87/213`** — qual arco está sendo desenhado, e quantos existem no total para o limite escolhido.
- **`ticks de 10`** — as marquinhas da régua estão sendo desenhadas de 10 em 10. Conforme a câmera se afasta, esse número cresce automaticamente (10, 20, 50, 100...) para as marcas não virarem uma mancha sólida.

---

## Perguntas frequentes

**Por que os arcos se cruzam? Isso não é um erro?**
Não. Dois arcos podem se sobrepor visualmente sem que nenhum ponto da régua seja usado duas vezes — um arco grande simplesmente atravessa a região onde arcos menores estão. Veja a explicação em [Por que vira um desenho?](#por-que-vira-um-desenho).

**Por que o desenho para antes de chegar no limite que eu coloquei?**
Porque a sequência só grava um salto se o destino couber dentro do limite. Como os saltos são grandes na parte final, é raro que algum caia exatamente no valor máximo — normalmente ele para um pouco antes, no último salto que ainda cabia. Se ele continuasse, desenharia um arco saindo da régua.

**Todos os números aparecem na régua?**
Não. A régua tem uma marca para cada posição, mas conforme a câmera se afasta, o programa passa a desenhar de 10 em 10, de 100 em 100, e assim por diante — senão as marcas ficariam tão próximas que virariam uma linha contínua e ilegível. O painel informa qual o espaçamento atual.

**A sequência algum dia visita todos os números?**
Ninguém sabe. Essa é uma pergunta em aberto na matemática: suspeita-se que sim, que todo número inteiro positivo acaba sendo visitado em algum momento, mas ninguém conseguiu provar. Já se verificou por computador até casas altíssimas sem encontrar contraexemplo — e ainda assim isso não é uma prova. O número 852.655 foi, por muito tempo, o menor número que não se sabia se aparecia ou não.

**Por que ela é famosa?**
Além da beleza visual, é um exemplo clássico do fenômeno em que uma regra trivial produz complexidade imprevisível. A sequência também tem uma versão sonora conhecida: tocando cada número como uma nota musical, o resultado é um som estranhamente perturbador.

---

## Como funciona por dentro (parte técnica)

Esta seção é para quem quiser mexer no código. Se você só queria entender a matemática, pode parar por aqui.

### Geração da sequência

```javascript
function gerarSequencia(limit) {
    const pares = [];
    const usados = new Set([0]);
    let atual = 0;
    let n = 1;

    while (true) {
        const voltar = atual - n;
        let proximo;

        if (voltar > 0 && !usados.has(voltar)) {
            proximo = voltar;
        } else {
            proximo = atual + n;
        }

        if (proximo > limit) break;

        pares.push([atual, proximo]);
        usados.add(proximo);
        atual = proximo;
        n++;
    }

    return pares;
}
```

Dois pontos que merecem atenção:

**O `Set` de visitados cobre origens e destinos automaticamente.** Só existe um `usados.add(proximo)`, sem um `usados.add(atual)` correspondente — e isso basta. O motivo é que `atual = proximo` na linha seguinte: a origem de cada rodada é o destino da rodada anterior, que já foi inserido. O ponto inicial `0` entra na criação do `Set`. Adicionar `atual` seria redundante.

**O `break` vem antes do `push`.** A verificação de limite é feita sobre o **destino**, não sobre a origem. Testar a origem (`while (atual <= limit)`) permitiria gravar um arco que sai da régua, já que o destino é calculado depois.

### Renderização

O desenho é feito em **Canvas 2D**, não em SVG. Com milhares de arcos, SVG cria milhares de nós no DOM, e qualquer mudança de zoom obriga o navegador a recalcular todos — o que trava a animação em velocidades altas.

Otimizações principais:

- **Duas camadas de canvas.** Uma guarda os arcos já concluídos, outra só o arco em desenho. Quando o zoom está estável, a camada estática não é repintada: os arcos novos são carimbados por cima, e o custo por quadro cai para desenhar um único arco.
- **Agrupamento por cor.** Todos os arcos de cima entram num único caminho e são pintados com uma chamada de `stroke()`; os de baixo, com outra. São duas operações de pintura por quadro, independente de haver 10 ou 10.000 arcos.
- **Descarte fora da tela.** Arcos fora da área visível, ou com raio menor que uma fração de pixel, são pulados sem custo de desenho.
- **Arrays tipados** (`Float64Array`, `Uint8Array`) em vez de array de objetos, evitando pressão sobre o coletor de lixo no laço mais quente.
- **Progresso por ângulo.** O arco parcial é desenhado variando o ângulo final do `arc()`, não com traço tracejado (`strokeDasharray`), que é significativamente mais caro de rasterizar.

### Interpolação do zoom

O zoom não é interpolado linearmente, e sim em **escala logarítmica**:

```javascript
scale = Math.exp(Math.log(scale) + (Math.log(alvoScale) - Math.log(scale)) * k);
```

Zoom é uma grandeza multiplicativa: ir de 1x para 2x é a mesma "distância percebida" que ir de 50x para 100x, embora a diferença absoluta seja de 1 contra 50. Interpolar linearmente produziria um solavanco no início e um arrasto interminável no fim. Em escala logarítmica, a taxa de afastamento é percebida como constante.

### Cálculo da escala

```javascript
function escalaPara(maxX, maxR) {
    const escalaW = (W - PAD * 2) / Math.max(maxX, 1);
    const escalaH = (H / 2 - PAD) / Math.max(maxR, 1);
    const escalaTeto = (W - PAD * 2) / (minVisiveis * SPACING);
    return Math.min(escalaTeto, escalaW, escalaH);
}
```

A escala é a **menor** entre três restrições: o que cabe na largura, o que cabe na metade da altura (os arcos vão para os dois lados da régua, simetricamente), e o teto derivado de "itens sempre visíveis". Cada arco carrega a extensão **acumulada** até ele, então a câmera enquadra tudo o que já foi desenhado, não apenas o arco corrente.

---

## Referências

- **OEIS A005132** — a entrada oficial da sequência na Enciclopédia On-Line de Sequências de Inteiros, com centenas de propriedades e referências.
- **Bernardo Recamán Santos** — matemático colombiano que propôs a sequência.
- A visualização foi popularizada pelo canal **Numberphile**, no vídeo em que Alex Bellos e Neil Sloane apresentam tanto o desenho quanto a versão sonora da sequência.
# Vetorize

O Vetorize é uma aplicação web desenvolvida como trabalho de Álgebra Linear. Com a mesma lista de pontos no plano cartesiano, você pode transformar uma figura, medir áreas de triângulos ou ajustar uma curva para estimar valores. Os cálculos são feitos no navegador e os resultados aparecem em um gráfico interativo.

## Como executar

Use Node.js 24 LTS com npm. Na raiz do projeto, execute:

```bash
npm ci
npm run dev
```

Acesse [http://localhost:3000](http://localhost:3000). Não é necessário configurar banco de dados nem variáveis de ambiente. A compilação precisa de acesso ao Google Fonts para baixar as fontes usadas pelo `next/font`.

Para executar a versão de produção, rode `npm run build` e depois `npm start`. Para verificar o código com ESLint, use `npm run lint`. O projeto não possui suíte de testes automatizados.

## Como usar

Escolha um modo no seletor do painel lateral. Preencha **X** e **Y** e clique em **Adicionar Ponto** para cada par de coordenadas. Para remover pontos, clique em **Selecionar**, marque os itens e clique em **Excluir**. Arraste o gráfico para mover a visualização e use a roda do mouse para ajustar o zoom.

Os três modos compartilham a lista: transformar ou excluir pontos altera também os dados usados no cálculo de áreas e na regressão. O navegador salva os pontos, o modo selecionado e o tipo de regressão em `localStorage`. O histórico de reversão, os nomes das variáveis e o valor usado na estimativa são perdidos ao recarregar a página.

### Transformações

Marque as operações desejadas e clique em **Aplicar**. Quando combinadas, a ordem é **escala → rotação → reflexão**. A escala usa fatores independentes (`Sx` e `Sy`), a rotação recebe um ângulo em graus e a reflexão pode ser feita em relação a X, Y ou à origem.

![Triângulo no plano cartesiano ao lado dos controles de rotação, escala e reflexão](./docs/image_1.png)

As operações usam a mesma **Âncora**. Preencha as duas coordenadas para escolhê-la; se faltar uma delas, a aplicação usa a média das coordenadas dos pontos (centroide). Use `(0, 0)` para girar em torno da origem ou refletir em relação aos eixos do plano. Ao adicionar o terceiro ponto ou os seguintes neste modo, a lista é reordenada pelo ângulo em torno do centroide.

**Reverter** aplica a inversa da última operação aos pontos atuais, uma operação por clique. Cadastros e exclusões não fazem parte desse histórico. Para poder reverter uma escala, use fatores diferentes de zero: o formulário aceita zero, mas a matriz resultante não tem inversa.

### Área do Triângulo

Cada grupo de três pontos consecutivos na lista forma um triângulo. Um ou dois pontos restantes aparecem no gráfico e só contam para a área quando o trio é completado. Neste modo, um vértice pode ser reutilizado em outro trio; nos demais modos, o cadastro rejeita pares de coordenadas já presentes na lista.

![Triângulos de áreas 24 e 17,5 u² somam 41,5 u²; o ponto isolado fica fora da soma](./docs/image_2.png)

O gráfico indica a área de cada triângulo, e o painel mostra a soma em unidades quadradas (u²). A área é metade do valor absoluto do determinante da matriz cujas linhas são `[x, y, 1]` para os três vértices. Se o algoritmo detectar interseção entre triângulos, ele reúne os vértices e refaz a triangulação; o total corresponde aos triângulos exibidos.

### Regressão

Selecione um modelo para ver a curva e sua equação. O ajuste é recalculado ao mudar o modelo ou a lista de pontos.

![Curva de regressão exponencial com a estimativa de y = 4,99 destacada para x = 3](./docs/image_3.png)

| Modelo | Equação | Condição para o ajuste |
| --- | --- | --- |
| Linear | `y = ax + b` | Pelo menos dois valores distintos de `x`. |
| Quadrático | `y = ax² + bx + c` | Pelo menos três valores distintos de `x`. |
| Exponencial | `y = a·e^(bx)` | Pelo menos dois valores distintos de `x` e todos os valores de `y` positivos, pois o ajuste usa `ln(y)`. |

Digite um valor de `x` em **Ponto Estimado** para ver a estimativa de `y` no painel e o ponto correspondente no gráfico. Para personalizar os rótulos dos eixos e da equação, preencha os nomes das variáveis dependente e independente e clique em **Aplicar**.

## Exemplo com os três modos

Comece com a lista vazia e cadastre `(0, 1)`, `(1, 2)` e `(2, 5)`. Sem precisar redigitar os pontos:

1. Em **Área do Triângulo**, confira a área total de **1 u²**.
2. Em **Regressão**, escolha **Regressão Quadrática**. A curva é `y = x² + 1`; para `x = 3`, a estimativa é **10**.
3. Em **Transformações**, marque **Rotação**, informe `90` graus, use a âncora `(0, 0)` e clique em **Aplicar**. Os pontos passam a `(-1, 0)`, `(-2, 1)` e `(-5, 2)`. Clique em **Reverter** para voltar às coordenadas iniciais.

## Organização do projeto

A interface usa Next.js 16 (App Router), React 19, TypeScript e Tailwind CSS 4. Os gráficos usam Plotly.js via `react-plotly.js`, carregado apenas no navegador.

| Caminho | Responsabilidade |
| --- | --- |
| [`src/app/`](src/app/) | Layout, provedores de contexto, página principal e estilos globais. |
| [`src/components/`](src/components/) | Painel lateral, formulários, lista de pontos e resumo das áreas. |
| [`src/components/charts/`](src/components/charts/) e [`src/config/plot.ts`](src/config/plot.ts) | Gráfico de cada modo e configuração compartilhada dos eixos, marcadores e navegação. |
| [`src/context/`](src/context/) | `ModeContext` seleciona o painel e o gráfico; `PointsContext` mantém os pontos e o histórico; `RegressionContext` gerencia o modelo, seus coeficientes e a estimativa. |
| [`src/hooks/useTransformations.tsx`](src/hooks/useTransformations.tsx) | Aplicação e reversão das transformações em torno da âncora. |
| [`src/utils/`](src/utils/) e [`src/types/`](src/types/) | Operações matriciais, triangulação, regressão, validações e tipos compartilhados. |

Consulte também as [convenções de nomes do projeto](docs/naming-conventions.md).

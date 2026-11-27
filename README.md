# Dark Flow

Extensão de navegador (Chrome, Manifest V3) que automatiza o envio de vários prompts para o **Google Flow**, um por um, sem você precisar digitar e clicar manualmente a cada imagem.

Desenvolvido por **[Mawtech](https://www.mawtech.com.br)**.

<p align="center">
  <img src="docs/screenshots/1-idle.webp" width="360" alt="Popup do Dark Flow com a lista de prompts">
  <img src="docs/screenshots/2-rodando.webp" width="360" alt="Lote em andamento com barra de progresso e console de logs">
</p>
<p align="center"><sub>À esquerda, a lista de prompts pronta para começar. À direita, um lote em andamento: progresso, controles de pausa e o console de logs.</sub></p>

---

## Como funciona, em uma frase

Você cola a lista de prompts na extensão, ela digita e envia cada um dentro do Flow, espera a imagem terminar de gerar, baixa já numerada na ordem certa, e passa para a próxima — sozinha.

---

## Antes de começar

A extensão só cuida de **enviar os prompts**. Tudo o que muda o resultado da geração — modelo, proporção da imagem, personagens fixos, estilo — você configura **dentro do próprio Google Flow**, antes de iniciar o lote.

> Abra o projeto no Flow, deixe todas as configurações do jeito que você quer para as imagens, e só depois cole os prompts na extensão. Essas configurações valem para o lote inteiro — a extensão não altera nada disso.

---

## Como usar

### 1. Prepare seus prompts

Junte todos os prompts que você quer gerar, um por linha:

```
Um gato astronauta flutuando no espaço, estilo cinematográfico
Um castelo futurista no meio do deserto ao pôr do sol
Uma floresta enevoada com raios de luz atravessando as árvores
```

Cada linha vira uma imagem. Não precisa numerar nem editar nada — a extensão numera por você.

### 2. Configure o projeto no Google Flow

Acesse [flow.google](https://flow.google) (ou a ferramenta correspondente do Labs), entre no projeto e ajuste tudo que influencia a geração — modelo, formato, personagens, estilo. É essa configuração que vale para todas as imagens do lote.

### 3. Abra a extensão e cole os prompts

Clique no ícone do Dark Flow na barra do Chrome e cole a lista no campo **Prompts**.

### 4. Defina o intervalo entre as imagens

No campo **Delay**, escolha quantos segundos esperar entre um envio e outro (mínimo de 10s). Isso dá tempo do Flow processar antes do próximo prompt ser enviado.

### 5. Clique em "Iniciar Lote"

A partir daqui, a extensão assume: digita o prompt, clica em gerar, espera a imagem ficar pronta, baixa ela já numerada e segue para a próxima — até a fila acabar.

Uma barra azul vai aparecer no topo da aba avisando que a extensão **"está depurando este navegador"**. Isso é esperado: é assim que o Dark Flow consegue digitar e clicar de um jeito que o Flow reconhece como ação real. A barra some sozinha quando o lote termina, é pausado ou cancelado.

### 6. Acompanhe pelo console de logs

A popup mostra em tempo real qual prompt está sendo processado, quando uma imagem é salva e qualquer aviso que precise da sua atenção.

### 7. Controle o lote quando quiser

| Botão | O que faz |
|---|---|
| **Pausar Lote** | Para no prompt atual, sem perder o progresso. |
| **Retomar Lote** | Continua de onde parou. |
| **Limpar** | Reseta prompts, progresso e log — comece do zero. |

---

---

> 🔒 **O código-fonte deste projeto é privado.** Este repositório é uma vitrine pública com a descrição e as telas do produto.
>
> Feito por **[Mateus Westin](https://github.com/MateusWestin)** · [Maw Tech](https://www.mawtech.com.br) · [mateuswestin.com](https://mateuswestin.com/)

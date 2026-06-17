# Classificação de Imagens com GPT-4o-mini via API da OpenAI

Este repositório apresenta um tutorial prático de como utilizar a API da OpenAI para realizar classificação de imagens por meio de um modelo de linguagem multimodal, o GPT-4o-mini. O exemplo de aplicação utilizado é a classificação de memes, desenvolvida no contexto de uma iniciação científica na área de visão computacional.

O notebook foi desenvolvido para ser executado no Google Colab, integrando o Google Drive como fonte de dados e os Secrets do Colab para armazenamento seguro da chave de API.

---

## Contexto

A classificação automática de memes é uma tarefa desafiadora dentro do campo de visão computacional e processamento de linguagem natural. Conforme descrito por Kiela et al. (2020), memes de internet são frequentemente multimodais, combinando imagem e texto de forma que um altera o significado do outro. Compreender um meme exige raciocínio simultâneo sobre ambas as modalidades, além de conhecimento cultural e contextual.

Modelos de linguagem de grande escala com capacidade de visão (MLLMs) representam uma abordagem promissora para esse tipo de tarefa, dispensando a necessidade de treinamento supervisionado extenso ao permitir a definição do comportamento do modelo via engenharia de prompt.

---

## O que este notebook faz

- Conecta-se à API da OpenAI utilizando a Responses API
- Carrega um conjunto de dados de imagens armazenado no Google Drive
- Classifica cada imagem como "MEME" ou "NOT MEME" por meio de um prompt estruturado em cadeia de raciocínio (chain-of-thought)
- Lida automaticamente com o limite de requisições da API (rate limiting) via estratégia de retry com espera
- Gera uma matriz de confusão e um relatório de classificação com as métricas de desempenho do modelo

---

## Pré-requisitos

- Conta no Google com acesso ao Google Colab
- Chave de API da OpenAI (obtenha em https://platform.openai.com/)
- Conjunto de dados de imagens organizado no Google Drive no seguinte formato:

```
pasta_do_dataset/
    0/          # imagens da classe negativa (ex: não memes)
    1/          # imagens da classe positiva (ex: memes)
```

---

## Configuração

**1. Armazene sua chave de API com segurança**

No Google Colab, acesse o painel de Secrets (ícone de chave na barra lateral) e adicione um novo secret com o nome `OPENAI_API_KEY` e o valor da sua chave. O notebook a recupera automaticamente via `userdata.get('OPENAI_API_KEY')`, sem que ela apareça em nenhum momento no código.

**2. Ajuste o caminho do dataset**

Na célula de definição do prompt e dos dados, altere a variável `base_path` para apontar para a pasta correta no seu Drive:

```python
base_path = "/content/drive/MyDrive/seu_dataset/"
```

**3. Execute as células em ordem**

O notebook foi estruturado de forma sequencial. Recomenda-se executar célula por célula na primeira vez para acompanhar cada etapa.

---

## Bibliotecas utilizadas

| Biblioteca | Finalidade |
|---|---|
| `openai` | Acesso à API da OpenAI |
| `datasets` | Carregamento e manipulação do dataset |
| `scikit-learn` | Métricas de avaliação |
| `matplotlib` / `seaborn` | Visualização da matriz de confusão |
| `tqdm` | Barra de progresso durante a inferência |
| `Pillow` | Manipulação e conversão de imagens |

Para instalar as dependências necessárias que não estão presentes por padrão no Colab:

```bash
pip install openai datasets tqdm
```

---

## Observações importantes

**Rate limiting:** A API da OpenAI impõe limites de requisições por minuto. O notebook lida com isso automaticamente, pausando por 15 segundos e realizando até 5 tentativas antes de abandonar uma amostra. Para conjuntos de dados extensos, esse comportamento aumenta o tempo total de inferência.

**Reprodutibilidade:** O embaralhamento do dataset utiliza `seed=42`, garantindo que a ordem das amostras seja a mesma em execuções diferentes.

**Determinismo:** A chamada à API utiliza `temperature=0.0`, o que torna as respostas do modelo determinísticas para um mesmo prompt e imagem.

---

## Referência

Kiela, D., Firooz, H., Mohan, A., Goswami, V., Singh, A., Ringshia, P., & Testuggine, D. (2020). *The Hateful Memes Challenge: Detecting Hate Speech in Multimodal Memes*. Advances in Neural Information Processing Systems (NeurIPS), 33.

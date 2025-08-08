# ENGENHORCA

## EMBEDDING: 
Um embedding é basicamente uma representação matemática de um texto, imagem ou outro dado, feita de forma que o significado (semântico) do conteúdo seja preservado — mas transformado em números que o computador consegue comparar e processar rapidamente.

## Pensa assim:

Palavras e frases não têm “número” naturalmente.

Para a IA conseguir buscar, comparar e encontrar conteúdo parecido, ela precisa converter isso para um formato matemático — um vetor.

Esse vetor é um embedding: uma lista de números (geralmente entre -1 e 1) que captura o “sentido” do conteúdo.

## 🛠 Como funciona
Você dá um texto, por exemplo:

```bash
"ventilação natural"
```

O modelo de embeddings (como all-MiniLM-L6-v2 que você está usando) processa esse texto e devolve algo assim:

```bash
[0.12, -0.53, 0.87, ..., -0.05]  # Pode ter 384, 768 ou até milhares de dimensões
```
Textos com significado parecido terão vetores próximos no espaço matemático.

"ventilação natural" e "entrada de ar" → vetores próximos

"ventilação natural" e "compressor scroll" → vetores distantes



## 🔍 Por que é útil no seu chatbot HVAC
* Quando o usuário faz uma pergunta, você gera um embedding dessa pergunta.

* Busca no seu banco vetorial (Chroma) os chunks cujo embedding é mais próximo.

* Isso traz só o conteúdo semântico relevante para responder, mesmo que as palavras não sejam exatamente iguais.

## 📌 Resumindo
* O que é: vetor numérico que representa o significado de um conteúdo.

* Pra que serve: comparar e buscar por similaridade sem depender só de palavras exatas.

* Por que importa pra você: é a base do RAG — sem embeddings, seu chatbot não saberia quais partes do PDF buscar.

---
# 🚀 Explorando o Azure Language Studio  

## 📘 Sobre este repositório  
Este repositório serve como **guia prático** para meu laboratório da DIO com o **Azure Language Studio**, reunindo minhas anotações, prints de tela e testes realizados.  
O objetivo é **documentar passo a passo** a exploração da plataforma, facilitando futuros estudos e compartilhando conhecimento.  

---

## 🧠 O que é o Azure Language?  
O **Azure AI Language** é um serviço baseado em nuvem que fornece **recursos de NLP (Processamento de Linguagem Natural)** para entender, analisar e interagir com texto em linguagem natural.  

Ele pode ser acessado via:  
- 🌐 **Language Studio** (interface web interativa)  
- 📡 **APIs REST**  
- 📦 **Bibliotecas de clientes (SDKs)**  

---

## ✨ Funcionalidades do Azure Language  
Algumas das principais capacidades incluem:  

- 🔊 Conversão de **texto em fala** e **fala em texto**  
- 😊 **Análise de sentimentos** em textos  
- 📝 Extração de **palavras-chave**  
- 🔒 Detecção de **informações pessoais ou de saúde**  
- 💬 **Análise de conversas** para bots e assistentes  
- 📊 **Mineração de opiniões** em avaliações e feedbacks  

👉 Mais detalhes na [documentação oficial](https://language.cognitive.azure.com/home).  

---

## 🛠️ Criando um recurso no Azure  
Antes de explorar o **Language Studio**, é necessário criar um recurso na conta do Azure.  

Na tela inicial do portal:  
1. Clique em **Criar um recurso**  
2. Procure por:  
   - 🔹 **Azure AI Foundry** → usado para **experimentar serviços de IA em geral**  
   - 🔹 **Serviço de Idiomas (Language Service)** → focado em **recursos específicos de NLP**  

📌 Ambos permitem trabalhar com NLP, mas o **AI Foundry** é mais amplo, servindo como laboratório central de IA. Já o **Language Service** é específico para o estudo e deploy de modelos de linguagem.  

---
## 📷 Tela inicial do Azure
![HomePage do Azure](./images/telaInicial_Azure.png)  
*Figura 1: Tela Home do Azure*  

---

## 📷 Explorando o Azure AI Foundry  

### 🔹 Criando um recurso  
📌 Exemplo da tela ao criar um recurso:  

![Tela de criação de recursos de IA do Azure](./images/criarRecurso.png)  
*Figura 2: Criando recurso no Azure*  

---

### 🔹 Acessando o portal do AI Foundry  
📌 Depois que o recurso for criado, clique em **Ir para o portal do Azure AI Foundry**.  
No portal, no menu lateral, selecione **Ambiente de Demonstração**.  

➡️ Lá você encontrará uma **biblioteca de funcionalidades pré-configuradas** para explorar diferentes recursos de IA.  

---

### 🔹 Testando funcionalidades  

#### 🗣️ Transcrição em tempo real  
![Foundry - Transcrição em tempo real](./images/fourdry_teste.png)  
*Figura 3: Teste de transcrição em tempo real da fala*  

Neste exemplo, utilizei o recurso de **transcrição de fala em tempo real**.  
- Tudo que eu falava era automaticamente transcrito para texto  
- O sistema aplicava corretamente **pontuações e separação de frases**  

---

#### 🌍 Tradução de voz em tempo real  
![Foundry - Tradução de voz em tempo real](./images/fourdryTesteTradutor.png)  
*Figura 4: Teste de tradução de voz em tempo real para o Russo*  

Aqui testei o **tradutor de voz em tempo real**:  
- Eu falava em **Português**  
- O sistema transcrevia e traduzia automaticamente para **Russo**  

Esse recurso pode ser usado em **conferências, reuniões internacionais ou assistentes multilíngues**.  

---

✅ Esses exemplos demonstram como o **Azure AI Foundry** facilita a exploração de recursos de IA sem necessidade de código inicial, permitindo testar rapidamente as funcionalidades antes de integrar em aplicações reais. 

---

## 📷 Explorando o Azure Language Studio  

![Tela inicial do Language Studio](./images/languageStudio.png)  
*Figura 5: Tela do Language Studio*  

O **Azure Language Studio** reúne diversas funcionalidades de NLP (Processamento de Linguagem Natural) que podem ser testadas diretamente pelo navegador.  
Alguns exemplos são:  
- 📄 **Extrair informações** (entidades, nomes, datas, locais, etc.)  
- 🏷️ **Classificar texto** em categorias definidas ou por modelos pré-treinados  
- ✍️ **Resumir texto** automaticamente  
- 🌍 **Traduzir texto** em tempo real  
- 🤖 **Entender perguntas e conversas** (QnA e Language Understanding)  

---

### 🔹 Testando funcionalidades  

#### 📄 Extração de informações  

![Tela Extrair informações do Language Studio](./images/languageStudioExtrairInfo.png)  
*Figura 6: Exemplo de extração de informações*  

Essa funcionalidade identifica **entidades nomeadas** (pessoas, locais, organizações, datas, valores, etc.) dentro de um texto.  

Exemplo de teste:  
**Entrada**  
Maria viajou para São Paulo no dia 15 de agosto de 2023 para participar da conferência de Inteligência Artificial organizada pela Microsoft.

**Saída:**
![Tela Extrair nomes das entidade do Language Studio](./images/testeClassificarTexto.png)  
*Figura 7: Exemplo de classificação de nomes das entidades*  


#### 🏷️ Classificação de texto  

![Tela Classificar texto do Language Studio](./images/languageStudioClassificarTexto.png)  
*Figura 7: Exemplo de classificação de texto*  

Essa funcionalidade permite **categorizar textos automaticamente** em tópicos definidos.  
Pode ser usada para separar conteúdos em "Esportes", "Notícias", "Tecnologia", "Política", etc.  

Exemplo de teste:  
**Entrada**  
Eu estou muito animado no aprendizado de ciência da computação e no desenvolvimento de novos sistemas e tecnologias. Esta área é muito boa e tem grandes chances de crescimento, espero conseguir evoluir cada vez mais. Pretendo aprender e trabalhar no desenvolvimento de sistemas e de análise de dados.

**Saída:**
![Tela de Análise de sentimentos e opniões](./images/analiseSentimentos.png)

---


## ✅ Conclusão  

Este foi um resumo do meu **laboratório e testes no Azure**.  
Futuramente, pretendo integrar algumas dessas funcionalidades em sistemas reais, utilizando **.NET, TypeScript** e outras tecnologias para conectar os serviços de IA diretamente ao meu código.  

Espero que este guia sirva de ajuda e referência para quem deseja explorar o **Azure Language Studio** e o **Azure AI Foundry**! 🚀  
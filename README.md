## ⏰ Projeto Relógio Web com Alarme

Este projeto consiste em um relógio digital web interativo, desenvolvido com HTML, CSS e JavaScript, que exibe a hora atual em tempo real e permite ao usuário definir alarmes, acompanhar uma contagem regressiva e executar uma ação quando o alarme dispara.

## 🎯 Objetivo do Projeto

Exibir horas, minutos e segundos em tempo real
Permitir definir e cancelar alarmes
Mostrar contagem regressiva até o horário do alarme
Tocar um som quando o alarme dispara
Exibir um alerta visual com opção de abrir um vídeo no YouTube
Reagendar automaticamente o alarme para o próximo dia

## 🗂 Estrutura do Projeto


├── index.html      # Estrutura da página

├── style.css       # Estilos visuais do relógio e alarme

├── script.js       # Lógica do relógio e do alarme

├── alarme.mp3      # Som do alarme (necessário para 

funcionamento)

└── README.md       # Documentação do projeto

## 🧩 Tecnologias Utilizadas
* HTML5 – Estrutura da interface

* CSS3 – Estilização e animações

* JavaScript (Vanilla) – Lógica de tempo, alarme e interações

* Áudio HTML  – Reprodução do som do alarme

## 🖥️ Funcionamento do Projeto
### 1️⃣ Relógio em Tempo Real

O relógio é atualizado a cada segundo utilizando setInterval, exibindo:

* Horas

* Minutos

* Segundos

Os valores são formatados para sempre conter dois dígitos (ex: 09:05:03).

### 2️⃣ Definição do Alarme

O usuário pode:

* Escolher um horário no campo <input type="time">

* Clicar em Definir Alarme

* Visualizar uma mensagem confirmando o horário definido

* Acompanhar a contagem regressiva até o disparo

### 3️⃣ Contagem Regressiva

* Enquanto o alarme estiver ativo, o sistema:

* Calcula a diferença entre o horário atual e o horário do alarme

* Exibe quanto tempo falta em horas, minutos e segundos

Exemplo:

⏳ Falta: 1h 12m 05s

### 4️⃣ Disparo do Alarme

* Quando o horário atual coincide com o horário definido:

* Um som (alarme.mp3) é reproduzido

* Um container visual é exibido na tela

* O usuário recebe uma mensagem de alerta

### 5️⃣ Ação ao Disparar

Ao clicar no botão Abrir Vídeo:

* Um vídeo do YouTube é aberto em nova aba

* O alarme é automaticamente reagendado para o próximo dia

* O som do alarme é interrompido

6️⃣ Cancelar Alarme

O botão Cancelar Alarme:

* Desativa o alarme

* Limpa mensagens e contagem regressiva

* Fecha qualquer alerta visual ativo

## 🎨 Estilização (CSS)
* Layout centralizado vertical e horizontalmente

* Fundo com gradiente escuro

* Relógio com cartões individuais para horas, minutos e segundos

* Animação suave ao exibir e ocultar o alerta do alarme

* Botões com efeito de hover

### ▶️ Como Executar o Projeto

* Baixe ou clone este repositório

* Certifique-se de que o arquivo alarme.mp3 esteja na pasta raiz

* Abra o arquivo index.html em qualquer navegador moderno

* Defina um horário de alarme e acompanhe o funcionamento

## 📌 Observações Importantes
>**Alguns navegadores exigem interação do usuário para permitir reprodução de áudio.**

O projeto não depende de bibliotecas externas.

Ideal para estudos de:

* Manipulação do DOM
* Trabalhar com datas e horas em JavaScript
* Eventos e interações com o usuário

## 📚 Possíveis Melhorias Futuras
* Permitir múltiplos alarmes

* Salvar alarmes no localStorage

* Criar opção para escolher o som do alarme

* Tornar o layout totalmente responsivo para mobile

* Adicionar modo claro/escuro

## 👨‍💻 Autor

>### Projeto desenvolvido para fins educacionais, ideal para aprendizado de JavaScript básico e intermediário, manipulação do tempo e construção de interfaces web interativas.

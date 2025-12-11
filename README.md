# 🎨 Fundo Mágico

![Fundo Mágico](https://img.shields.io/badge/Projeto-Fundo%20Mágico-blueviolet)
![Tecnologia](https://img.shields.io/badge/Tecnologia-IA%20Generativa-brightgreen)

## 📖 Sobre o Projeto

**Fundo Mágico** é uma aplicação web que utiliza o poder da Inteligência Artificial para criar fundos (backgrounds) animados e estilizados com HTML e CSS. O usuário simplesmente descreve o fundo que imagina em uma caixa de texto, e a aplicação gera o código correspondente e uma pré-visualização em tempo real.

O objetivo é facilitar a criação de designs de fundo atraentes para páginas da web, permitindo que desenvolvedores e designers experimentem e implementem ideias criativas de forma rápida e intuitiva.

## ✨ Funcionalidades

- **Geração via IA:** Descreva um conceito, cores ou tipo de animação e a IA criará o código para você.
- **Pré-visualização Instantânea:** Veja o resultado do fundo gerado diretamente na página.
- **Código Acessível:** Obtenha os snippets de código HTML e CSS separadamente, prontos para serem copiados e colados em seus projetos.

## 🛠️ Como Funciona

O projeto é composto por duas partes principais:

1.  **Frontend:** Uma página HTML (`index.html`) com CSS e JavaScript que fornece a interface para o usuário. Ele captura a descrição do usuário e a envia para o backend.
2.  **Backend (n8n Workflow):** Um fluxo de trabalho construído na plataforma n8n que recebe a descrição do frontend. Este fluxo utiliza o **Google Gemini** para interpretar o pedido e gerar o código HTML e CSS. O resultado é então limpo e enviado de volta para a página, que o exibe para o usuário.

---

*Projeto criado para demonstrar a integração de IAs generativas em aplicações web práticas.*
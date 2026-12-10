Aqui está um **README profissional** completo para o seu repositório no GitHub. Ele foi escrito em Markdown (que o GitHub lê e transforma em uma página bonita), com badges, tabela de funcionalidades, instruções de uso e espaço para as suas anotações.

Você pode copiar o texto abaixo e colar em um arquivo chamado `README.md` na raiz do seu repositório.

---

# 📝 Prof Qr Code 🎯

**Gestão e Correção Inteligente de Avaliações com Leitura Óptica (OMR) por Câmera.**

O **Prof Qr Code** é uma aplicação web *client-side* (roda 100% no navegador, sem servidor) desenvolvida para facilitar a vida de professores. Ele permite gerar folhas de resposta em A4 com QR Code, imprimir gabaritos, ler as marcações usando a câmera do celular e gerar relatórios analíticos de desempenho da turma.

🌐 **Acesse o App:** [https://eduardooliveira-boss.github.io/prof-qr-code/](https://eduardooliveira-boss.github.io/prof-qr-code/)

---

## 🚀 Funcionalidades

*   **Autenticação Local:** Cadastro de professor, login e recuperação de senha (armazenamento seguro no `localStorage` via PBKDF2).
*   **Criação de Gabarito (M3):** Cadastro de provas de múltipla escolha (até 50 questões e 5 alternativas), definição de pesos por questão e pré-visualização em tempo real.
*   **Impressão Otimizada (M4):** Geração de folhas A4 retrato com QR Code único por aluno e marcadores de calibração (âncoras) para leitura precisa. Otimização automática de quantos gabaritos cabem em uma folha.
*   **Importação/Exportação (M4):** Gestão de alunos via arquivo CSV e exportação da lista de presença.
*   **Leitura OMR por Câmera (M5):** Visão computacional via `jsQR` (QR Code) e algoritmo de detecção de manchas (Blobs) para ler as bolinhas preenchidas.
*   **Revisão Assistida (M5):** Painel para conferir e corrigir manualmente as respostas lidas antes de salvar a nota.
*   **Relatórios & Analytics (M6):** Gráficos de acertos por questão, identificação de distratores (erros mais comuns) e exportação de relatórios em PDF e CSV.

---

## 🛠️ Tecnologias Utilizadas

Este projeto foi construído para ser leve e não depender de instalação (sem `npm install`).

*   **Frontend:** HTML5, CSS3, JavaScript (Vanilla / ES6).
*   **Estilização:** [Tailwind CSS](https://tailwindcss.com/) (via CDN).
*   **Ícones:** [Lucide Icons](https://lucide.dev/).
*   **Leitura de QR Code:** [jsQR](https://github.com/cozmo/jsQR).
*   **Geração de QR Code:** [QRCode.js](https://github.com/davidshimjs/qrcodejs).
*   **Geração de PDF:** [jsPDF](https://github.com/parallax/jsPDF).

---

## 📱 Como Usar

Como a aplicação utiliza a câmera do dispositivo (`getUserMedia`), ela **exige HTTPS** para funcionar no celular.

1. Abra o link do projeto no seu celular ou computador.
2. Faça login com uma conta de teste ou crie uma nova conta.
3. **Crie a avaliação:** Defina as questões e o gabarito oficial no Módulo 3.
4. **Prepare a turma:** Importe o CSV ou adicione os alunos no Módulo 4.
5. **Imprima:** Gere o PDF ou mande imprimir. *Atenção: imprima em tamanho A4 real (100% de escala) para que os marcadores de canto funcionem.*
6. **Corrija:** Vá no Módulo 5, ative a câmera, enquadre a folha inteira e clique em "Capturar & Ler".

---

## ⚠️ Limitações Conhecidas (Protótipo)

*   **Client-Side Only:** Os dados (provas, notas e usuários) ficam salvos apenas no seu navegador (`localStorage`). Se você limpar o cache ou trocar de celular, os dados não sincronizam.
*   **Câmera no Celular:** Se o app estiver embutido (iframe) em outro site, navegadores móveis (Safari/Chrome) podem bloquear a câmera. Use sempre a opção **"Abrir em Nova Aba"** disponível no Módulo 5.
*   **Segurança:** As senhas são hasheadas no navegador (PBKDF2), mas por ser um protótipo sem backend (servidor), não é recomendado usar senhas reais de e-mail.

---

## 👨‍🏫 Autor

**Professor Eduardo Oliveira**
*Elaborado para fins pedagógicos e em constante fase de testes.*

---

## 📝 Notas de Versão (Changelog)

*   **v2.3.0** - Implementação de marcadores (âncoras) pretos na folha gerada e motor de leitura por busca de manchas (Blobs).
*   **v2.2.0** - Melhoria na responsividade mobile, aviso de iframe e abertura em nova aba.
*   **v2.1.0** - Implementação do sistema de login real e cadastro de professores.
*   **v2.0.0** - Refatoração geral e implementação do primeiro leitor de bolinhas.

---
*Se este projeto te ajudou de alguma forma, deixe uma ⭐ no repositório!*

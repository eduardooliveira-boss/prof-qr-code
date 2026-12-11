# 🎓 Prof Qr Code (v2.4.0)

**Gestão e Correção Inteligente de Avaliações com Leitura Óptica (OMR)**

O **Prof Qr Code** é uma aplicação web (PWA) projetada para facilitar a vida de professores. Ele permite gerar folhas de resposta em A4 com QR Code único, realizar a leitura óptica das respostas usando a câmera do celular (via Visão Computacional) e gerar relatórios detalhados de desempenho da turma.

## 🚀 Acesse o Aplicativo
O aplicativo está publicado e pode ser acessado diretamente pelo navegador (celular ou computador):
👉 **[Clique aqui para acessar o Prof Qr Code](https://eduardooliveira-boss.github.io/prof-qr-code/)**

---

## ✨ Funcionalidades Principais

### 🛡️ 1. Autenticação e Segurança
* **Cadastro e Login:** Área exclusiva para o professor com senha protegida (criptografia client-side via PBKDF2).
* **Multi-usuário:** Os dados de cada professor são isolados no dispositivo.
* **Recuperação de Senha:** Sistema de redefinição via token (modo demonstração).
* **Perfil do Docente:** Gerenciamento de dados cadastrais e preferências de contato.

### 📝 2. Criação e Configuração (Módulos 2 e 3)
* Cadastro de avaliações (Escola, Disciplina, Turma, Data).
* Configuração flexível de questões (de 5 a 50) e alternativas (de 2 a 5).
* Definição de Gabarito Oficial com pesos personalizados por questão.
* Pré-visualização da folha em tempo real.

### 🖨️ 3. Preparação e Impressão (Módulo 4)
* Importação de lista de alunos via arquivo `.CSV`.
* Geração de folhas de resposta otimizadas para **A4 Retrato** (até 4 alunos por folha para economizar papel).
* Impressão de Lista de Presença.
* **QR Code Único:** Cada folha recebe um código exclusivo para identificar o aluno automaticamente.
* **Marcadores OMR:** A folha possui 4 âncoras geométricas pretas nos cantos para calibração da câmera.

### 📷 4. Leitura OMR com Visão Computacional (Módulo 5)
* Escaneamento real utilizando a biblioteca **OpenCV.js** (WebAssembly).
* Captura pela câmera traseira (ambiente) do celular ou upload de foto da galeria.
* Leitura de QR Code integrada (`jsQR`).
* Detecção de contornos geométricos e densidade de preenchimento das bolinhas.
* **Feedback Visual:** Desenho de alvos coloridos na tela sobre as bolinhas detectadas.
* Revisão assistida: O professor pode conferir e ajustar a nota antes de salvar.

### 📊 5. Relatórios e Analytics (Módulo 6)
* Tabela de resultados com escala de cores (Vermelho, Amarelo, Verde).
* **Analytics por Questão:** Taxa de acerto, erros e identificação do "distrator" (a alternativa errada mais escolhida).
* Exportação de relatórios em **.CSV** e **.PDF**.
* Impressão nativa formatada em A4.

---

## 🛠️ Tecnologias Utilizadas
Este projeto foi construído como um *Single Page Application (SPA)*, sem a necessidade de um backend próprio, garantindo total privacidade aos dados.
* **Frontend:** HTML5, CSS3, JavaScript (Vanilla ES6) e Tailwind CSS.
* **Visão Computacional:** OpenCV.js e jsQR.
* **Geração de Documentos:** jsPDF e QRCode.js.
* **Ícones:** Lucide Icons.
* **Áudio:** Música ambiente na tela inicial (Opcional).

---

## 📱 Como usar no Celular (Dica de Ouro)
1. **Câmera no Celular:** Para usar a leitura óptica, o celular **exige uma conexão segura (HTTPS)**. O GitHub Pages já fornece isso automaticamente.
2. **Uso em Iframe:** Se você for incorporar este app em outro site (ex: no portal da escola), o `<iframe>` precisa da permissão `allow="camera"`. Recomendamos sempre usar o botão "Abrir em nova aba" caso a câmera seja bloqueada pelo navegador.
3. **Ao fotografar a folha:** Posicione a folha em uma superfície plana, com boa iluminação e certifique-se de que os **4 quadrados pretos** (cantos) estejam bem visíveis na tela do celular.

---

## 🧑‍💻 Desenvolvimento Local
Se você deseja clonar o projeto e rodar na sua máquina:
1. Faça o clone do repositório:
   `git clone https://github.com/seu-usuario/prof-qr-code.git`
2. Como o app usa recursos de câmera, abra a pasta em um servidor local (ex: `python -m http.server` ou a extensão *Live Server* do VS Code).
3. Acesse `http://localhost:8000` ou `http://127.0.0.1:5500`.

---

## 🗺️ Próximos Passos (Roadmap)
- [ ] Calibração fina do algoritmo OMR para diferentes tipos de iluminação.
- [ ] Migração da autenticação e banco de dados local para **Supabase** (sincronização entre múltiplos dispositivos).
- [ ] Melhoria no parser de CSV (suporte a nomes com vírgulas).
- [ ] Geração de gráficos de evolução individual do aluno.

---

## 👨‍🏫 Autor
**Professor Eduardo Oliveira**
*Projeto em fase de testes e desenvolvimento contínuo.*
Elaborado para facilitar a rotina docente e aplicar tecnologia na avaliação educacional.

---
*Documentação atualizada em Dezembro de 2026.*
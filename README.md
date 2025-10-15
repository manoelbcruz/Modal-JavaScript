# Projeto de Janela Modal

Este projeto foi desenvolvido como um exercício prático para aprender a criar e gerenciar janelas modais (pop-ups) utilizando HTML, CSS e JavaScript puro. O objetivo era entender como manipular elementos do DOM para controlar a visibilidade de componentes e interagir com eventos do usuário.

![Demonstração do Modal](httpsaqui_voce_coloca_o_link_do_seu_gif.gif)

## ✨ Funcionalidades

-   **Abertura do modal:** O modal pode ser acionado ao clicar em um dos vários botões de gatilho.
-   **Fundo com Overlay:** Ao abrir o modal, um fundo escurecido (overlay) é aplicado à página, focando a atenção do usuário no conteúdo do pop-up.
-   **Múltiplas formas de fechar o modal:** Para uma melhor experiência do usuário, o modal pode ser fechado de três maneiras diferentes:
    1.  Clicando no botão 'X'.
    2.  Clicando na área do overlay (fora da janela do modal).
    3.  Pressionando a tecla "Escape" (Esc) no teclado.

## 🛠️ Tecnologias Utilizadas

-   **HTML5:** Para a estrutura básica dos botões, do modal e do overlay.
-   **CSS3:** Para a estilização, posicionamento, animações de transição e o efeito de fundo escurecido.
-   **JavaScript:** Para toda a lógica de manipulação de eventos e controle de visibilidade dos elementos.

## 🧠 Aprendizados

Este projeto foi fundamental para solidificar vários conceitos importantes de JavaScript e desenvolvimento front-end:

-   **Manipulação do DOM:** Seleção de múltiplos elementos (`querySelectorAll`) e de elementos únicos (`querySelector`) para adicionar funcionalidades.
-   **Manipulação de Classes CSS:** A principal técnica utilizada foi a adição e remoção de classes (`classList.add()`, `classList.remove()`) para controlar o estado visível/oculto do modal e do overlay. Esta é uma prática mais limpa e eficiente do que manipular estilos diretamente via JS.
-   **Event Listeners:** Utilização de `addEventListener` para escutar por eventos de `click` (nos botões, no 'X' e no overlay) e eventos de teclado como `keydown` (para a tecla 'Esc').
-   **Lógica com Funções:** Criação de funções reutilizáveis, como `openModal()` e `closeModal()`, para organizar o código e evitar repetição.
-   **Iteração com Loops:** Uso de um loop `for` para adicionar o mesmo `event listener` a todos os botões que abrem o modal, tornando o código mais escalável.

---

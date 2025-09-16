# Listify ✨

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Feito com](https://img.shields.io/badge/Feito%20com-HTML%2C%20CSS%2C%20JS-blue)](https://github.com/SEU-USUARIO/Listify)

Uma página inicial autocontida e inspirada no Spotify para seus links favoritos, que funciona 100% offline e sem a necessidade de um servidor local. Adicione, edite e salve suas playlists diretamente no navegador.

![Prévia do Listify](https://i.imgur.com/gKHYP2y.png)
*(Instrução: Tire um print da sua página e substitua o link acima para exibir sua própria prévia!)*

---

## 🎯 Sobre o Projeto

O **Listify** foi criado para ser uma solução simples e elegante para organizar links em ambientes onde não é possível usar ferramentas complexas ou instalar softwares. É a alternativa perfeita ao Spotify ou outros serviços de streaming para equipes que utilizam links de domínio público.

Tudo está contido em **um único arquivo HTML**. Ele usa um truque inteligente de JavaScript para permitir que você modifique a lista de links e depois salve uma nova versão de si mesmo, persistindo suas alterações sem precisar de nenhum servidor ou banco de dados.

### ✅ Principais Funcionalidades

-   **✅ Totalmente Offline e Portátil:** Funciona com um simples duplo clique em qualquer computador com um navegador. **Nenhuma instalação ou servidor é necessário.**
-   **✨ Interface Inspirada no Spotify:** Visual limpo, moderno e com tema escuro para uma experiência agradável.
-   **✏️ Gerenciamento Completo:**
    -   **Adicionar:** Inclua novas playlists facilmente através de um formulário.
    -   **Editar:** Altere o nome e a URL de playlists existentes.
    -   **Excluir:** Remova links que não são mais necessários.
-   **🔍 Busca e Ordenação:** Encontre rapidamente o que procura com a busca em tempo real e ordene a lista em ordem alfabética (A-Z ou Z-A).
-   **💾 Salva as Alterações:** Suas modificações podem ser salvas permanentemente com o clique de um botão.
-   **🚀 Arquivo Único:** Toda a aplicação (HTML, CSS e JavaScript) está em um só lugar, facilitando o compartilhamento com colegas.

---

## 🚀 Como Usar

O processo foi desenhado para ser o mais simples possível.

1.  **Baixe o Arquivo**
    -   Faça o download do arquivo `index.html` deste repositório.

2.  **Abra no Navegador**
    -   Apenas dê um **duplo clique no arquivo `index.html`**. Ele abrirá diretamente no seu navegador padrão.

3.  **Use as Ferramentas**
    -   Adicione, edite, ordene ou exclua os links como desejar. As alterações são vistas na tela na mesma hora.

4.  **Salve Suas Alterações (Passo Crucial! 💾)**
    -   Quando terminar de fazer suas modificações, clique no botão verde **"Salvar Alterações"**.
    -   O navegador irá iniciar o download de uma nova versão do `index.html`.
    -   **Você precisa salvar este arquivo substituindo o antigo** para que suas mudanças se tornem permanentes.

5.  **Atualize e Pronto!**
    -   Atualize a página (pressionando F5) ou abra o arquivo novamente. Você verá que suas alterações foram salvas com sucesso.

---

## 🧙‍♂️ Como a Mágica Funciona?

Para contornar a necessidade de um servidor, o Listify usa o próprio navegador para se modificar. Quando você clica em "Salvar Alterações", o JavaScript:
1.  Tira uma "foto" do estado atual da página inteira, incluindo todas as suas novas playlists, edições e a ordem da lista.
2.  Empacota esse código HTML em um arquivo em memória (`Blob`).
3.  Cria um link de download invisível para esse arquivo e o "clica" automaticamente, forçando o navegador a oferecer o download da página já modificada.

---

## 📜 Licença

Este projeto está sob a licença MIT.
# Nathan Deodato · Landing page

Site estático (HTML + `data.json`) para o GitHub Pages.

## Publicar no GitHub Pages
1. Crie um repositório (ex.: `nathandeodato.github.io` para ficar em `https://nathandeodato.github.io`).
2. Envie `index.html`, `data.json` e este `README.md` para a branch `main`.
3. Em **Settings → Pages**, escolha *Deploy from a branch* → `main` / `(root)`.

## Atualizar com o LinkedIn (só você)
O LinkedIn não deixa sites lerem o perfil automaticamente, então a atualização usa a exportação oficial de dados:

1. No LinkedIn: **Configurações → Privacidade de dados → Obter uma cópia dos seus dados**. Marque Perfil, Cargos, Formação acadêmica, Competências e Certificações e baixe o `.zip`.
2. No GitHub, crie um token em **Settings → Developer settings → Fine-grained tokens**, com acesso **só a este repositório** e permissão **Contents: Read and write**.
3. Abra o site com `#admin` no fim do endereço (ex.: `https://nathandeodato.github.io/#admin`). O botão **Atualizar com LinkedIn** aparece no rodapé.
4. Preencha usuário, repositório, branch e token, escolha o `.zip` e clique em **Importar e publicar**.

O token fica salvo só no seu navegador (botão "Sair deste navegador" apaga). Visitantes não veem o botão e, mesmo usando `#admin`, não conseguem gravar nada sem o seu token.

Campos que o LinkedIn não exporta (disponibilidade, link do perfil) são editados direto no `data.json`.

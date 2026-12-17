# Site do Laboratório de Ensino de Eletrônica, Controle e Automação – EEL-USP

Site estático hospedado no GitHub Pages. Tudo fica em um arquivo, `index.html`, e qualquer pessoa da equipe com acesso ao repositório pode editar pelo próprio GitHub (abrir o arquivo → ícone de lápis → "Commit changes"). O site atualiza sozinho em cerca de 1 minuto.

## Como atualizar

- **Componentes:** no `index.html`, procure por `const COMPONENTS = [`. Cada linha é um componente, com os campos `nome`, `cat` (categoria do filtro), `spec` (especificação), `qty` (local no laboratório) e `status` (`ok` = Disponível, `low` = Limitado, `out` = Esgotado).
- **Equipe, horário e e-mail:** procure pelas seções `<!-- EQUIPE -->` e `<!-- CONTATO -->`.
- **Datasheets e manual:** ficam na pasta compartilhada do Dropbox do laboratório, não neste repositório. Para trocar a pasta, atualize o link nas seções `<!-- USO DO LABORATÓRIO -->` e `<!-- DATASHEETS -->` do `index.html`.
- **Formulário de acesso:** o link fica na seção `<!-- USO DO LABORATÓRIO -->`. As imagens dos QR codes ficam em `assets/`.

O acesso ao site é público; apenas a equipe do laboratório pode fazer alterações.

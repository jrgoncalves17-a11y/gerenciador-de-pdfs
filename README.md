# gerenciador-de-pdfs

Oficina de PDF: uma página web (`index.html`) que roda inteira no navegador para trabalhar com PDFs.

- Dividir um PDF em vários (uma página por arquivo, por intervalos ou a cada N páginas), com download individual ou em `.zip`
- Juntar vários PDFs, reordenar, girar, excluir e extrair páginas
- Editar páginas: texto, cobrir, destacar, desenhar/assinar e inserir imagens

Os arquivos não são enviados para nenhum servidor. Bibliotecas usadas (via cdnjs): pdf-lib 1.17.1, pdf.js 3.11.174 e JSZip 3.10.1.

Para usar, abra o `index.html` no navegador. Os downloads usam a capacidade `downloads` dos artifacts do Claude; aberto fora do claude.ai, o botão de baixar avisa que não está disponível.

# Advocacia Estratégica no Pós-Registro de Marcas

Site do curso de formação profissional (produto técnico-tecnológico): 7 módulos em slides, apostila em PDF, avaliação final com 10 questões e emissão de certificado.

## Estrutura

```
index.html        página única do curso (HTML, CSS e JavaScript)
slides/           54 slides em JPG (m1-1.jpg ... m7-7.jpg)
material/         apostila do curso em PDF e imagem da capa
.nojekyll         evita que o GitHub Pages processe os arquivos com Jekyll
README.md         este arquivo
```

## Publicar no GitHub Pages

1. Crie um repositório no GitHub (por exemplo, `curso-pos-registro-marcas`), público.
2. Envie os arquivos: na página do repositório, clique em **Add file > Upload files** e arraste o conteúdo desta pasta (o `index.html`, a pasta `slides` e os demais arquivos). Confirme em **Commit changes**.
   - Pelo terminal, a alternativa é:
     ```
     git init
     git add .
     git commit -m "Site do curso"
     git branch -M main
     git remote add origin https://github.com/SEU-USUARIO/curso-pos-registro-marcas.git
     git push -u origin main
     ```
3. Vá em **Settings > Pages**. Em **Build and deployment**, escolha **Deploy from a branch**, branch **main**, pasta **/(root)**, e salve.
4. Em um ou dois minutos o site fica disponível em `https://SEU-USUARIO.github.io/curso-pos-registro-marcas/`.

## Ajustes do curso

No início do `<script>` do `index.html` há um bloco de configuração:

```js
const CONFIG = {
  cargaHoraria: '',            /* ex.: '40 horas' — vazio omite a frase no certificado */
  coordenacao: 'Coordenação do curso',
  instituicao: 'Instituição certificadora',
  notaMinima: 7
};
```

- `cargaHoraria`: texto que aparece no certificado ("com carga horária total de ...").
- `coordenacao` e `instituicao`: nomes que aparecem sobre as linhas de assinatura.
- `notaMinima`: número de acertos (de 10) exigido para aprovação.

### Apostila

A apostila fica em `material/apostila-pos-registro-marcas.pdf` e aparece no menu (Apostila), na página inicial e no topo de cada módulo, com link direto para a página em que o módulo começa.

Para trocar a apostila por uma versão nova:

1. Substitua o arquivo `material/apostila-pos-registro-marcas.pdf`, mantendo o mesmo nome.
2. Se a capa mudou, substitua também `material/apostila-capa.jpg`.
3. Se mudou a página em que algum módulo começa, ajuste a lista `APO_PG` no script (uma página por módulo, na ordem do Módulo 1 ao 7):
   ```js
   const APO_PG = [6, 9, 11, 17, 20, 24, 27];
   ```

### Avaliação e módulos

As questões da avaliação estão na lista `QS` e os módulos na lista `MODS`, no mesmo script. Em cada questão, a alternativa correta é sempre a primeira da lista; a página embaralha a ordem na tela.

## Observações

- O progresso (módulos concluídos e melhor nota) fica salvo no navegador de cada aluno (`localStorage`). Não há banco de dados: o site não registra quem concluiu o curso.
- O certificado é gerado no próprio navegador como um arquivo HTML que abre a janela de impressão; basta escolher "Salvar como PDF" em A4 paisagem. Os dados digitados não são enviados a nenhum servidor.
- O código de controle impresso no certificado é gerado a partir do nome e da nota, mas não existe página de validação.

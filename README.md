# Projeto LaTeX — Bouman

## Compilação

Este projeto foi preparado para compilação com **XeLaTeX**, utilizando o VS Code e a extensão **LaTeX Workshop**.

### 1. Instalação das ferramentas

Antes de compilar o documento, instale os seguintes componentes:

- **Visual Studio Code (VS Code):** editor de código-fonte.
- **LaTeX Workshop:** extensão do VS Code para edição, compilação e visualização de documentos LaTeX.
- **Distribuição LaTeX:** responsável por disponibilizar o compilador XeLaTeX e os pacotes necessários.

No Windows, recomenda-se instalar o **MiKTeX** ou o **TeX Live**. No Linux, pode-se utilizar o TeX Live. No macOS, recomenda-se o MacTeX.

Após instalar a distribuição LaTeX, verifique se o comando `xelatex` está disponível no terminal:

```bash
xelatex --version
```

Caso o comando não seja reconhecido, verifique se o diretório de instalação do LaTeX foi adicionado à variável de ambiente `PATH`.

### 2. Pacotes e bibliotecas

O projeto utiliza pacotes LaTeX para configuração de fontes, formatação, imagens, tabelas, cores, referências bibliográficas e elementos gráficos.

Entre os principais pacotes utilizados estão:

- `fontspec` — configuração de fontes com XeLaTeX.
- `geometry` — configuração das margens da página.
- `graphicx` — inclusão de imagens.
- `xcolor` — definição e aplicação de cores.
- `babel` — suporte ao idioma do documento.
- `setspace` — controle do espaçamento entre linhas.
- `titlesec` — personalização dos títulos e seções.
- `caption` — formatação de legendas de figuras e tabelas.
- `tabularx` e `array` — criação e formatação de tabelas.
- `float` — controle do posicionamento de elementos flutuantes.
- `biblatex` — gerenciamento das referências bibliográficas.
- `csquotes` — formatação de citações.
- `eso-pic` — inserção de elementos gráficos nas páginas.

A instalação dos pacotes pode ser realizada automaticamente pela distribuição LaTeX, conforme a configuração do MiKTeX ou TeX Live. Caso algum pacote esteja ausente, instale-o pelo gerenciador de pacotes da distribuição utilizada.

### 3. Compilação no VS Code

Com as ferramentas instaladas:

1. Abra a pasta do projeto no VS Code.
2. Abra o arquivo `main.tex`.
3. Verifique se a extensão **LaTeX Workshop** está instalada e habilitada.
4. Pressione `Ctrl + Alt + B` para executar a compilação.
5. Selecione a receita de compilação configurada para **XeLaTeX**, caso seja solicitada.

O arquivo principal do projeto é `main.tex`. Ele reúne as configurações, os elementos pré-textuais, os capítulos e as referências bibliográficas.

### 4. Compilação pelo terminal

Também é possível compilar o documento diretamente pelo terminal, na pasta raiz do projeto:

```bash
xelatex main.tex
xelatex main.tex
```

A segunda execução permite atualizar referências internas, numeração de páginas e outros elementos que dependem de informações geradas na compilação anterior.

Se o projeto utilizar referências bibliográficas com `biblatex` e Biber, execute:

```bash
xelatex main.tex
biber main
xelatex main.tex
xelatex main.tex
```

### 5. Visualização do PDF

Após a compilação, o arquivo `main.pdf` será gerado na pasta raiz do projeto.

Para visualizar o documento pelo VS Code:

1. Abra o arquivo `main.tex`.
2. Utilize o comando **View LaTeX PDF** da extensão LaTeX Workshop ou pressione `Ctrl + Alt + V`.
3. O PDF será exibido no visualizador integrado do VS Code.

Também é possível abrir o arquivo `main.pdf` diretamente pelo explorador de arquivos do sistema operacional.

---

## Estrutura do projeto

As pastas estão organizadas para separar o conteúdo textual, os elementos pré-textuais, as imagens e as referências bibliográficas.

- `capitulos/` — arquivos `.tex` com o conteúdo dos capítulos e seções.
- `pre-textual/` — resumo, abstract, metadados e demais elementos pré-textuais.
- `imagens/` — imagens utilizadas no documento.
- `bibliografia/` — arquivos de referências bibliográficas.

As configurações gerais de formatação, pacotes, cores e comandos personalizados estão organizadas separadamente e não devem ser alteradas durante a edição do conteúdo.

## Imagens

Coloque os arquivos de imagem na pasta `imagens/`, utilizando os nomes definidos nas chamadas correspondentes do código LaTeX.

Antes de adicionar uma imagem, verifique o nome do arquivo e o caminho utilizado no comando `\includegraphics`.

Caso uma imagem não esteja disponível, não substitua seu conteúdo por outra imagem sem autorização.

## Regras de edição

As alterações no projeto devem ficar restritas às seguintes pastas:

- `capitulos/`
- `pre-textual/`
- `imagens/`
- `bibliografia/`

Não modifique arquivos fora dessas pastas, especialmente `main.tex` e os arquivos de configuração.

Também não altere:
- Pacotes e dependências do projeto.
- Fonte, cores, margens e espaçamentos.
- Formatação de títulos, seções, figuras e tabelas.
- Cabeçalhos, rodapés e numeração de páginas.
- Configurações de compilação.
- Comandos personalizados e estrutura geral do documento.

Na pasta `bibliografia/`, é permitido adicionar ou corrigir referências, desde que sejam preservadas as configurações de citação e apresentação das referências.

Caso uma alteração estrutural ou de formatação seja necessária, solicite autorização antes de realizá-la.

## Dúvidas sobre o artigo

Para consultar orientações sobre a elaboração e a formatação de trabalhos acadêmicos, acesse os materiais disponibilizados pelo IFPI:

- [Manual de Trabalhos Acadêmicos do IFPI](https://www.ifpi.edu.br/area-do-estudante/bibliotecas/manual-de-trabalhos-academicos)
  
- [Repositório de Trabalhos de Conclusão de Curso (TCCs) – IFPI Campus Teresina Central](https://bia.ifpi.edu.br/handle/123456789/19)
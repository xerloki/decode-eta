<p align="center">
  <img src="icones/icone-192.png" width="96" alt="Ícone do Decode ETA">
</p>

<h1 align="center">Decode ETA</h1>

<p align="center">
  Leitura e reconstituição do NIV em etiquetas ETA danificadas de motocicletas, direto no navegador.
</p>

<p align="center">
  <a href="https://xerloki.github.io/decode-eta/"><b>Abrir o Decode ETA</b></a>
</p>

<p align="center">
  <a href="https://doi.org/10.5281/zenodo.25702930"><img alt="DOI 10.5281/zenodo.25702930" src="https://zenodo.org/badge/DOI/10.5281/zenodo.25702930.svg"></a>
  <img alt="Versão 1.3" src="https://img.shields.io/badge/vers%C3%A3o-1.3-f4b400?style=flat-square">
  <img alt="Funciona sem internet" src="https://img.shields.io/badge/funciona-sem%20internet-2fb36a?style=flat-square">
  <img alt="A foto não sai do aparelho" src="https://img.shields.io/badge/foto-n%C3%A3o%20sai%20do%20aparelho-8d949c?style=flat-square">
</p>

<p align="center">
  <img src="docs/telas.jpg" alt="O Decode ETA no computador e no celular" width="900">
</p>

## O que faz

A etiqueta ETA (VIS) das motocicletas traz o NIV impresso e em código de barras Code 128. Quando ela está riscada, rasgada ou apagada, os leitores comuns não leem nada. O Decode ETA lê o código **símbolo a símbolo**, mede cada barra e usa o **símbolo verificador** do Code 128 e as **regras de formação do NIV** para reconstituir o que falta. Ao final, informa o nível de confiança da leitura.

<p align="center">
  <img src="docs/antes-depois.jpg" alt="Etiqueta danificada e a leitura reconstituída pelo Decode ETA" width="760">
</p>

## Como usar

1. Abra **https://xerloki.github.io/decode-eta/** no celular ou no computador.
2. Escolha o método e tire ou escolha a foto da etiqueta.
3. Marque os 4 cantos da etiqueta e toque em **Endireitar etiqueta**. No Método 1 este passo é opcional.
4. Se souber parte do NIV, informe no padrão (use `?` no que falta) e toque em **Ler NIV**.

O resultado traz o NIV, o nível de confiança, as outras sequências que também fecham o verificador, um relatório em texto e figuras em 4:3 para uso em laudo.

### Os dois métodos

| | Método 1, Leitor ETA | Método 2, ReconstituiNIV |
|---|---|---|
| Para quê | Etiquetas legíveis ou pouco gastas | Etiquetas muito danificadas |
| Como trabalha | Acha o código sozinho, inclusive em fotos inteiras | Lê a etiqueta endireitada símbolo a símbolo e separa as áreas destruídas |
| Confiança | Confiável, provável ou incerto | Alta, média ou baixa |

## Por dentro da leitura

As figuras abaixo saem do próprio programa, já em 4:3 para o laudo. É a mesma etiqueta da imagem acima, com os 3 últimos caracteres tarjados.

**Leitura símbolo a símbolo (Método 2).** A faixa das barras, o perfil de intensidade medido, as barras reconstituídas na mesma grade e a tabela com as larguras e a correlação de cada símbolo.

<p align="center"><img src="docs/leitura-simbolo-a-simbolo.jpg" alt="Painel da leitura símbolo a símbolo" width="900"></p>

**Etapas de realce.** A etiqueta endireitada passa por realces diferentes. As áreas destruídas (em vermelho no último quadro) entram como "sem informação", em vez de serem lidas como barras.

<p align="center"><img src="docs/etapas-de-realce.jpg" alt="Painel com as etapas de realce da etiqueta" width="900"></p>

**Método 1.** A separação dos símbolos sobre a etiqueta, com a nota de cada um.

<p align="center"><img src="docs/metodo1-anotado.jpg" alt="Leitura anotada do Método 1" width="900"></p>

## Funciona sem internet

Todo o processamento acontece no próprio aparelho, com o núcleo compilado em WebAssembly. **A foto não é enviada a lugar nenhum.** Depois do primeiro acesso, o site abre sem conexão e pode ser instalado como aplicativo pelo menu do navegador ("Instalar" ou "Adicionar à tela inicial").

## Validação

- A versão web (1.3) foi conferida contra o programa de mesa (1.2) com as mesmas imagens. O Método 2 deu resultado idêntico nos 12 casos da série. O Método 1 deu resultado idêntico em 20 das 23 entradas; as 3 diferenças são fotos inteiras em que nenhuma das versões encontra o código.
- Numa série consecutiva de 12 fotografias de etiquetas reais, com cada leitura conferida na base nacional de veículos, o leitor convencional não leu nenhuma. O Método 2 recuperou o NIV completo em 11 (91,7%) e o Método 1, em 10 (83,3%). A única etiqueta não lida tinha parte das barras arrancada. Nenhum NIV completo incorreto foi produzido, e todas as leituras de confiança alta ou média estavam corretas. Dos 11 veículos identificados, 8 tinham registro de roubo ou furto. Os detalhes estão no artigo abaixo.

## Artigo

O método e a validação estão descritos no artigo publicado como preprint no Zenodo.

- Registro no Zenodo: https://doi.org/10.5281/zenodo.25702930
- PDF neste repositório: [docs/decode-eta-artigo.pdf](docs/decode-eta-artigo.pdf)

## Como citar

Ao usar o Decode ETA em laudo, parecer ou trabalho acadêmico, cite o artigo:

**ABNT**

> SANTOS, José de Nazareno Ferreira dos. **Reconstituição símbolo a símbolo do código de barras Code 128 em etiquetas de identificação veicular danificadas**: o Decode ETA e sua validação em série consecutiva de casos. Versão 1.0. Zenodo, 2026. Preprint. DOI: 10.5281/zenodo.25702930. Disponível em: https://doi.org/10.5281/zenodo.25702930.

**APA**

> Santos, J. de N. F. (2026). *Reconstituição símbolo a símbolo do código de barras Code 128 em etiquetas de identificação veicular danificadas: o Decode ETA e sua validação em série consecutiva de casos* (Versão 1.0) [Preprint]. Zenodo. https://doi.org/10.5281/zenodo.25702930

**BibTeX**

```bibtex
@misc{santos2026decodeeta,
  author    = {Santos, Jos{\'e} de Nazareno Ferreira dos},
  title     = {Reconstitui{\c{c}}{\~a}o s{\'i}mbolo a s{\'i}mbolo do c{\'o}digo de barras {Code 128} em etiquetas de identifica{\c{c}}{\~a}o veicular danificadas: o {Decode ETA} e sua valida{\c{c}}{\~a}o em s{\'e}rie consecutiva de casos},
  year      = {2026},
  publisher = {Zenodo},
  version   = {1.0},
  note      = {Preprint},
  doi       = {10.5281/zenodo.25702930},
  url       = {https://doi.org/10.5281/zenodo.25702930}
}
```

O botão **Cite this repository**, na lateral do GitHub, também gera a citação.

## Limites

O resultado é **auxiliar**. Confirme o NIV na gravação do chassi e nos sistemas oficiais antes de afirmar qualquer coisa em laudo. Leituras com confiança baixa ou incerta não devem ser usadas sem essa conferência. O programa foi desenvolvido e testado com etiquetas de motocicletas Honda.

## Privacidade

Veja [PRIVACIDADE.md](PRIVACIDADE.md). O site conta, de forma anônima, o uso e as respostas à pergunta "Conferiu na consulta?". Nunca envia foto, NIV, placa ou identificador do aparelho.

## Autoria e licença

Desenvolvido pelo **Perito Criminal Nazareno Santos** (Ceará).

© 2026 Nazareno Santos. Todos os direitos reservados. Veja [LICENCA.txt](LICENCA.txt). O código-fonte não é público. Componentes de terceiros e suas licenças estão na pasta [`licencas/`](licencas/).

Contato: [nazarenoferreira09@gmail.com](mailto:nazarenoferreira09@gmail.com) · Instagram [@nazareno.rar](https://www.instagram.com/nazareno.rar/)

Sugestões e relatos de uso: botão de e-mail na página **Sobre** do site, ou direto para nazarenoferreira09@gmail.com. Não envie NIV, placa ou dados de pessoas.

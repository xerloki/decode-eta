# Decode ETA

Leitura e reconstituição do NIV em etiquetas ETA (VIS) danificadas de motocicletas, a partir de uma foto. O programa lê o código de barras Code 128 símbolo a símbolo e usa o dígito verificador e as regras do NIV para reconstituir o que está apagado.

**Use direto no navegador:** https://xerloki.github.io/decode-eta/

## Como usar

1. Escolha o método. O **Método 1 (Leitor ETA)** acha o código sozinho e serve para etiquetas legíveis ou pouco gastas. O **Método 2 (ReconstituiNIV)** é para etiquetas muito danificadas: você marca os 4 cantos e ele reconstitui símbolo a símbolo.
2. Tire ou escolha a foto da etiqueta.
3. Se souber parte do NIV, informe no padrão (use `?` no que falta). Toque em **Ler NIV**.
4. O resultado traz o NIV, o nível de confiança, as alternativas que também fecham o verificador, o relatório (.txt) e figuras 4:3 para o laudo.

## Funciona sem internet

A foto é processada no próprio aparelho e não é enviada a lugar nenhum. Depois do primeiro acesso, o site funciona offline e pode ser instalado como aplicativo (menu do navegador, "Instalar" ou "Adicionar à tela inicial").

## Privacidade

Veja [PRIVACIDADE.md](PRIVACIDADE.md). Resumo: o site conta, de forma anônima, visitas, leituras (método e nível de confiança) e as respostas à pergunta "Conferiu na consulta?". Nunca envia foto, NIV, placa ou identificador do aparelho. A UF e a cidade/unidade só são registradas se a pessoa informar.

## Limites

O resultado é auxiliar. Confirme o NIV na gravação do chassi e nos sistemas oficiais antes de afirmar qualquer coisa em laudo. Leituras com confiança baixa ou incerta não devem ser usadas sem essa conferência.

## Licença

© 2026 Nazareno Santos. Todos os direitos reservados (veja [LICENCA.txt](LICENCA.txt)). O código-fonte não é público. Componentes de terceiros estão listados na pasta `licencas/`.

## Sugestões

Use o formulário na página **Sobre** do site. Não escreva NIV, placa ou dados de pessoas.

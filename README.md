# Modos do Quarto Pipeline Studio

Aqui ficam os pacotes que o Quarto Pipeline Studio baixa quando você instala um modo da página **Analítica**, em
**Configurações → Analítica**. Não é preciso baixar nada à mão: o Studio procura, confere e instala.

| Pacote | O que é |
|---|---|
| `graphic-walker` | [Graphic Walker](https://github.com/Kanaries/graphic-walker): gráficos ao arrastar campos |
| `perspective` | [Perspective](https://github.com/perspective-dev/perspective): tabela dinâmica com gráficos |
| `quak` | [Quak](https://github.com/manzt/quak): perfil de cada coluna de uma tabela |
| `kepler` | [Kepler.gl](https://github.com/keplergl/kepler.gl): mapas em camadas |
| `mosaic` | [Mosaic](https://github.com/uwdata/mosaic): gráficos ligados entre si |
| `duckdb-wasm` | [DuckDB-Wasm](https://github.com/duckdb/duckdb-wasm): banco de dados usado pelo Quak e pelo Mosaic |

As versões estão em [Releases](https://github.com/lsbjordao/quarto-pipeline-studio-modos/releases). Cada release traz
todos os pacotes, o `catalogo.json` e as licenças.

## Como o Studio confere

O `catalogo.json` tem a versão, o tamanho e o SHA-256 de cada pacote e é assinado com Ed25519. A chave pública está
dentro do Studio. Um catálogo com outra assinatura, ou um arquivo com outro SHA-256, é recusado.

## Licenças

Cada pacote reúne o projeto original, as bibliotecas de que ele depende e o código que o liga ao Studio. Alguns projetos
foram adaptados, por exemplo para funcionar sem internet e em português. Os componentes de terceiros continuam com as
próprias licenças, todas de código aberto. Os textos completos, com o nome e a versão de cada componente, estão em
`engines-LICENSES.txt.gz`, em cada release.

Este repositório não é mantido pelos autores desses projetos. Problemas com um modo dentro do Studio podem ser
relatados aqui, em [Issues](https://github.com/lsbjordao/quarto-pipeline-studio-modos/issues).

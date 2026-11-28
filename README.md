# Gerenciador de máquinas em Python

Programa de console em **Python** para cadastrar máquinas, consultar os dados por tipo ou registro e calcular o valor de um aluguel a partir da diária e da quantidade de dias.

### Sobre a atividade

Este projeto foi desenvolvido em **2023** para a disciplina de **Algoritmos e Estruturas de Dados I**, no **IFNMG Campus Salinas**. A atividade propunha um sistema de cadastro e consulta de máquinas, com cálculo do valor de aluguel, para praticar funções, listas e dicionários em Python.

A atividade pedia versões em C e Python de um programa para trabalhar com dados de máquinas e calcular contratos de aluguel. Na versão em Python, cada máquina deveria ser representada por um dicionário, e o conjunto de máquinas, por uma lista. As funções recebem esses dados como parâmetros para realizar as operações. [Ver a versão em C](https://github.com/LucasLuidy/gerenciador-maquinas-c)

### O que dá para fazer

- Informar a quantidade de máquinas e preencher os dados de cada uma.
- Listar máquinas de um tipo específico ou deixar o filtro em branco para listar todas.
- Buscar uma máquina pelo número de registro.
- Calcular o valor do aluguel de uma máquina encontrada.
- Substituir os cadastros por um novo conjunto de máquinas.

Cada cadastro contém os campos abaixo.

| Campo | Informação |
| --- | --- |
| Registro | Número usado para buscar a máquina |
| Tipo | Categoria da máquina |
| Modelo | Modelo da máquina |
| Fabricante | Nome do fabricante |
| Valor por dia | Diária de aluguel |

### Como executar

Com o **Python 3** instalado, execute os comandos abaixo no terminal. O programa usa apenas recursos da própria linguagem.

```bash
git clone https://github.com/LucasLuidy/gerenciador-maquinas-python.git
cd gerenciador-maquinas-python
python3 main.py
```

No menu principal, escolha a opção `1` para informar a quantidade de máquinas e a opção `2` para preencher os cadastros. Depois, escolha a opção `3` para abrir o submenu de consultas.

No submenu, você pode listar máquinas por tipo ou pesquisar pelo registro. Ao encontrar uma máquina, o programa pede a quantidade de dias e calcula o aluguel. Use ponto para separar as casas decimais no valor da diária.

Para cadastrar um novo conjunto com outra quantidade de máquinas, volte ao menu principal, informe a quantidade e preencha os dados novamente. O novo conjunto substitui o anterior. Os cadastros ficam na memória durante a execução e são perdidos ao encerrar o programa.

### Exemplo de uso

Cadastre uma máquina com os dados abaixo.

| Campo | Exemplo |
| --- | --- |
| Registro | `101` |
| Tipo | `Escavadeira` |
| Modelo | `Modelo-A` |
| Fabricante | `Fabricante-A` |
| Valor por dia | `150` |

No submenu, escolha a opção `3`, pesquise pelo registro `101` e informe `3` dias de aluguel. O cálculo multiplica a diária pelo número de dias.

```text
Valor total do contrato de aluguel: 450.0
```

### O que foi praticado

- Dicionários para representar os dados de cada máquina.
- Listas para reunir os cadastros.
- Funções com parâmetros e valores de retorno.
- Busca sequencial com `enumerate()`, retornando o índice encontrado ou `-1`.
- Repetição e condições para organizar os menus e filtrar os dados.

### Limitações da versão atual

As entradas numéricas ainda precisam de validação. Letras nesses campos podem encerrar o programa com erro, e valores negativos para a diária ou os dias de aluguel podem produzir um total negativo. Registros duplicados também são aceitos.

A função `listar_maquinas_por_tipo` conta os registros encontrados, mas precisa retornar essa quantidade para atender ao enunciado. O fluxo dos menus também foi organizado de forma diferente da sequência solicitada na atividade.

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=ffdd54)](https://github.com/LucasLuidy?tab=repositories&language=python)

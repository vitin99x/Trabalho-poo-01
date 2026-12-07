
# Trabalho de POO - IFTO

Curso: Análise e Desenvolvimento de Sistemas

Sobre o trabalho

Esse projeto foi desenvolvido para a disciplina de Programação Orientada a Objetos. A proposta é criar um sistema simples para controlar as contas de energia de um imóvel.

O sistema permite calcular o consumo de energia, o valor das contas, fazer a média dos últimos 12 meses e identificar qual foi a conta mais cara.

 Diagrama de classes

O projeto possui três classes principais:

- **ContaEnergia:** responsável pelos dados e cálculos das contas de energia.
- **Imovel:** armazena as contas e gera os relatórios.
- **App:** executa o programa e apresenta os resultados.

 O que o sistema faz?

- Calcula o consumo de energia em KWh.
- Calcula o valor de cada conta.
- Aplica os impostos e a contribuição de iluminação pública.
- Aplica a isenção para contas com consumo abaixo de 90 KWh.
- Compara duas contas de energia.
- Calcula a média das contas dos últimos 12 meses.
- Mostra a conta mais cara.
- Apresenta as contas que ficaram acima da média.
- Gera um resumo anual do imóvel.

 Tecnologias utilizadas

- Java
- Programação Orientada a Objetos
- UML
- GitHub


```mermaid
classDiagram
    class ContaEnergia {
        -String mesReferencia
        -double leituraAnterior
        -double leituraAtual
        +calcularConsumo() double
        +calcularValor() double
        +resumo() String
        +comparar(ContaEnergia) ContaEnergia
    }

    class Imovel {
        -int codigoRegistro
        -List contas
        +adicionarConta(ContaEnergia) void
        +calcularMedia() double
        +contaMaisCara() ContaEnergia
        +relatorioAcimaDaMedia() String
        +resumoAnual() String
    }

    class App {
        +main(String[]) void
    }

    Imovel "1" *-- "0..12" ContaEnergia
    App ..> Imovel
    App ..> ContaEnergia
```


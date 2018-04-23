### Design de código

## Tecnologia utilizadas no desenvolvimento
- ASP.NET Core 1.1
- Razor .NET
- JQuery 2.2.0
- Bootstrap 3.3.7
- XUnit 2.2.0

## Estrutura do projeto
![Estrutura solução do projeto](https://i.gyazo.com/6072e169823b75b538047711a9f7e70b.png)

- A solução consiste em 3 projetos:
1. Projeto Docker - Visual Studio permite gerenciar as configurações do docker para a solução diretamente em sua UI.
2. Projeto Lanchonete - Projeto principal
3. Projeto Lanchonete.Teste - Projeto para testes com xUnit.

## Justificativas
- Foi utilizado o padrão MVC, com a estrutura inicial criada pelo próprio Visual Studio, onde foram adicionadas as camadas de "_BLL_" e "_DAO_" para ter uma divisão melhor na parte de tratamento de dados/regras de negócio e acesso aos dados em si.
- Como não era necessário a integração com um banco de dados real, criei um arquivo "DAO\Database.cs" que simula a persistência dos dados dos objetos do projeto.
- Os arquivos javascript que integram o frontend foram organizados por módulos também, assim cada página poderá importar e utilizar as função que lhe são necessárias.
- O script "wwwroot\js\site.js" foi utilizado para funções de uso genérico, como um Helper, que poderiam ser utilizadas em qualquer uma das páginas criadas.
- Os testes utilizando o xUnit foram feitos para testar as regras de calculo de valores dos lanches, separados por sua regras de negócio específica para cada tipo de promoção, sendo assim temos os testes de "Teste Valores Originais", "Teste Promoção Light", "Teste Promoção Muita Carne", "Teste Promoção Muito queijo", onde são validados seus valores finais, se os descontos e promoções são atribuídos corretamente de acordo com seu conteúdo.

# Considerações Finais
- Tive algumas dúvidas de quais as funcionalidades de uma "Lanchonete" implementar, assim, me foquei em implementar a parte da criação de pedidos, onde incorpora interação com os lanches cadastrados no sistema e seus ingredientes, onde as promoções seriam exibidas/validadas tudo em um mesmo local.
- Acabei entendendo pelas instruções ("_...quando o lanche pertencer à uma promoção...._") que os lanches poderiam ou não estar em uma das promoções, então havia implementado uma tela de "Gerenciar Promoções", onde se poderia Ativar X ou Y promoção para algum dos lanches, porém ao perceber meu equívoco removi a página, mas mantive a maioria do código que fazia a integração com essa funcionalidade, e comentei algumas partes para evitar erros de compilação.
- Devido a utilização do JQuery para manipulação dos dados no frontend, acabei criando algumas variáveis para controle dos dados exibidos para evitar requisições desnecessárias para o backend a toda e qualquer ação, o que acaba ficando um pouco confuso sem a utilização de alguma ferramenta de frontend como o React.
- Como o Docker é aconselhado o uso para o Windows 10 com Hyper-V, tive problemas em instala-lo em minha máquina (Windows 7), então não pude testar com certeza os scripts do docker e suas configurações, principalmente com a integração automática com NGINX.
- Acredito que o propósito do teste é avaliar meus conhecimentos nas tecnologias abordadas, então não me foquei em algumas coisas como tratativas/validações backend (adicionei algumas mais importantes) dos dados vindo do frontend, e no frontend alguns layouts não alterei muito para deixar tudo bem alinhado, tamanhos de botões, tratativa de "loading..." em requisições, etc.
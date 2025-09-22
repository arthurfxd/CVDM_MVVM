Conversor de Moedas - CVDM_MVVM

Este é um aplicativo desenvolvido em .NET MAUI utilizando o padrão MVVM (Model-View-ViewModel).
Ele permite a conversão entre diferentes moedas, com interface simples e responsiva.

🚀 Funcionalidades

Entrada de valor numérico para conversão.

Seleção de moeda de origem e moeda de destino.

Botão para inverter as moedas selecionadas.

Botão para converter o valor inserido.

Botão para limpar os campos e o resultado.

Atualização automática da interface através do data binding.

Exibição do resultado formatado e detalhado.

🗂️ Estrutura do Projeto
CVDM_MVVM/
│
├── Model/
│   └── RateTable.cs          # Contém lógica e dados das taxas de câmbio
│
├── ViewModel/
│   └── ViewModel.cs          # Contém a lógica de binding e comandos
│
├── MainPage.xaml              # Interface gráfica principal
├── MainPage.xaml.cs           # Code-behind para a View
└── README.md                  # Documentação do projeto

🧩 Padrão MVVM

O projeto segue o padrão MVVM, separando claramente:

Model → Lida com os dados e regras de negócio (conversão e taxas de câmbio).

ViewModel → Camada intermediária, com propriedades e comandos que conectam Model e View.

View → Interface gráfica (MainPage.xaml) que usa data binding para se conectar ao ViewModel.

Essa separação garante manutenção facilitada e testabilidade.

🖼️ Interface do Usuário

A tela principal contém:

Um campo (Entry) para inserir o valor a ser convertido.

Dois Pickers para selecionar:

Moeda de origem (campo "De").

Moeda de destino (campo "Para").

Um botão "Inverter" para trocar as moedas selecionadas.

Um botão "Converter" para realizar a conversão.

Um botão "Limpar" para resetar os campos e o resultado.

Um Frame exibindo o resultado da conversão.

Layout exemplo:
Valor: [_________]
De: [BRL]   [Inverter]   Para: [USD]

[Converter]
[Limpar]

Resultado:
10,00 BRL = 1,79 USD

⚙️ Tecnologias Utilizadas

.NET MAUI (Multi-platform App UI)

C# 12

XAML para a interface

MVVM para separação de responsabilidades

Data Binding para atualização dinâmica da interface

ICommand para gerenciamento de ações na interface

🛠️ Como Executar
Pré-requisitos

Visual Studio 2022
 (com workload .NET MAUI instalado)

.NET SDK 9.0 ou superior

Git instalado

Passos para rodar o projeto

Clone o repositório:

git clone https://github.com/SEU_USUARIO/CVDM_MVVM.git
cd CVDM_MVVM


Restaure os pacotes:

dotnet restore


Compile o projeto:

dotnet build


Execute em ambiente local:

dotnet run


Ou rode diretamente pelo Visual Studio, selecionando o destino (Android, Windows ou iOS).

🌍 Moedas Suportadas

Atualmente, o app trabalha com valores fictícios para as seguintes moedas:

Código	Moeda
BRL	Real Brasileiro
USD	Dólar Americano
EUR	Euro

⚠️ Nota:
Os valores de conversão são fixos e utilizados apenas para demonstração.

🧪 Exemplos de uso

Inserindo 10 no campo de valor:

De: BRL

Para: USD
Resultado exibido:

10,00 BRL = 1,79 USD


Ao clicar em Inverter, as moedas são trocadas automaticamente.

🤝 Contribuindo

Contribuições são bem-vindas!
Para colaborar:

Faça um fork do projeto.

Crie uma branch para sua feature:

git checkout -b minha-nova-feature


Faça commit das suas alterações:

git commit -m "Adiciona nova funcionalidade X"


Envie para o repositório:

git push origin minha-nova-feature


Abra um Pull Request no GitHub.

📜 Licença

Este projeto está sob a licença MIT
.

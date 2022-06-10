Em termos simples, API é o acrônimo de Application Programming Interface (Interface de Programação de Aplicações em português), sendo um software intermediário que permite que duas aplicações fale uma com a outra. De fato, cada vez que você verifica a previsão do tempo, usa o Facebook ou envia uma mensagem instantânea em seu telefone, você está usando uma API.

Cada vez que você usa um desses aplicativos, seu telefone está se conectando à internet e enviando dados para um servidor. O servidor então recupera esses dados, os interpreta, executa as ações necessárias e as envia de volta para o seu telefone. O aplicativo então interpreta esses dados e lhe apresenta as informações que você queria em um formato humano e legível.

No entanto, o que uma API realmente faz é fornecer uma camada de segurança. Como você está fazendo ligações sucintas e explícitas, os dados de seu telefone nunca são totalmente expostos ao servidor, da mesma forma o servidor nunca é totalmente exposto ao seu telefone. Em vez disso, cada um se comunica com pequenos pacotes de dados, compartilhando apenas o que é necessário, como se você estivesse pedindo comida de uma janela de drive-through. Você diz ao servidor o que você gostaria de comer, eles lhe dizem o que precisam em troca e então, no final, você recebe sua refeição.

## Muitos tipos de API

Há muitos tipos de APIs. Por exemplo, você já deve ter ouvido falar em Java APIs, ou interfaces dentro de classes que permitem que os objetos falem uns com os outros na linguagem de programação Java. Junto com as APIs centradas em programas, há também Web APIs como o Simple Object Access Protocol (SOAP), Remote Procedimento Call (RPC), e talvez o mais popular - pelo menos no nome... Transferência Representativa do Estado (REST).

Embora a função de um API possa ser bastante simples e direta, o processo de escolha do tipo a construir, entendendo por que esse tipo de API é melhor para sua aplicação, e então projetá-la para funcionar efetivamente provou-se ser muito mais difícil.

Um dos maiores desafios da construção de um API é construir uma que seja a última. Isto é especialmente verdadeiro para as APIs da Web, onde você está criando tanto um contrato entre você e seus usuários e um contrato de programação entre seu servidor e o cliente.

Neste livro, vamos dar uma olhada em alguns dos diferentes tipos de APIs, mas então mudaremos de marcha e nos concentraremos na construção de uma REST API conforme definido pelo Dr. Roy Fielding. Cobriremos princípios importantes que são freqüentemente ignorados - e enquanto algumas delas podem parecer um pouco dolorosas ou apenas darão mais trabalho, você descobrirá que, aderindo as melhores práticas, você não apenas irá criar uma API melhor, mas economizará muito tempo e dinheiro fazendo isso.

Portanto, sem mais delongas, vamos começar.

## Web APIs

Uma Web API, também conhecida como Serviço Web, fornece uma interface para Aplicações Web, ou aplicações que precisam se conectar umas com as outras através da Internet para se comunicar. Até o momento, existem mais de 13.000 APIs públicas que podem ser usadas para fazer de tudo, desde a verificação de trânsito e do tempo, até atualizar seu status na rede social, enviar Tweets, e até mesmo fazer pagamentos.

Além dos 13.000 APIs públicas, há centenas de milhares de mais APIs Web privadas, ou APIs que não estão disponíveis para consumo pelo público em geral, e que são utilizadas pelas empresas para ampliar suas capacidades e serviços em uma ampla gama de casos de uso, incluindo múltiplos dispositivos.

Uma das formas mais comuns de um dispositivo privado de interface inter-dispositivo Web APIs seria ser uma API escrita para uma aplicação móvel que permite à empresa transmitir dados para o aplicativo em seu telefone.

Desde 2005, o uso de Web APIs explodiu exponencialmente, e múltiplos formatos e padrões Web foram criados à medida em que a tecnologia foi avançado:

Desde cedo, um dos formatos empresariais mais populares para APIs foi o SOAP. Com o surgimento do JavaScript Object Notation (JSON), vimos mais confiança no HTTP e o crescimento do JSON-RPC APIs, enquanto o REST cresceu em popularidade e rapidamente se tornou o padrão de fato para APIs Web hoje.

## SOAP

O SOAP foi projetado em 1998 por Dave Winer, Don Box, Bob Atkinson e Mohsen Al-Ghosein para a Microsoft Corporation. Seu objetivo foi oferecer um novo protocolo e estrutura de mensagens para a comunicação de aplicações através da Web. Enquanto o SOAP pode ser usado através de diferentes protocolos, requer um cliente SOAP para construir e receber as diferentes requisições, e conta fortemente com a Linguagem de Definição de Serviços Web (WSDL) e XML:

```xml
<?xml version="1.0"?>
<soap:Envelope xmlns:soap="http://www.w3.org/2001/12/soap-envelope" soap:encodingStyle="http://www.w3.org/2001/12/soapencoding">
	<soap:Body xmlns:m="http://www.example.com/weather">
		<m:GetWeather>
			<m:ZipCode>94108</m:ZipCode>
		</m:GetWeather>
	</soap:Body>
</soap:Envelope>
```

Desde cedo, o SOAP não teve o apoio mais forte em todas as línguaguens de programação e muitas vezes se tornou uma tarefa entediante aos desenvolvedores integrar o SOAP usando o WSDL - Linguagem de Definição de Serviços Web. Entretanto, as chamadas SOAP podem ser _stateful_, algo que o REST não foi projetado para fazer.

## XML-RPC

Por outro lado, as Remote Procedure Calls, ou RPC APIs, são muito mais rápidas e fáceis de implementar do que as SOAP. O XML-RPC foi a base do SOAP, embora muitos continuassem a utilizá-lo em sua forma mais genérica, fazendo chamadas simples por HTTP com os dados formatados como XML.

Entretanto, como o SOAP, as chamadas RPC são fortemente acopladas e exigem que o usuário não só saiba o nome do procedimento, mas muitas vezes também a ordem dos parâmetros. Isto significa que os desenvolvedores teriam que gastar muito tempo passando pela documentação para utilizar uma API XML-RPC e manter a documentação em sincronia com a API era da maior importância, caso contrário as tentativas de um desenvolvedor de integrá-la seriam inúteis.

## JSON-RPC

Introduzido em 2002, o JSON - JavaScript Object Notation - foi desenvolvido pelo State Software, Inc. e se tornou mais famosa por Douglas Crawford. O formato foi originalmente projetado para tirar proveito da capacidade do JavaScript de agir como um sistema de mensagens entre o cliente e o navegador (pense em _AJAX_).

O JSON foi então desenvolvido para fornecer um formato simples e conciso que pudesse também capturar estados e tipos de dados, permitindo uma rápida desserialização.

O Yahoo começou a tirar proveito do JSON em 2005, rapidamente seguido por Google em 2006. Desde então, o JSON tem desfrutado de rápida adoção e amplo suporte pelas linguagens de programação, tornando-se o formato de escolha para a maioria dos desenvolvedores.
Você pode ver a simplicidade que o JSON trouxe à formatação de dados comparando-o com o formato SOAP/ XML acima:

```json
{"zipCode": "94108"}
```

No entanto, enquanto o JSON apresentou uma melhoria acentuada em relação ao XML, ainda existem desvantagens de um RPC API com JSON-RPC APIs, incluindo URIs aclopadas. Da mesma forma, as JSON-APIs tem sido amplamente adotadas e usadas por empresas como MailChimp, embora muitas vezes sejam mal classificadas como "RESTful".

## REST

Agora a escolha mais popular para o desenvolvimento de APIs, REST ou RESTful APIs foram projetadas para tirar proveito dos protocolos existentes. Enquanto REST pode ser usado sobre quase qualquer protocolo, ele normalmente tira vantagem do HTTP quando usado para APIs Web. Isto significa que os desenvolvedores não precisam instalar bibliotecas ou software adicional para tirar vantagem de uma API REST.

Como definido pelo Dr. Roy Fielding em sua dissertação de doutorado de 2000, REST também oferece uma incrível camada de flexibilidade. Como os dados não serem vinculados a métodos e recursos, REST tem a capacidade de lidar com múltiplos tipos de chamadas, retornar diferentes formatos de dados e até mesmo mudar estruturalmente com o implementação correta de hipermídia.
|SOAP|RPC|REST|
|---|---|---|
|Requer uma biblioteca SOAP no cliente final|Fortemente acoplado|Não é necessário suporte de biblioteca, normalmente utilizado através de HTTP|
|Não é fortemente apoiado por todas as linguagens de programação|Pode retornar em qualquer formato, embora normalmente seja fortemente acoplado ao tipo RPC (JSON-RPC)|Retorna os dados sem expor os métodos|
|Expõe operações/chamadas à métodos|Requer que o usuário saiba os nomes dos procedimentos|Suporta qualquer tipo de conteúdo (XML e JSON utilizados principalmente)|
|Maiores pacores de dados, formato XML necessário|Ordem e parâmetros específicos|Recurso único para múltiplas ações|
|Todas as chamadas enviadas são através do POST podem ser _stateless_, _stateful_ ou ASDL - Web Service Definitions|Requer uma URI/recurso separada para cada ação/método|Tipicamente usa Verbos de Ação HTTP explícitos (CRUD)|
|Mais difícil de utilizada pelos desenvolvedores|Tipicamente utiliza apenas GET/POST|A documentação pode ser complementada com hipermídia|
||Exige extensa documentação|Apátridas|
||Stateless|Mais difícil de usar para os desenvolvedores|
||Fácil para que os desenvolvedores comecem a utilizar||

Como você pode ver nesta tabela, cada tipo de API oferece diferentes pontos fortes e fracos. REST, no entanto, proporciona uma quantidade substancial de liberdade e flexibilidade, permitindo-lhe construir uma API que atenda às suas necessidades e ao mesmo tempo atendendo às necessidades de clientes diversos.

Ao contrário do SOAP, o REST não se limita ao XML, mas pode devolver o XML, JSON, YAML ou qualquer outro formato, dependendo do que o cliente solicitar. E ao contrário do RPC, os usuários não são obrigados a conhecer os nomes dos procedimentos ou parâmetros em uma ordem específica.

Porém você também perde a capacidade de manter o estado em REST, como por exemplo dentro de sessões, podendo ser mais difícil para os desenvolvedores mais novos utiliza-lo. É também importante entendermos o que torna uma REST API RESTful, e porque estas restrições existem antes de construir sua API. Afinal de contas, se você não entender porque algo é projetado da maneira que é, é mais provável que você desconsidere certos elementos e desvie-se do curso, muitas vezes dificultando seu esforços sem mesmo se dar conta.

## Notas do tradutor

Comparing web API types: SOAP, REST, GraphQL and RPC:
https://www.youtube.com/watch?v=NFw0HznpLlM
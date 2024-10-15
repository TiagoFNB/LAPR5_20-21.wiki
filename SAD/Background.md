## Contents
- [Architecture Background](#architecture-background)
	- [Problem Background](#problem-background)
		- [System Overview](#system-overview)
		- [Context](#context)
		- [Driving Requirements](#driving-requirements)
			- [Functional requirements](#functional-requirements)
			- [Quality attributes](#quality-attributes)
				- [Funcionalidade](#funcionalidade)
				- [Usabilidade](#usabilidade)
				- [Suportabilidade](#suportabilidade)
				- [Design constraints](#design-constraints)
				- [Implementation constraints](#implementation-constraints)
				- [Interface constraints](#interface-constraints)
				- [Physical constraints](#physical-constraints)
	- [Solution Background](#solution-background)
		- [Architectural Approaches](#architectural-approaches)
		- [Analysis Results](#analysis-results)

# Architecture Background
>Architecture Background provides information about the software architecture, by:
>- describing the background and rationale for the software architecture;
>- explaining the constraints and influences that led to the current architecture;
>- describing the major architectural approaches that have been utilized in the architecture.
  
## Problem Background
>The sub-parts of this section explain the constraints that provided the significant influence over the architecture.

### System Overview
> This section describes the general function and purpose for the system or subsystem whose architecture is described in this SAD.

A Autoridade Intermunicipal de Transportes (AIT) pretende um sistema de gestão e planeamento de transportes públicos que permite a gestão bem como consulta pelo público em geral de diferentes redes de transportes, linhas e viagens, bem como o planeamento dos serviços de viaturas e tripulantes a efetuar nessas linhas.


### Context
> This section describes the goals and major contextual factors for the software architecture. The section includes a description of the role software architecture plays in the life cycle, the relationship to system engineering results and artifacts, and any other relevant factors.

O planeamento de transportes aborda diversas otimizações e afetações de recursos humanos e materiais com vista a cumprir o serviço de transporte pretendido bem como maximizar determinados parâmetros do operador (ex., STCP) com vista à sua eficiência operacional e financeira.
Genericamente, a oferta de transportes de um operador é o conjunto das viagens oferecidas por cada uma das suas linhas ao longo dos percursos da rede que tem mais interesse em termos de mobilidade de pessoas na área geográfica em que atua.



### Driving Requirements
> This section lists the functional requirements, quality attributes and design constraints. It may point to a separate requirements document.

#### Functional requirements
1. (MDR)  As a data administrator, I want to import nodes, paths, lines, types of vehicles and types of drivers from a .glx file.
2. (MDR)  As a data administrator , I want to create a network of nodes indicating the name, whether or not it’s a depot or a relief point and its coordinates.
3. (MDR)  As a data administrator, I want to create a line indicating it’s code (eg, “C“), name (eg, “Green Line“) and terminal nodes (eg, Campanhã, ISMAI), as well as any restrictions on the type of vehicle and type of driver.
4. (MDR)  As a data administrator, I want to define a path. Define the various route segments that make up a path indicating the order and the distance and travel time of each segment.
5. (MDR)  As a data administrator, I want to create a type of drivers, eg., “senior driver with knowledge of foreign languages”. A type of driver is a free (not cataloged) description of characteristics.
6. (MDR)  As a data administrator, I want to create a vehicle type (eg, “diesel minibus“), indicating its fuel type (eg, Diesel, Gasoline, Electric, LPG, Gas), autonomv, cost per km, average consumption and speed average.
7. (MDR)  As a data administrator, I want to list network nodes. The user must be able to sort by code/name and filter the results by code/nome (eg, all nodes whose name starts with “Par”).
8. (MDR)  As a data administrator, I want to list lines. The user must be able to sort by code/name and filter the results by code/nome (eg, all the lines whose name starts by “Par”).
9. (MDR) As a data administrator, I want to list all the paths that belong to a certain line.
10. (SPA) Como gestor pretendo visualizar as soluções do algoritmo de mudança de motorista
11. (SPA) Como data administrator, quero criar nós da rede.
12. (SPA) Como data administrator, quero criar percurso(s) de uma linha.
13. (SPA) Como data administrator, quero criar linha.
14. (SPA) Como data administrator, quero definir um percurso de ida/volta/reforço de linha.
15. (SPA) Como data administrator, quero criar tipo de tripulante.
16. (SPA) Como data administrator, quero criar tipo de viatura.
17. (SPA) Como gestor pretendo visualizar as soluções do algoritmo genético.
18. (SPA) Apresentar o texto da informação legal devida no momento de registo de utilizadores, em conformidade com o RGPD.
19. (SPA) Como cliente final pretendo registar-me na aplicação.
20. (SPA) Como ciente final pretendo dar os meus consentimentos no âmbito do RGPD no momento de registo.
21. (SPA) Como data administrator, quero definir viatura.
22. (SPA) Como data administrator, quero definir tripulante.
23. (SPA) Como data administrator, quero criar viagem.
24. (SPA) Como data administrator, quero criar bloco de trabalho
25. (SPA) Adicionar um objecto de interacção (por exemplo, um botão) que permita comutar o tipo de representação gráfica: 2D ou 3D.
26. (SPA) Na representação 3D, o comando da câmara orbit deverá estar activo (sugestão: botão esquerdo do rato – orbit); na representação 2D deverá permanecer inactivo
27. (SPA) Modelar ou importar objectos 3D representativos dos nós da rede e colocá-los nas posições apropriadas da cena
28. (SPA) Como data administrator quero criar um serviço de viatura a doc
29. (SPA) Como data administrator, quero definir serviço tripulante.
30. (MDR) Como data administrator, quero definir viatura.
31. (MDR) Como data administrator, quero definir tripulante.
32. (MDR) Como data administrator, quero criar viagem.
33. (MDR) Como data administrator, quero criar bloco de trabalho.
34. (MDR) Como utilizador Registo e Login de utilizador.
35. (MDR) Como data administrator quero criar um serviço de viatura a doc.
36. (MDR) Como data administrator quero criar serviço de tripulante.




<inserir aqui o modelo de casos de uso/>

#### Quality attributes
Os atributos de qualidade são categorizados e sistematizados segundo o modelo [FURPS+](https://pt.wikipedia.org/wiki/FURPS).

##### Funcionalidade
1. Cada sistema só poderá aceder aos dados que lhe dizem respeito.
2. Deve ser auditada e verificada a integridade da informação a que os sistemas acedem.
3. Com vista à necessidade de saber e necessidade de conhecer, toda a informação deve estar protegida de acessos indevidos. Ou seja, o princípio de minimização de acesso ao que é essencial para cada utilizador/aplicação, criação de túneis para transferência de informação, avaliação da integridade de dados e aplicações, e encriptação/minimização dos dados.
4. Uma vez que o módulo de gestão de encomendas se encontra virado para o exterior, é necessário ter especial atenção com a privacidade e proteção de dados à luz do RGPD. Assim é necessário que o sistema cumpra a legislação em vigor e, em especial, disponibilize as informações legais e informe o utilizador aquando do seu registo, bem como permita aceder e cancelar a sua conta nos casos e nas condições legalmente permitidas.

##### Usabilidade
5. A SPA deve permitir acesso a todos os módulos do sistema: master data, planeamento e visualização, bem como RGPD.

6.  No âmbito do projeto atual, a administração de utilizadores pode ser efetuada diretamente na base de dados não sendo necessário um módulo de gestão de utilizadores. É utilizado o modulo Master Data Viagem para tal.


##### Suportabilidade
7. Embora não esteja no âmbito atual do projeto, deve ser levado em conta na arquitetura da solução, a extensão futura para aplicações móveis.
8. Deve-se ter em conta o suporte a diferentes web browsers.


##### Design constraints
1. O sistema deve ser composto por uma aplicação web do tipo Single Page Application (SPA) que permite aos utilizadores autorizados acederem aos diferentes módulos da aplicação, bem como por um conjunto de serviços que implementem as componentes de regras de negócio necessárias para o funcionamento da aplicação web.

![Visão geral do sistema definido no enunciado/caderno de encargos](SAD/diagramas/visaogeralsistema_enunciado.png)


<img src="diagramas/visaogeralsistema_enunciado.png" width="75%">

De um modo geral, as principais funcionalidades de cada módulo são as seguintes:

- Master data – permite a gestão da informação relacionada com a rede (nós, percursos), tipos de viaturas, tipos de tripulantes, linhas e viagens.

- Planeamento – com base nos percursos existentes planear as trocas de tripulações nos pontos de rendição. Planear os serviços de tripulantes com base nos serviços de viatura. Consome a informação gerida no módulo master data e publica informação do planeamento para o módulo de visualização.

- Visualizador 3D –  permite a visualização 2D e 3D da rede, a navegação pela cena e a consulta gráfica de informação sobre as viagens. Consome a informação gerida no módulo master data e no módulo

- UI – interface com o utilizador

- Clientes + RGPD – gestão de informação dos utilizadores finais “clientes” e seus consentimentos no âmbito do RGPD

2.  No âmbito do projeto atual, a administração de utilizadores pode ser efetuada diretamente na base de dados não sendo necessário um módulo de gestão de utilizadores.

3.  Embora não esteja no âmbito atual do projeto, deve ser levado em conta na arquitetura da solução, a extensão futura para aplicações móveis.

##### Implementation constraints
1.   Todos os módulos devem fazer parte do código fonte da mesma SPA e serem disponibilizados como um único artefacto.

##### Interface constraints
1.  A SPA deve permitir acesso a todos os módulos do sistema: master data, planeamento e visualização, bem como RGPD. (repetida porque diz respeito a duas categrorias)
2.  O módulo de Planeamento deve consumir dados de rede através da API do master data
3.  O módulo de Planeamento deve consumir dados de viagens através da API do master data
4.  O módulo de Visualização deve consumir dados de rede através da API do master data
5.  O módulo de Visualização deve consumir dados de viagens através da API do master data "viagens"
6.  O módulo de Visualização deve consumir dados de serviços de tripulante através da API do planeamento

##### Physical constraints
1.  Existem dois servidores em load balancing, onde estão instaladas as aplicações, serviços e as bases de dados e que se encarregam do armazenamento da informação. 

2.  Existem ainda dois servidores em failover que distribuem os endereços a todos os sistemas e se encarregam da autenticação de sistemas e utilizadores (DHCP, DNS (se aplicável) e autenticação de servidores, e eventualmente um servidor Kerberos). 

3.  Algumas das aplicações devem ser implantadas *on premises* e outras em IaaS e PaaS (*on cloud*). 

## Solution Background
> The sub-parts of this section provide a description of why the architecture is the way that it is, and a convincing argument that the architecture is the right one to satisfy the behavioral and quality attribute goals levied upon it.

### Architectural Approaches
> This section provides a rationale for the major design decisions embodied by the software architecture. It describes any design approaches applied to the software architecture, including the use of architectural styles or design patterns, when the scope of those approaches transcends any single architectural view. The section also provides a rationale for the selection of those approaches. It also describes any significant alternatives that were seriously considered and why they were ultimately rejected. The section describes any relevant COTS issues, including any associated trade studies.

Baseado nos requisitos não funcionais e restrições de design, serão adotadas as seguintes abordagens/padrões/estilos:

- Client-Server, porque cada um dos "módulos" MDR, MDV, Planeamento são aplicações servidoras de outras aplicações clientes (e.g. MDR é servidor de MDV e UI, MDV é servidor de Planeamento e UI, e Planeamento é servidor de UI);
- Web Application, em que o frontend é desempenhado por uma SPA (Single Page Application), e que o backend é desempenhado pelos módulos MDR, MDV e Planeamento;
- SOA, porque os servidores (cf. anterior) deverão disponibilizar API, e particularmemte API para serem usadas na web, disponibilizados serviços para os clientes respetivos. Serão adotados os nível 0, 1 e 2 do [Modelo de Maturidade de Richardson](https://martinfowler.com/articles/richardsonMaturityModel.html) aplicado a REST;
- N-Tier, pois as várias aplicações devem ser implantadas em diferentes máquinas *on premises* e IaaS e PaaS (*on cloud*), de acordo com os requisitos não funcionais;
- Layered architecture, mais especificamente Onion Architecture, por razões académicas.

Outras abordagens/estilos/padrões, como e.g. interligação entre aplicações baseado em mensagens-eventos foram desconsideradas para não violar os requisitos e restrições definidos, mas também por questões académicas.

### Analysis Results
> This section describes the results of any quantitative or qualitative analyses that have been performed that provide evidence that the software architecture is fit for purpose. If an Architecture Tradeoff Analysis Method evaluation has been performed, it is included in the analysis sections of its final report. This section refers to the results of any other relevant trade studies, quantitative modeling, or other analysis results.

Não existem por agora resultados de análise ou avaliação. Estudos qualitativos acerca dos estilos/padrões adotados (nomeadamente Onion em MDR e MDV, mas também Dependency Injection na UI), permitem empiricamente advogar que a manutenibilidade, evolutabilidade e testabilidade do software são elevadas, ao mesmo tempo que permitem atingir as funcionalidades desejadas.


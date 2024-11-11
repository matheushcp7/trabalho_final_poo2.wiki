O nosso projeto é baseado em uma aplicação de busca de empregos, que conecta o candidato com a vaga na empresa. Escolhemos esse projeto pois analisamos que os métodos de contratação na cidade de Monte Carmelo ainda em sua maioria é feita através de entrega de currículos. Nossa ideia era centralizar as vagas e sua divulgação, facilitando tanto para o candidato, que não precisará sair por ai distribuindo currículos, quanto pra empresa, que terá sua vaga amplamente divulgada, trazendo assim mais opções de escolha para preenchimento da vaga.
![](https://github.com/user-attachments/assets/93b6c7c0-38a5-4363-9326-a317327ff876)


Padrão Fabrica: Usamos o padrão fabrica para criar instancias de candidatos, visto que, futuramente poderia ser implementado vários tipos de candidatos separados por exemplo por suas áreas de atuação. 

![image](https://github.com/user-attachments/assets/696d26a4-b161-427d-bd16-7afab6e5afa6)

Exemplo de uso:

![image](https://github.com/user-attachments/assets/7a080018-e2ca-4be8-a5f6-681662c5b16e)



Padrão Observador: utilizamos o padrão observador para incluir os candidatos que se inscreveram para uma vaga, além disso, criamos uma função para que toda vez que for adicionado um beneficio a vaga, todos os observadores(candidatos) sejam avisados.

![image](https://github.com/user-attachments/assets/cfc4467c-7f5f-425c-87d4-eef06d50382d)

![image](https://github.com/user-attachments/assets/de713313-64c3-49ae-a018-39aaccb1b8a4)

Exemplo de uso:

![image](https://github.com/user-attachments/assets/4dbbd653-2c24-4206-8f18-0905688e1af4)

Padrão decorador: Utilizamos o padrão decorador para que possamos adicionar benefícios a vaga, visto que a vaga pode ter vários benefícios, esse padrão ajuda a estender o código sem altera-lo 

![image](https://github.com/user-attachments/assets/d4634caf-deb7-437c-82dd-7389ecd39be8)

![image](https://github.com/user-attachments/assets/1ab993d3-6021-4ea4-a18e-fcc0d34eb732)

Exemplo de uso:

![image](https://github.com/user-attachments/assets/dfdba18b-137c-4139-8242-3013c33b937d)


Padrão Fachada: utilizamos o padrão fachada para automatizar a inserção de todos os benefícios a vaga para caso a empresa resolva fornecer todos os benefícios possíveis no sistema, poder colocar todos de uma vez, sem precisar adicionar um por um manualmente.

![image](https://github.com/user-attachments/assets/a0b2cf31-6566-4011-ba69-bfaf1f9632c0)

Exemplo de uso:

![image](https://github.com/user-attachments/assets/8002028e-ca92-4907-922e-81805fc0a060)


Injeção de dependências: apesar de não ser um padrão de projeto(mesmo havendo estudos sobre isso), utilizamos injeção de dependências quando criamos a classe vaga, onde a classe recebe as suas dependências via construtor.

![image](https://github.com/user-attachments/assets/10049ab1-def1-4959-8589-58f4bdf7fdcc)




Padrão Strategy: Foi usado para permitir que a lógica de seleção de candidatos para uma vaga seja flexível e facilmente intercambiável. Com ele, podemos  definir diferentes critérios de seleção (como por experiência ou formação). Esse padrão facilita a adição de novos critérios de seleção no futuro e separa claramente as responsabilidades, deixando o código mais modular e fácil de manter.

<img src = "https://github.com/user-attachments/assets/f8e7fbb2-4005-4abd-946c-1f76b526afb5">

<img src = "https://github.com/user-attachments/assets/82b45b46-27c1-4a76-abbc-5215283ed9c8">

<img src = "https://github.com/user-attachments/assets/db3b1d80-f68f-45f9-95f4-4148dec886fd">





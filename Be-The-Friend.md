# **Wiki - Be The Friend**

Bem-vindo à documentação do projeto **Be The Friend**. Este projeto visa criar uma plataforma que facilite a interação entre idosos e pessoas dispostas a oferecer ajuda, promovendo uma rede colaborativa e segura.

---

## **Sumário**

1. [Visão Geral](#visão-geral)  
2. [Tecnologias Utilizadas](#tecnologias-utilizadas)  
3. [Estrutura do Projeto](#estrutura-do-projeto)  
4. [Guia de Instalação](#guia-de-instalação)  
5. [Endpoints Disponíveis](#endpoints-disponíveis)
6. [Figma](#figma)
7. [Diagrama de Fluxo](#diagrama-de-fluxo)  
8. [Referências do Projeto](#referências-do-projeto)  
9. [Licença](#licença)  

---

## **Apresentação**

[Link da apresentação](https://www.canva.com/design/DAGZu0cGvhk/cs8gK1caO6JLwPevW30eFQ/edit?utm_content=DAGZu0cGvhk&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

---
## **Visão Geral**

O objetivo deste projeto é criar uma rede social onde idosos podem publicar necessidades ou solicitar ajuda, e voluntários podem se cadastrar para atender a essas demandas. As principais funcionalidades incluem:

- Cadastro e autenticação de usuários.
- Dashboard de usuários com filtragem por localização e tipo de usuário.
- Publicação de atividades e pedidos de ajuda.  
- Sistema de mensagens entre os usuários para facilitar a comunicação.
- Dashboard para visualização, edição de atividades e perfil.  

---

## **Tecnologias Utilizadas**

### **Backend**
- **Java 17**  
- **Spring Boot**  
- **Spring Data JPA**
- **Spring Security**
- **Json Web Token(JWT)**  
- **Swagger**
- **Docker** 
- **PostgreSQL**
- **Insomnia**
- **Mermaid**
- **DBeaver CE**

### **Frontend**
- **React**  
- **TypeScript**
- **Axios**
- **React-Router-Dom**  
- **CSS**  
- **Figma**

---

## **Estrutura do Projeto**

### **Backend**
Adotamos Clean Architecture e Domain Driven Design para estruturar o projeto, conseguindo desacoplar as camadas, tornando a aplicação robusta, escalável, testável e facilitando a comunicação(linguagem ubíqua) com os especialistas de domínio.
- **Domain**: Contém as entidades do domínio e seus Enums.  
- **App**: Casos de uso, serviços e controllers.  
- **Infrastructure**: Implementações de repositórios para acesso com o banco de dados, configurações de segurança e acesso às rotas da aplicação.  

### **Frontend**
Optamos por utilizar React para construir interfaces dinâmicas e reutilizáveis, aproveitando sua performance e modularidade. O TypeScript foi adotado para trazer maior segurança ao código, facilitando o desenvolvimento e manutenção com tipagem estática. O estilo foi implementado com CSS, garantindo personalização, proporcionando uma experiência visual agradável. Para a integração com o back-end, utilizamos o Axios, que oferece uma API simples e eficiente para lidar com requisições, permitindo comunicação robusta e organizada entre as camadas da aplicação.
- **Pages**: Componentes principais para as páginas do aplicativo.  
- **Components**: Componentes reutilizáveis como botões, navbar, modais e cards.  
- **Services**: Comunicação com a API.  

---

## **Guia de Instalação**

### **Pré-requisitos**
- **Java 17**
- **Maven**  
- **NPM**  
- **Docker**  

### **Passos**

#### **Executando o Projeto**
1. Clone o repositório:
   ```bash
   git clone https://github.com/Glauber-Developer/BeTheFriend.git
   cd BeTheFriend/bethefriend-front
   npm install
   cd ..
   docker-compose build
   docker-compose up
---

## **Endpoints Disponíveis**

[Link dos endpoints](http://localhost:8081/swagger-ui.html)

![image](https://github.com/user-attachments/assets/532df687-815c-4d9a-8afa-f4e6e64bf3db)
![image](https://github.com/user-attachments/assets/69489ccd-0ab6-4d45-9733-ccd0f922fd2c)
![image](https://github.com/user-attachments/assets/2b0fbe5e-db4d-49e2-94ed-472894b135a8)
![image](https://github.com/user-attachments/assets/84e47cef-9692-4232-8d9f-2dba6ff40df5)


---

## **Figma**

[Link do desenvolvimento Figma](https://www.figma.com/design/B6WYm9VSM4G2T0SYJ4I2d9/BeTheFriend_Figma?node-id=0-1&t=kNabpc8DoiYvJ2xV-1)

Desenvolvemos as telas iniciais da aplicação no Figma, incluindo a interface de login, cadastro, pesquisa e agendamento. Durante o processo de design, definimos uma paleta de cores que transmite acolhimento e acessibilidade, fontes claras e legíveis para melhor usabilidade, e elementos visuais intuitivos que garantem uma experiência agradável para todos os usuários.


---

## **Diagrama de Fluxo**

![image](https://github.com/user-attachments/assets/aaa42b59-605d-43e5-b89f-fcf3b7c9f88d)


---
## **Referências do Projeto**

- [Repositório Java JWT](https://github.com/auth0/java-jwt)
- [Vídeo Spring Security](https://www.youtube.com/watch?v=5w-YCcOjPD0&t=3740s)
- [Repositório React - StartDB](https://github.com/empucrs/StartDB_nov24)
- [Repositório CSS - StartDB](https://github.com/KonAndrea/DBStart2024)


---

## **Licença**
Este projeto está licenciado sob a licença MIT. Consulte o arquivo [LICENSE](https://opensource.org/license/mit-0) para mais informações.
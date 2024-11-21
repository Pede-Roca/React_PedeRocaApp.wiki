![SobrePedeRoca](https://github.com/user-attachments/assets/ac863dc3-4efb-457c-92a5-5d72cae1fa77)

# Sobre o projeto

O Pede Roça é um projeto inovador desenvolvido pelos estudantes do curso de Desenvolvimento de Software Multiplataforma da FATEC-Matão. Iniciado em fevereiro de 2023, o projeto é fruto de um trabalho transdisciplinar que une tecnologia, empreendedorismo e impacto social.

O objetivo do Pede Roça é criar uma ponte entre pequenos produtores rurais e artesanais de alimentos e os consumidores da região. Por meio de um aplicativo moderno e acessível, o projeto visa facilitar a comercialização de produtos frescos e de qualidade, promovendo o desenvolvimento econômico local, incentivando a agricultura familiar e fortalecendo a conexão entre produtores e a comunidade.

Com foco na experiência do usuário, o aplicativo oferece uma plataforma intuitiva, onde produtores podem cadastrar seus produtos e consumidores podem explorar uma variedade de opções, realizar pedidos e receber produtos diretamente de quem produz. Além disso, o Pede Roça busca promover a sustentabilidade e valorizar a produção artesanal e regional, criando um ecossistema de consumo mais consciente e solidário.

# Equipe

O Pede Roça nasceu de um esforço conjunto de cinco estudantes da FATEC-Matão: Hugo Frajacomo, Gabriel Pelicolla, Daniel Manoel, Juliana, e Julia, que, em fevereiro de 2023, uniram suas habilidades para idealizar o projeto. Nos primeiros seis meses, o grupo desenvolveu as bases do aplicativo, mas enfrentou uma redução na equipe, ficando com apenas três membros: Hugo, Gabriel e Daniel.

Com dedicação e trabalho em equipe, esses três integrantes mantiveram o projeto ativo, até que, em agosto de 2024, o time foi ampliado, permitindo uma nova fase de desenvolvimento. Com a entrada de novos talentos, a equipe foi reorganizada e as responsabilidades foram distribuídas da seguinte forma:

![AnaF](https://github.com/user-attachments/assets/9424005d-6a49-4558-9a7e-f09a1e815467)

Ana Lívia Almeida: Engenheira de Negócios – Responsável por conectar o projeto às demandas de mercado, criar estratégias de negócio e estabelecer parcerias com produtores e clientes.

![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white) https://github.com/analivalmeida

<hr>

![HugoF](https://github.com/user-attachments/assets/e5b1fc95-ee60-4935-9a5b-b3a5bd4f5280)

Hugo Frajacomo: Arquiteto de Software e Suporte à Equipe de Desenvolvimento – Atua no planejamento técnico do projeto, garantindo a eficiência do sistema e apoiando as equipes de frontend e backend.

![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white) https://github.com/HugoFrajacomo

<hr>

![gabrielF](https://github.com/user-attachments/assets/c187de16-d359-49cd-b56a-d8f8e9d090a6)

Gabriel Dall’aqua: Infraestrutura e Documentação – Cuida da arquitetura de servidores, redes e do gerenciamento de ambientes, além de assegurar que a documentação do projeto esteja clara e atualizada.

![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white) https://github.com/gabrielpelicolla

<hr>

![Samanta](https://github.com/user-attachments/assets/65d10848-ae5b-41f8-9485-5c20ea9f06ad)

Samanta Barbieri: Teste de Software – Realiza testes funcionais e de qualidade, garantindo que o aplicativo atenda aos requisitos e proporcione uma experiência livre de erros para os usuários.

![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white)https://github.com/GrazySamy

<hr>

![Samara](https://github.com/user-attachments/assets/46958893-916d-43d6-8ac3-797e7fc3fd62)

Samara Palladino: Desenvolvimento Frontend – Responsável pela interface do aplicativo, criando experiências visuais e interativas amigáveis para os usuários.

![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white)https://github.com/SamaraPalladino

<hr>

![PauloF](https://github.com/user-attachments/assets/08ad0c7e-0fa1-4519-a1b1-10ac75a55c82)

Paulo: Desenvolvimento Backend – Trabalha no desenvolvimento e na manutenção do sistema, garantindo a integração com o banco de dados e a funcionalidade das APIs.

![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white)https://github.com/phs-santos

# Documentação do Front-End do Projeto

---

## Introdução ao Front-End

O front-end deste projeto foi desenvolvido com o objetivo de criar uma interface de usuário interativa e amigável para os usuários finais. A interface permite que os usuários naveguem, interajam e utilizem as funcionalidades do sistema de forma eficiente e intuitiva.

### Tecnologias e Frameworks Utilizados

- **React**: Utilizado para o desenvolvimento de interfaces interativas e componentes reutilizáveis.
- **Context API**: Para gerenciamento de estado global.
- **Axios**: Para realizar chamadas HTTP e comunicação com a API backend.
- **Bootstrap**: Para estilização e criação de layouts responsivos.
- **Firebase**: Para autenticação e armazenamento de dados.

---

## Estrutura de Pastas

A organização das pastas no projeto segue uma estrutura lógica para facilitar a navegação e manutenção do código.

### Estrutura de Pastas

- **src**: Diretório principal onde o código-fonte está localizado.
  - **components**: Componentes reutilizáveis da interface.
  - **pages**: Páginas principais que utilizam os componentes.
    - **AdminPages**: Contém arquivos relacionados à página de administração.
    - **Home**: Contém arquivos relacionados à página inicial.
  - **services**: Serviços para lidar com chamadas à API e lógica de negócio do front-end.
  - **assets**: Arquivos estáticos, como imagens, ícones e fontes.
  - **styles**: Arquivos de estilização global.
  - **hooks**: Hooks personalizados para lógica de negócios e manipulação de estado.
  - **context**: Contextos para gerenciamento de estado global.
  - **App.css**: Estilização global da aplicação.
  - **App.jsx**: Componente raiz da aplicação.
  - **index.css**: Estilização global adicional.
  - **main.jsx**: Ponto de entrada da aplicação.
  - **normalize.css**: Reset de CSS para garantir consistência entre navegadores.

---

## Organização dos Arquivos

### Convenções de Nomeação

- **Componentes**: Nomeados com a primeira letra maiúscula e em formato PascalCase (ex.: `Home.jsx`, `AdminPage.jsx`).
- **Estilos**: Arquivos CSS correspondentes aos componentes, nomeados com o mesmo nome do componente seguido de `.module.css` (ex.: `Home.module.css`).
- **Serviços**: Nomeados de acordo com a funcionalidade que oferecem, em formato camelCase (ex.: `autenticacao.service.js`, `carrinho_compra.service.js`).

### Estruturação dos Componentes

Os componentes são estruturados de forma hierárquica, onde componentes menores e reutilizáveis são importados e utilizados em componentes maiores e páginas.

### Arquivos Principais

- **App.jsx**: Componente raiz da aplicação, responsável por configurar o roteamento e fornecer o contexto de autenticação.
- **main.jsx**: Ponto de entrada da aplicação, onde o ReactDOM renderiza o componente `App`.

### Exemplo de Adição de Novo Componente

Para adicionar um novo componente:

1. Crie um novo arquivo na pasta `components` com o nome do componente (ex.: `NovoComponente.jsx`).
2. Crie um arquivo de estilo correspondente na mesma pasta (ex.: `NovoComponente.module.css`).
3. Importe e utilize o novo componente em uma página ou outro componente conforme necessário.

---

## Comentários e Dicas Gerais

### Boas Práticas

- Utilize comentários significativos em áreas complexas do código para facilitar o entendimento.
- Mantenha a consistência na nomeação de arquivos e pastas.
- Separe a lógica de negócios em serviços para manter os componentes limpos e focados na interface.

### Dicas de Navegação

- A documentação do projeto pode ser encontrada no repositório, na pasta `docs`.
- Para configurar o ambiente local, siga as instruções no arquivo `README.md` do repositório.

---

## Links Úteis

- [Documentação do React](https://reactjs.org/docs/getting-started.html)
- [Documentação do Axios](https://axios-http.com/docs/intro)
- [Documentação do Bootstrap](https://getbootstrap.com/docs/5.1/getting-started/introduction/)
- [Documentação do Firebase](https://firebase.google.com/docs)

---
## Descrição dos Principais Componentes

### Home.jsx

- **Descrição**: Componente principal da página inicial, responsável por renderizar o conteúdo principal da interface.
- **Relação e Dependência**: 
  - **Pais**: `App.jsx`
  - **Filhos**: `Carrocel`, `Produtos`, `FooterDesktop`, `PlanoAssinatura`
- **Responsabilidades**:
  - Renderizar o logotipo e o banner.
  - Gerenciar a exibição do modal de plano de assinatura.
  - Integrar componentes de produtos e carrossel.

### AdminPage.jsx

- **Descrição**: Componente principal da página de administração, responsável por gerenciar e exibir as funcionalidades administrativas.
- **Relação e Dependência**:
  - **Pais**: `App.jsx`
  - **Filhos**: Componentes específicos de administração (não detalhados aqui).
- **Responsabilidades**:
  - Renderizar a interface de administração.
  - Gerenciar a navegação e as ações administrativas.

### Carrocel

- **Descrição**: Componente de carrossel para exibir imagens ou produtos em rotação.
- **Relação e Dependência**:
  - **Pais**: `Home.jsx`
  - **Filhos**: Nenhum
- **Responsabilidades**:
  - Exibir itens em um carrossel interativo.

### Produtos

- **Descrição**: Componente para listar e exibir produtos.
- **Relação e Dependência**:
  - **Pais**: `Home.jsx`
  - **Filhos**: Nenhum
- **Responsabilidades**:
  - Renderizar a lista de produtos disponíveis.

### FooterDesktop

- **Descrição**: Componente de rodapé para a versão desktop.
- **Relação e Dependência**:
  - **Pais**: `Home.jsx`
  - **Filhos**: Nenhum
- **Responsabilidades**:
  - Exibir informações de rodapé na versão desktop.

### PlanoAssinatura

- **Descrição**: Componente de modal para gerenciar planos de assinatura.
- **Relação e Dependência**:
  - **Pais**: `Home.jsx`
  - **Filhos**: Nenhum
- **Responsabilidades**:
  - Exibir e gerenciar a assinatura de planos.

---

## Diagramas de Componentes

Para ilustrar a hierarquia e interação entre os componentes, utilize ferramentas como Figma ou Lucidchart para criar diagramas visuais. Aqui está um exemplo de como a hierarquia de componentes pode ser representada:

App.jsx
│
├── Home.jsx
│   ├── Carrocel
│   ├── Produtos
│   ├── FooterDesktop
│   └── PlanoAssinatura
│
└── AdminPage.jsx

---

## Explicação do Gerenciamento de Estado

### Estado Global

#### Context API

- **Descrição**: Utilizado para gerenciar o estado global da aplicação, como autenticação e dados do usuário.
- **Dados Mantidos**:
  - Autenticação do usuário.
  - Informações do usuário.
- **Exemplo de Uso**:
  - O estado de autenticação é gerenciado no `AuthProvider` e acessado em componentes filhos através do contexto.

### Estado Local

#### Hooks de Estado

- **useState**:
  - Utilizado para gerenciar estados locais em componentes individuais.
  - Exemplo: `const [showModal, setShowModal] = useState(false);` no componente `Home.jsx` para controlar a exibição do modal.
- **useEffect**:
  - Utilizado para efeitos colaterais, como chamadas de API ou manipulação do DOM.
  - Exemplo: `useEffect(() => { ... }, [auth]);` no componente `App.jsx` para monitorar mudanças na autenticação.

---

## Uso de Contextos e Hooks Customizados

### Contextos

- **AuthContext**:
  - **Descrição**: Gerencia o estado de autenticação do usuário.
  - **Uso**: Fornece o estado de autenticação e funções relacionadas para componentes filhos.

### Hooks Customizados

- **userAuthentication**:
  - **Descrição**: Hook personalizado para lidar com a lógica de autenticação.
  - **Uso**: Simplifica a lógica de autenticação e pode ser reutilizado em diferentes componentes.

---

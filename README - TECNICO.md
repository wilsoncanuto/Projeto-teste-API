Projeto CEP - Front-End | Wilson Canuto Graciano

📌 Descrição do Projeto:

O Projeto CEP é uma aplicação web front-end que permite buscar informações de qualquer CEP do Brasil utilizando a API ViaCEP. O sistema exibe dados como logradouro, complemento, bairro, UF e o nome completo do estado. O projeto também conta com efeitos visuais de partículas, animações de entrada e um design responsivo.


🛠 Tecnologias Utilizadas:

O projeto foi desenvolvido com as seguintes linguagens e bibliotecas:

| Tecnologia              | Uso no projeto                                                                     |
| ----------------------- | ---------------------------------------------------------------------------------- |
| **HTML5**               | Estrutura da página e containers principais.                                       |
| **CSS3 / Tailwind CSS** | Estilização responsiva e rápida, incluindo cores, espaçamentos e layouts.          |
| **JavaScript (ES6+)**   | Lógica de interação, validação de CEP, fetch da API e animações.                   |
| **React 18**            | Criação de componentes reutilizáveis, estado da aplicação e renderização dinâmica. |
| **Babel Standalone**    | Permite usar JSX diretamente no HTML sem build tool.                               |
| **tsParticles**         | Criação de partículas animadas no fundo da página para efeito visual.              |
| **API ViaCEP**          | Fonte de dados para consulta de CEPs.                                              |



⚙ Funcionalidades:

Busca de CEP
Digite um CEP válido (apenas números) para obter informações detalhadas do endereço.
Validação básica: aceita somente 8 números, mostrando erro para CEP inválido.
Exibição de Dados
Campos exibidos: logradouro, complemento, bairro, UF e nome completo do estado.
Modal de Busca
Permite abrir uma janela modal para busca rápida de CEP sem rolar a página.
Design Responsivo
Compatível com dispositivos móveis, tablets e desktops.
Efeitos Visuais
Partículas animadas de fundo com cores e links entre elas.
Animações de fade-in e subida para os elementos ao scroll.


🗂 Estrutura do Código:

index.html             -> Estrutura principal da página, inclusão de scripts e estilos
├─ head
│   ├─ Tailwind CSS
│   └─ tsParticles
├─ body
│   ├─ div#tsparticles  -> Canvas das partículas
│   └─ div#root        -> Root do React
└─ script type="text/babel"
    ├─ Componentes React:
    │   ├─ App          -> Componente principal
    │   └─ ModalContent -> Modal de busca
    ├─ Estados e Hooks React:
    │   ├─ useState     -> Controle de CEP, dados e modal
    │   └─ useEffect    -> Inicialização das partículas e animações
    └─ Função buscar()  -> Fetch para ViaCEP e tratamento de erros


📝 Como Executar o Projeto:

- Clone ou baixe este repositório.
- Abra o arquivo index.html em qualquer navegador moderno (Chrome, Edge, Firefox).
- Utilize a barra de busca central ou a modal (ao clicar no botão “Buscar CEP”) para pesquisar um CEP.

⚠️ Observação: 

Os botões superiores e o botão lateral no header não estão habilitados para busca, servem apenas como parte do layout visual.
Para busca de cep exibidos na tela somente no botão abaixo.

Observação: A aplicação não requer servidor backend, pois todas as requisições são feitas diretamente à API ViaCEP.

⏰ Cronograma do Projeto:

| Atividade                          | Data       | Horário de Término |
| ---------------------------------- | ---------- | ------------------ |
| Estrutura HTML e container         | 26/03/2026 | 19:00              |
| Estilização com Tailwind           | 27/03/2026 | 18:00              |
| Configuração do React + Babel      | 28/03/2026 | 10:00              |
| Função de busca de CEP e validação | 28/03/2026 | 10:00              |
| Modal e resultados dinâmicos       | 28/03/2026 | 17:30              |
| Efeitos visuais e partículas       | 28/03/2026 | 18:30              |
| Testes finais e ajustes            | 29/03/2026 | 16:00              |


📂 Observações:

A aplicação é totalmente front-end, sem necessidade de backend.
Todas as informações de CEP são obtidas em tempo real pela API ViaCEP.
O design é inspirado em Figma, com containers centralizados e animações suaves.

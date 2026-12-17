# Geladeira Michelin 

O MasterChef na sua geladeira
Um aplicativo mobile desenvolvido para ajudar voce a encontrar receitas com base nos ingredientes que ja tem em casa, com traducao automatica, narracao de voz e timer de cozimento integrado.

---

## Como Executar o Projeto

Para rodar o aplicativo localmente no seu dispositivo

1. https://expo.dev/artifacts/eas/vMcsXQdLQI8TDkWVSfv_T_4maUXwHmZbdQXTcRXF4pc.apk
    acesse este link referente a instalacao do aplicativo no seu dispositivo.
    Apos instalado, acesse o aplicativo.

2. https://github.com/printfGab/Geladeira_Michelin
    link referente ao repositorio no github, contendo todo o escopo do trabalho.


# Guia de Usabilidade e Fluxo do Aplicativo
    Abaixo esta o passo a passo de todas as telas e funcionalidades do Geladeira Michelin:

1. Autenticacao (Login e Cadastro)
    Ao abrir o aplicativo, o usuario encontra a tela de acesso. e possivel entrar utilizando Usuario e Senha, autenticar rapidamente via Biometria ou clicar em "Cadastre-se" para criar uma nova conta.

<!-- 1. Tela de Login -->
Tela de Login<img src="./assets/Screenshot_20261216_171943_Geladeira%20Michelin.jpg" alt="Tela de Login" width="250" />

2. Navegacao Principal
    Apos o login, o aplicativo exibe uma saudacao personalizada no topo e um menu de abas para navegar entre as tres areas principais: Buscar, Salvas e Conta.

    Aba Buscar (Inicial): Onde o usuario informa os ingredientes disponiveis para procurar receitas.

    Aba Salvas: Exibe a lista de receitas favoritadas pelo usuario para acesso rapido.

    Aba Conta: Permite gerenciar os dados do usuario conectado (Editar Usuario e Senha), fazer 
    logout (Sair da Conta) ou excluir o perfil (Apagar Conta).

<!-- 2. Navegação Principal -->
<img src="./assets/Screenshot_20261216_171953_Geladeira%20Michelin.jpg" alt="Tela Inicial - Buscar" width="250" />
<img src="./assets/Screenshot_20261216_171957_Geladeira%20Michelin.jpg" alt="Aba de Receitas Salvas" width="250" />
<img src="./assets/Screenshot_20261216_172000_Geladeira%20Michelin.jpg" alt="Aba Minha Conta" width="250" />

3. Adicionando Ingredientes e Buscando Receitas
    Na aba Buscar, digite um ingrediente por vez em portugues (ex.: frango, batata) e toque no botao + Add. Os ingredientes adicionados aparecem como etiquetas logo abaixo (com icone de lixeira para remover, se necessario). Quando terminar, toque em Buscar Receitas.
    
    O aplicativo faz a busca e exibe os resultados encontrados (inclusive compatibilidades parciais, traduzindo os termos automaticamente para a API). Basta tocar em uma receita para abri-la.

<!-- 3. Adicionando Ingredientes e Buscando Receitas -->
<img src="./assets/Screenshot_20261216_172012_Geladeira%20Michelin.jpg" alt="Adicionando Ingredientes" width="250" />
<img src="./assets/Screenshot_20261216_172019_Geladeira%20Michelin.jpg" alt="Resultados da Busca" width="250" />

4. Visualizacao da Receita, Narracao e Timer
    Ao selecionar uma receita, ela e traduzida e exibida com foto, titulo e duas funcoes praticas de cozinha:
    Narrar: Le o modo de preparo em voz alta para voce cozinhar sem precisar tocar na tela.

    Salvar: Adiciona a receita a sua aba de favoritas.

    Timer de Cozimento: Defina o tempo desejado em minutos e toque em Iniciar para cronometrar o preparo diretamente no app.

    Role a tela para acompanhar todo o Modo de Preparo detalhado em portugues.

<!-- 4. Visualização da Receita, Narração e Timer -->
<img src="./assets/Screenshot_20261216_172040_Geladeira%20Michelin.jpg" alt="Detalhes da Receita e Timer" width="250" />
<img src="./assets/Screenshot_20261216_172045_Geladeira%20Michelin.jpg" alt="Modo de Preparo" width="250" />

5. Salvando e Acessando Receitas Favoritas
    Ao tocar em Salvar, o aplicativo exibe um alerta confirmando que a receita foi adicionada com sucesso.
    Depois, basta retornar a aba Salvas para encontrar a nova receita listada e pronta para ser aberta e narrada a qualquer momento.
   
<!-- 5. Salvando e Acessando Receitas Favoritas -->
<img src="./assets/Screenshot_20261216_172054_Geladeira%20Michelin.jpg" alt="Confirmação de Receita Salva" width="250" />
<img src="./assets/Screenshot_20261216_172058_Geladeira%20Michelin.jpg" alt="Lista Atualizada de Receitas Salvas" width="250" />


# APIs Utilizadas

    APIs Externas no App.js
    TheMealDB API (themealdb.com):

    Endpoints usados: filter.php?i=... (para buscar receitas a partir dos ingredientes) e lookup.php?i=... (para carregar os detalhes completos da receita selecionada, como foto, categoria e modo de preparo).

    Utilidade no app: fornece o catalogo de receitas com base nos ingredientes informados pelo usuario e os detalhes de cada prato.

    MyMemory Translation API (api.mymemory.translated.net):

    Endpoint usado: get?q=...&langpair=... (com pares pt|en e en|pt).

    Utilidade no app: traduz os ingredientes digitados em portugues para ingles na busca de receitas e traduz o titulo, a categoria e o modo de preparo das receitas do ingles para o portugues.

    Backend / Banco de Dados 
    Supabase (./supabase): utilizado para cadastro, login, atualizacao e exclusao de contas na tabela usuario, alem de persistir e vincular receitas salvas nas tabelas receita e usuario_receita.


# Tecnologias Utilizadas

    Framework, Linguagem e Ambiente
    ​JavaScript (ES6+) e React (useState, useEffect)
    ​React Native e Expo (incluindo EAS Build para geracao do APK)
    ​Node.js / npm (gerenciamento de pacotes e execucao do projeto)  
    ​Backend, Banco de Dados e APIs Externas
    ​Supabase (./supabase): backend e banco de dados relacional para autenticacao/contas e persistencia nas tabelas usuario, receita e usuario_receita
    ​TheMealDB API (themealdb.com): busca e consulta de receitas por ingredientes (filter.php) e detalhes do prato (lookup.php)
    ​MyMemory Translation API (api.mymemory.translated.net): traducao de ingredientes (pt|en) e de titulos, categorias e modos de preparo (en|pt)  
    ​Bibliotecas e Recursos Nativos (Expo e React Native)
    ​expo-local-authentication: autenticacao por biometria do dispositivo
    ​expo-speech: narracao do modo de preparo em voz alta (pt-BR)
    ​expo-notifications: permissoes e alertas de notificacao local ao fim do timer de cozinha
    ​@react-native-async-storage/async-storage: armazenamento local do nome de usuario (@usuario_salvo) para agilizar o login biometrico
    ​Componentes e APIs do React Native: StyleSheet, View, Text, TextInput, Pressable, Image, ScrollView, ActivityIndicator, Alert, KeyboardAvoidingView e Platform  
    ​Ferramentas de Desenvolvimento, Controle de Versao e Documentacao
    ​Visual Studio Code (VS Code) e terminal integrado
    ​Git e GitHub (controle de versao, commits, push/pull e hospedagem do repositorio)
    ​Markdown (README.md) para documentacao do projeto
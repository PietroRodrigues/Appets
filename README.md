# APPets

[![CI](https://github.com/PietroRodrigues/Appets/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/PietroRodrigues/Appets/actions/workflows/ci.yml)

Aplicativo mobile desenvolvido em **Flutter e Dart** para conectar pessoas interessadas em adoção de animais e facilitar a divulgação de pets perdidos. O projeto reúne publicação de anúncios, busca, filtros, favoritos e contato com responsáveis.

**Aplicativo:** [APPets na Google Play](https://play.google.com/store/apps/details?id=com.pietrorodriguesdev.appets)

## Demonstração

<!-- MÍDIA:
- inserir aqui um GIF ou vídeo curto em docs/media/appets-demo.gif, mostrando navegação pelo feed, filtros, detalhes do pet e publicação de um anúncio.
Depois de enviar os arquivos para docs/media/, remova somente os delimitadores HTML que envolvem a galeria abaixo para exibi-la.
-->
<!--
<p align="center">
  <img src="docs/media/appets-demo.gif" alt="Demonstração do APPets" width="680">
</p>
-->

### Capturas de tela

<!-- MÍDIA:
- inserir aqui uma captura da tela inicial/feed em docs/media/appets-home.png.
- inserir capturas adicionais em docs/media/ para Login/Cadastro, Detalhes do Pet e Perfil, se forem úteis para avaliar os fluxos.
Depois de enviar os arquivos para docs/media/, remova somente os delimitadores HTML que envolvem a galeria abaixo para exibi-la.
-->
<!--
<p align="center">
  <img src="docs/media/appets-home.png" alt="Tela inicial do APPets" width="220">
  <img src="docs/media/appets-login.png" alt="Tela de login do APPets" width="220">
  <img src="docs/media/appets-cadastro.png" alt="Tela de cadastro do APPets" width="220">
</p>

<p align="center">
  <img src="docs/media/appets-detalhes-pet.png" alt="Detalhes do pet no APPets" width="340">
  <img src="docs/media/appets-perfil.png" alt="Perfil do APPets" width="340">
</p>
-->

## Funcionalidades

- **Feed de animais:** publicações organizadas em cards e carregadas por paginação.
- **Busca:** pesquisa por palavras no nome e na descrição, com normalização de texto.
- **Filtros:** combinação de tipo de publicação, espécie, gênero e faixa etária.
- **Detalhes do pet:** galeria de imagens, informações, localização e contato.
- **Publicações:** criação, edição e gerenciamento de anúncios de adoção ou animais perdidos.
- **Favoritos:** armazenamento e recuperação das publicações selecionadas.
- **Conta e perfil:** autenticação, edição de dados, foto de perfil e configurações.
- **Contato e compartilhamento:** abertura do WhatsApp e compartilhamento de anúncios.

## Tecnologias

| Tecnologia | Responsabilidade |
|---|---|
| Flutter / Dart | Interface e lógica da aplicação mobile |
| Firebase Authentication | Cadastro e autenticação por e-mail/senha e Google |
| Cloud Firestore | Persistência de usuários, pets, favoritos e publicações |
| Firebase Storage | Armazenamento de imagens |
| Google Sign-In | Autenticação com conta Google |
| image_picker | Seleção de imagens no dispositivo |
| flutter_image_compress | Compressão de imagens antes do upload |
| cached_network_image | Exibição e cache de imagens remotas |
| fake_cloud_firestore | Testes de serviços que acessam Firestore |
| firebase_auth_mocks | Testes de fluxos de autenticação |

## Arquitetura e organização

O código está organizado por responsabilidade:

```text
lib/
├── core/
│   ├── services/       # Autenticação, Firestore, Storage e serviços de domínio
│   ├── utils/          # Busca, filtros, tokens, validações e utilitários
│   ├── routes/         # Rotas e navegação
│   ├── theme/          # Tema e identidade visual
│   └── ...
├── models/             # Modelos Pet e UserModel
├── screens/            # Telas e fluxos da aplicação
├── widgets/            # Componentes reutilizáveis por contexto
├── app.dart            # Configuração principal do aplicativo
└── main.dart           # Ponto de entrada
```

A separação entre telas, widgets, modelos, serviços e utilitários mantém a interface desacoplada das operações de autenticação, persistência e tratamento de dados.

## Decisões técnicas e desafios

### Modelagem de dados

- **users/{uid}:** documento do usuário identificado pelo UID do Firebase Authentication. Armazena dados de perfil, favoritos e IDs das publicações.
- **pets/{petId}:** documento da publicação, com proprietário, informações do animal, imagens, tipo de publicação, data de criação e tokens usados na busca e nos filtros.
- **blocks/{blockId}:** registros de bloqueio associados ao usuário que realizou a ação.
- **reports/{reportId}:** denúncias de conteúdo, com criação vinculada ao usuário autenticado.

Os modelos `UserModel` e `Pet` concentram a conversão entre objetos Dart e documentos do Firestore.

### Feed, paginação e busca

- O feed utiliza páginas de **10 documentos** ordenadas por `createdAt`, com `startAfterDocument` para buscar a próxima página.
- A consulta solicita um item adicional para identificar se existe uma próxima página.
- A busca usa `searchTokens` armazenados no documento e consultas `arrayContainsAny`.
- Os filtros usam tokens normalizados em `specifications`. O Firestore faz um pré-filtro por união dos tokens; a aplicação aplica a combinação exata entre categorias no cliente.
- Os índices compostos necessários estão declarados em `firestore.indexes.json`.

### Imagens e armazenamento

- Fotos de pets são convertidas para WebP, com dimensão máxima de **1280 px** e meta de tamanho de aproximadamente **350 KB**.
- Avatares usam perfil reduzido de **256 px** e meta de aproximadamente **40 KB**.
- O Firebase Storage mantém imagens de pets e avatares em caminhos separados por proprietário.
- As regras de Storage limitam uploads a imagens de até 5 MB para pets e 1 MB para avatares.

### Segurança e regras

As regras do Firestore validam identidade do usuário, propriedade das publicações e tipos de campos. Denúncias podem ser criadas pelo próprio autor, mas não são legíveis pelo cliente. Bloqueios ficam restritos ao usuário que os criou. No Storage, a escrita e a exclusão exigem que o UID do caminho corresponda ao usuário autenticado.

As regras estão versionadas em `firestore.rules` e `storage.rules`. Elas devem ser revisadas junto com qualquer alteração no modelo de dados ou nos fluxos de publicação.

## Testes e qualidade

O projeto possui testes organizados em diferentes níveis:

- **Modelos:** conversão e comportamento dos dados de pets.
- **Utilitários:** busca, tokens, filtros, validações e tratamento offline.
- **Serviços:** autenticação, Firestore, Storage, favoritos, publicações e conectividade.
- **Telas e widgets:** fluxos de autenticação, Home, detalhes, perfil, filtros e componentes reutilizáveis.

A pipeline do GitHub Actions executa:

```bash
flutter pub get
flutter analyze
flutter test
```

O badge no início do README acompanha o resultado do workflow. A pipeline valida análise estática e testes automatizados; não representa, por si só, um teste de publicação nas lojas ou uma validação de todos os serviços remotos em produção.

## Executar localmente

Requisitos:

- Flutter SDK compatível com o projeto (`pubspec.yaml` declara Dart `^3.12.0`).
- Android Studio ou outro ambiente configurado para executar Flutter.
- Projeto Firebase configurado para a plataforma de execução.

Comandos:

```bash
flutter pub get
flutter analyze
flutter test
flutter run
```

A configuração de Firebase e as regras de backend devem corresponder ao projeto utilizado no ambiente local. Não publique arquivos de credenciais ou configurações privadas no repositório.

## Meu papel e aprendizados

Minha atuação no projeto começou pela construção da interface Flutter, organização da navegação e desenvolvimento de componentes reutilizáveis. A evolução do aplicativo também envolveu integração com Firebase, serviços de dados, regras de acesso, tratamento de imagens e testes automatizados.

Principais aprendizados técnicos:

- Separar interface, modelos e serviços facilita a manutenção e os testes de aplicações Flutter.
- Paginação, índices e tokens de busca precisam ser planejados em conjunto com o modelo de dados do Firestore.
- Regras de segurança do Firebase devem refletir as responsabilidades e permissões previstas nos fluxos da aplicação.

## Próximos passos

- Manter documentação e regras sincronizadas com a evolução do modelo de dados.
- Ampliar a cobertura de testes para fluxos integrados e cenários de falha.
- Registrar demonstrações visuais dos principais fluxos do aplicativo.

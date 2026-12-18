# Marvel HQ · catálogo em Flutter

Projeto legado em Dart e Flutter com catálogo, detalhes e carrinho. O [pubspec](marvel_hq-master/pubspec.yaml) exige Dart a partir de 2.7 e abaixo de 3.0. Escolha uma versão do Flutter com SDK compatível.

## No terminal

Na raiz do repositório, execute os comandos abaixo.

```sh
cd marvel_hq-master
flutter --version
flutter pub get
flutter analyze
# Com dispositivo configurado e serviços disponíveis
flutter run
```

## Notas de desenvolvimento

Acompanhe um item de `lib/services/api.dart` até `lib/model/comic.dart`, depois passe por `lib/controller/comicsController.dart` e `lib/view/details.dart`. Se o título aparecer na lista mas faltar no detalhe, confira o objeto recebido pela tela antes de repetir a chamada HTTP.

As versões de Firebase e HTTP são antigas. Verifique a disponibilidade dos serviços e use credenciais próprias de desenvolvimento. Não inclua chaves em commits.

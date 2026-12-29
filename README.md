# Birdle 🟩🟨

Um pequeno jogo de palavras inspirado no **Wordle**, desenvolvido com Flutter como parte dos estudos da trilha oficial de aprendizado do Flutter.

O projeto apresenta um jogo no qual o jogador tenta descobrir uma palavra de cinco letras em até cinco tentativas. As tentativas são exibidas em uma grade de blocos, e as cores indicam o resultado de cada letra.

## 🎯 Objetivo do projeto

Praticar os fundamentos de construção de interfaces com Flutter, desde a composição de widgets até a atualização visual da tela conforme o usuário interage com o jogo.

## ✨ Conceitos praticados

- **Widgets e widget tree:** composição da interface a partir de widgets menores.
- **Layout:** organização dos elementos com widgets como `Row`, `Column`, `Center`, `Padding` e `Expanded`.
- **Entrada de dados:** captura de tentativas com `TextField` e `TextEditingController`.
- **Callbacks:** comunicação entre componentes por funções, como o envio de uma tentativa.
- **Estado:** uso de `StatefulWidget` e `setState()` para atualizar a grade após uma tentativa.
- **Lógica do jogo:** uso da classe `Game` e dos modelos `Word` e `Letter` para registrar e avaliar tentativas.
- **Feedback visual:** indicação do resultado das letras por cores.
- **Animações implícitas:** uso de `AnimatedContainer` para animar mudanças visuais dos blocos.
- **Hot reload e DevTools:** ferramentas de desenvolvimento e depuração do Flutter.

## 🧩 Como funciona

1. O jogador digita uma tentativa de cinco letras.
2. A tentativa é enviada para a lógica do jogo.
3. As letras aparecem nos blocos da grade.
4. A cor de cada bloco indica o resultado:
   - 🟩 **Verde:** letra correta na posição correta.
   - 🟨 **Amarelo:** letra presente na palavra, mas em outra posição.
   - ⬜ **Cinza:** letra que não aparece na palavra.
5. O jogo permite até cinco tentativas por rodada.
6. As alterações na grade são refletidas na interface.

A lógica do jogo fica separada da interface, no arquivo `lib/game.dart`. A lista de palavras fornecida pelo tutorial é apenas uma pequena amostra para fins didáticos.

> Este repositório é um projeto de aprendizado baseado no tutorial do Flutter. O foco é praticar a construção da interface e os fundamentos de interação e estado, não reproduzir todos os recursos de um jogo comercial.

## 🛠️ Tecnologias

- [Flutter](https://flutter.dev/)
- [Dart](https://dart.dev/)
- [`material_ui`](https://pub.dev/packages/material_ui) — widgets de interface usados no tutorial.

## ▶️ Como executar

Certifique-se de ter o Flutter instalado e configurado. Na pasta do projeto, execute:

```bash
flutter pub get
flutter run
```

## 📚 Referência

Projeto desenvolvido acompanhando a trilha oficial de aprendizado do Flutter:

- [Flutter Tutorial — Create an app](https://docs.flutter.dev/learn/pathway/tutorial/create-an-app)
- [Widget fundamentals](https://docs.flutter.dev/learn/pathway/tutorial/widget-fundamentals)
- [Layout widgets on a screen](https://docs.flutter.dev/learn/pathway/tutorial/layout)
- [Handle user input](https://docs.flutter.dev/learn/pathway/tutorial/user-input)
- [Learn about stateful widgets](https://docs.flutter.dev/learn/pathway/tutorial/stateful-widget)
- [Add implicit animations](https://docs.flutter.dev/learn/pathway/tutorial/implicit-animations)

---

Projeto educacional desenvolvido para praticar Flutter e Dart.

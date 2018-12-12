## Objetivos
- Suportar todos os alfabetos e simbolos
- Criptografia bi-direcional

## Instalação & Uso
Encrypta está em várias linguagens de programação. Veja [este link](https://github.com/jipacoding/encrypta/wiki/Linguagens-de-Programa%C3%A7%C3%A3o) para ver-las.

## Algoritmo
A Encrypta é baseda na [Cifra de César](https://pt.wikipedia.org/wiki/Cifra_de_C%C3%A9sar), mas o modo padrão dela não é seguro 😓.

* ### Qual a diferença?
  * ### Deslocamento Aleatório
    Ao invés de usar um alfabeto plano para o deslocamento (abcde...), a Encrypta usa uma lista de 65 caractéres. Você pode gerar outro quando quiser. Essa lista é chamada de Kutter .


  * ### Suporta todos os alfabetos e símbolos
    A EncryptaEngine usa a codificação base64. Ela converte os caractéres em representação modo-texto. Isso é, a EncryptaEngine suporta chinês, russo, emojis etc.

  * ### Rotação
    Você pode definir o índice de rotação, trocando a ordem do Kutter. Essa opção não faz muita difereça 🤷‍♂️

  * ### Segurança Extra
    O primeiro passo é criptografar o texto com o Kutter definido. Com `passos = 2`, há uma segunda criptografia, mas usando o reverso de Kutter/String.




## Contribuir
Você pode ajudar este projeto reportando bugs e/ou enviando pull requests.


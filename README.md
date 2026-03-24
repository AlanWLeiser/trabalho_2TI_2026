# React Trunfo
> Objetivo: Desenvolver um jogo de cartas interativo no estilo "Super Trunfo" utilizando React, Vite e TypeScript (ou JavaScript Moderno).
>
>Tema: Livre! Você pode criar um Deck sobre Jogadores de Futebol, Cantores(as) Pop, Filmes, Séries, Personagens de Anime, Carros, etc.

## 1. Estrutura de Dados (O Deck)
- Antes de criar a tela, você precisa criar as suas cartas. Crie um Array de Objetos contendo pelo menos 10 cartas.
- Você deve criar 4 atributos **além** do nome e imagem
- Cada carta deve obrigatoriamente ter a seguinte estrutura (adapte os nomes dos atributos para o seu tema):

  - nome: String (Ex: "Lionel Messi" ou "Taylor Swift")
  - imagem: String (URL de uma imagem da internet)-
  - atributo1: Número (Ex: Gols, Grammys, Força)
  - atributo2: Número (Ex: Velocidade, Bilheteria, Agilidade)
  - atributo3: Número (Ex: Drible, Fãs, Magia)
  - raridade: String (Ex: "Comum", "Raro", "Lendário")

## 2. Requisitos Visuais da Página
- A sua aplicação não pode ser apenas uma tela branca. Ela deve conter uma interface organizada e **responsiva**.

  - Cabeçalho (Header): Título do seu jogo e um placar mostrando os pontos do Jogador 1 e do Jogador 2.

  - A Arena (Área Principal): Onde as cartas vão aparecer. Deve usar Flexbox ou CSS Grid para alinhar os elementos lado a lado.

  - O Card (Componente Visual): Cada carta deve ter um design claro. A imagem deve ficar no topo, seguida pelo nome e, abaixo, uma lista bem formatada com os 3 atributos e seus valores.

  - Painel de Ações: Botões para interagir com o jogo (ex: "Sortear Cartas", "Modo Galeria").

## 3. Os Modos da Aplicação
- O seu projeto deve conseguir exibir as cartas de duas formas diferentes.

  - Modo Galeria (Revisão de .map): Uma tela onde todas as 10 cartas do seu deck aparecem listadas de uma vez, lado a lado, como um catálogo.

  - Modo Duelo (Pesquisa de useState): A arena de batalha. A tela deve mostrar apenas duas cartas sorteadas do deck. Abaixo das cartas, deve existir um botão de "Sorteio" que, ao ser clicado, troca as cartas da tela.

Use essa função para sortear um número aleatório:
Parâmetros:
- `min`: número mínimo
- `max`: número máximo
  
```javascript
const randomNumber=(min:number,max:number)=> Math.round(Math.random() * (max - min) + min);
```

### Renderizando Lista de cartas

- No React, nós não usamos o `for` tradicional para desenhar listas na tela. Usamos o método `.map()`. 

#### Como usar no JSX:
- Abra chaves `{}` no meio do seu HTML, chama o array e usa o `.map()`. Para cada item, você retorna o componente que quer desenhar.

```tsx
{MEU_BARALHO.map((carta, index) => (
  <Card 
    key={index} // ⚠️ OBRIGATÓRIO: O React exige uma chave única para cada item de uma lista!
    nome={carta.nome}
    imagem={carta.imagem}
    atributo1={carta.atributo1}
    /* ...passe o resto das propriedades aqui */
  />
))}
```
- Parâmetros:

  - `carta`: É o objeto atual que a "máquina" está lendo no momento (contém o nome, imagem, etc).

  - `index`: É a posição do item no array (0, 1, 2...). Usamos isso na propriedade key para o React organizar a tela sem bugar.
 


> Missão de Pesquisa: Como você faz para a tela atualizar e mostrar cartas novas sem recarregar a página? Você precisará pesquisar e implementar o hook useState do React para guardar as "cartas atuais" da arena.

## 4. O Componente Card (Uso de Props)
- Você é proibido de escrever o HTML da carta repetidas vezes no seu código principal (App.tsx).

- Você deve criar um componente separado chamado <Card />.

- Esse componente deve receber as informações da carta (nome, imagem, atributos) através de Props.

## Critérios de Avaliação (Code Review)
- O professor avaliará o seu projeto com base nos seguintes critérios de um desenvolvedor Júnior:

  - Componentização (2,5 pontos): O código está organizado? O componente <Card /> foi criado em um arquivo separado e importado corretamente no App.tsx?

  - Uso Correto de Props (2,5 pontos): O componente <Card /> é reaproveitável? Ele recebe os dados corretamente através das propriedades em vez de ter dados fixos dentro dele?

  - Gerenciamento de Estado e Pesquisa (2,5 pontos): O aluno conseguiu pesquisar e aplicar o useState para fazer o "Modo Duelo" funcionar (botão que troca as cartas na tela de forma dinâmica)?

  - Interface e Estilização (2,5 pontos): O visual está agradável? O layout usa Flexbox/Grid para organizar a arena? Imagens não estão estouradas e o texto é legível?

> Dica de Mestre para a Turma:
> 
> 1. Comecem pelo mais fácil: montem o Array de Objetos com os dados do tema que vocês amam. 
>
>2. Depois, foquem em desenhar apenas uma carta usando HTML/CSS puro. 
>
> 3. Só depois de a carta estar bonita, transformem ela em um Componente React. Um passo de cada vez!

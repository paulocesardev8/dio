# 🧙‍♂️ Sistema de Heróis com Classes (JavaScript)

Este projeto demonstra o uso de **Programação Orientada a Objetos (POO)** em JavaScript para modelar heróis e seus diferentes tipos de ataque.

---

## 📌 Descrição

A classe `Heroi` representa um personagem com:

* 🏷️ Nome
* 🎂 Idade
* ⚔️ Tipo (classe do herói)

Cada tipo de herói possui um **estilo de ataque específico**, definido dentro do método `atacar()`.

---

## 🧠 Conceitos Aplicados

* Classes (`class`)
* Construtor (`constructor`)
* Encapsulamento básico
* Estruturas condicionais (`if/else`)
* Template literals

---

## ⚙️ Estrutura da Classe

### 📦 Atributos

| Atributo | Tipo   | Descrição                  |
| -------- | ------ | -------------------------- |
| nome     | string | Nome do herói              |
| idade    | number | Idade do herói             |
| tipo     | string | Classe do herói (ex: mago) |

---

### ⚔️ Método: `atacar()`

Define o tipo de ataque com base na classe do herói:

| Tipo      | Ataque              |
| --------- | ------------------- |
| mago      | usou magia          |
| guerreiro | usou espada         |
| monge     | usou artes marciais |
| ninja     | usou shuriken       |
| outro     | ataque desconhecido |

---

## 💻 Código

```javascript id="hero-class"
class Heroi {
    constructor(nome, idade, tipo) {
        this.nome = nome;
        this.idade = idade;
        this.tipo = tipo;
    }

    atacar() {
        let ataque;
        if (this.tipo === 'mago') {
            ataque = 'usou magia';
        } else if (this.tipo === 'guerreiro') {
            ataque = 'usou espada';
        } else if (this.tipo === 'monge') {
            ataque = 'usou artes marciais';
        } else if (this.tipo === 'ninja') {
            ataque = 'usou shuriken';
        } else {
            ataque = 'realizou um ataque desconhecido';
        }

        console.log(`O ${this.tipo} atacou usando ${ataque}`);
    }
}
```

---

## ▶️ Exemplo de Uso

```javascript id="example-usage"
const heroi1 = new Heroi("Arcanjo", 120, "mago");
const heroi2 = new Heroi("Thor", 35, "guerreiro");
const heroi3 = new Heroi("Lee", 28, "monge");
const heroi4 = new Heroi("Ryu", 30, "ninja");

heroi1.atacar();
heroi2.atacar();
heroi3.atacar();
heroi4.atacar();
```

---

## 🚀 Como Executar

1. Instale o Node.js (se necessário)
2. Salve o arquivo como `heroi.js`
3. Execute no terminal:

```bash id="run-command"
node heroi.js
```

---

## 🧩 Possíveis Melhorias

* [ ] Substituir `if/else` por `switch`
* [ ] Criar novos tipos de heróis
* [ ] Adicionar sistema de habilidades
* [ ] Implementar herança (`extends`)
* [ ] Criar interface interativa (CLI ou Web)

---

## 📌 Observações Técnicas

* Código simples e didático para aprendizado de POO
* Fácil expansão para jogos ou simulações
* Pode ser integrado com APIs ou front-end futuramente

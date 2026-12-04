# 🌱 A Fazenda do Mago

<div align="center">

**Plante. Cuide da fazenda. Complete a missão. Libere a música.**

Um pequeno jogo 2D desenvolvido em Godot como projeto da disciplina de Projeto Integrador.

![Godot](https://img.shields.io/badge/Engine-Godot-478cbf?style=for-the-badge&logo=godot-engine&logoColor=white)
![Status](https://img.shields.io/badge/Status-Projeto%20acadêmico-7cb342?style=for-the-badge)
![Gênero](https://img.shields.io/badge/Gênero-Fazenda%20%7C%20Aventura-8d6e63?style=for-the-badge)

</div>

## ✨ Sobre o jogo

Em uma pequena fazenda, o personagem deseja ouvir música no toca-discos da casa. O problema é que o mago-fazendeiro cobra **50 centavos** para liberar o aparelho — e o personagem não tem esse dinheiro.

Como alternativa, o mago oferece uma missão: **plantar 50 cenouras**. Ao cumprir o desafio, o toca-discos é liberado e a recompensa musical finalmente pode começar!

Para plantar, é preciso explorar a casa, pegar sementes na gaveta e encontrar terrenos válidos na área externa. Cada cenoura plantada ajuda a aumentar a pontuação e aproxima o jogador do objetivo.

## 🎮 Como jogar

| Ação | Tecla |
| --- | --- |
| Andar | `W` `A` `S` `D` |
| Correr | Segure `Shift` enquanto se movimenta |
| Interagir | `F` |
| Plantar cenouras | `F`, em um local válido |

A tecla `F` pode ser usada para conversar com o mago, interagir com o toca-discos, abrir a gaveta de sementes e plantar cenouras.

> 💡 Dica: quando as sementes acabarem, volte para dentro da casa e interaja com a gaveta para pegar mais.

## 🥕 Objetivo

1. Explore a fazenda e entre na casa.
2. Converse com o mago-fazendeiro.
3. Pegue sementes na gaveta.
4. Plante cenouras apenas nos locais permitidos.
5. Alcance **50 cenouras plantadas**.
6. Volte ao toca-discos e aproveite a recompensa!

## 🖼️ Imagens do projeto

<div align="center">

### Área externa da fazenda

<img src="Imagens/CenaPrincipal.png" alt="Cena principal: área externa da fazenda" width="85%">

### Interior da casa

<img src="Imagens/Casa.png" alt="Interior da casa com o mago e o toca-discos" width="85%">

### O personagem em movimento

<img src="Imagens/Correndo.png" alt="Personagem correndo pela fazenda" width="85%">

</div>

## 🛠️ Tecnologias

- **Godot Engine**
- **GDScript**
- Arte e recursos 2D para criação do ambiente, personagem e elementos da fazenda

## 🎓 Contexto acadêmico

Este projeto foi desenvolvido em pouco tempo como trabalho da disciplina de **Projeto Integrador** do ensino médio, no:

**Instituto Federal do Piauí — Campus Corrente**

O objetivo foi colocar em prática conceitos de desenvolvimento de jogos, programação, criação de fases, interação com objetos e organização de um projeto completo.

## 🚀 Como executar

A forma mais simples de jogar é baixar o executável correspondente ao seu sistema operacional na página de [Releases](https://github.com/IanSouzaVL/PROAGRUPAR-Integrador/releases).

### 🪟 Windows

1. Acesse a [página de Releases](https://github.com/IanSouzaVL/PROAGRUPAR-Integrador/releases).
2. Baixe o arquivo `MagoArretado.exe`.
3. Extraia os arquivos, caso o download esteja compactado.
4. Execute o arquivo `MagoArretado.exe`.

### 🐧 Linux

1. Acesse a [página de Releases](https://github.com/IanSouzaVL/PROAGRUPAR-Integrador/releases).
2. Baixe o arquivo `MagoArretado.x86_64`.
3. Extraia os arquivos, caso necessário.
4. Dê permissão de execução ao arquivo:

   ```bash
   chmod +x MagoArretado.x86_64
   ```

5. Execute-o pelo terminal:

   ```bash
   ./MagoArretado.x86_64
   ```

> O arquivo Linux da Release chama-se `MagoArretado.x86_64`. O prefixo `./` informa ao terminal que o executável está na pasta atual. Se você renomear o arquivo ou salvá-lo com outro nome, substitua `MagoArretado.x86_64` pelo novo nome nos dois comandos.

> ⚠️ Os executáveis disponibilizados foram gerados para sistemas **64-bit**. A compatibilidade com sistemas **32-bit não é garantida**.

### 🧑‍💻 Executar pela Godot

Se quiser abrir o projeto-fonte, instale a [Godot Engine](https://godotengine.org/), importe o arquivo `project.godot` e execute a cena principal pelo botão **Play**.

---

<div align="center">

🌾 **Boa colheita e boa música!** 🎵

</div>

<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/tbip-light.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/tbip-dark.svg">
    <img alt="Tbip" src="docs/tbip-dark.svg" width="120">
  </picture>
</p>

<p align="left"><strong>Turning Bits Into Products</strong></p>

# Controller Test

[![Downloads](https://img.shields.io/github/downloads/tbipsoft/controller-test/total)](https://github.com/tbipsoft/controller-test/releases)

Mostra na tela, em tempo real, tudo o que o controle do aparelho envia: cada botão, os gatilhos, os
dois analógicos e as teclas de volume. Ótimo para descobrir se algum botão está falhando ou se um
analógico tem folga ou não chega até o fim. Substitui o `Controller Tester` do dArkOS, que só mostra
números.

| R36S | RG52 Mini |
|---|---|
| <img src="docs/previews/R36s-controller.png" alt="Controller Test no R36S" height="240"> | <img src="docs/previews/rg52-mini-controller.png" alt="Controller Test no RG52 Mini" height="240"> |

## ⚠️ Como sair (importante)

Como o app testa todos os botões, nenhum botão sozinho fecha a tela. **Segure por 1 segundo a
combinação mostrada no rodapé:**

| Aparelho | Para sair |
|---|---|
| RG52 Mini, RG43 Pro, RG353M, RG353V, RG503, RK2023, RGB30, RGB20 Pro, MiniLoong | **START + HOME** |
| R36S, RGB10, A10 Mini e outros | **START + SELECT** |

Uma barra verde enche enquanto você segura; se soltar antes, nada acontece. Se mesmo assim o app não
fechar, segure o botão de energia para desligar o aparelho e nos avise (veja abaixo como).

## 🎮 Aparelhos

Funciona nos aparelhos com dArkOS da tabela acima. O app reconhece o modelo sozinho e só mostra os
controles que ele tem. Aparelhos não reconhecidos usam um desenho genérico.

## 📥 Como instalar

1. Abra a página da [última versão](https://github.com/tbipsoft/controller-test/releases/latest)
   (no GitHub, é o link **Releases** na coluna da direita).
2. Em **Assets**, baixe o arquivo `controller-test.tar.gz` e extraia. Dentro estão:
   - `controller-test`: o programa;
   - `Controller Test.sh`: o script que abre o programa pelo menu;
   - `LICENSE` e `OFL-*.txt`: as licenças do app e das fontes (não precisam ir para o cartão).
3. Coloque o cartão microSD no computador. Na raiz dele, abra a pasta `roms/tools`, crie
   dentro dela uma pasta `Tbip` (se ainda não existir) e copie o programa e o script para lá.
4. Devolva o cartão ao aparelho e ligue. Abra o menu do sistema (geralmente pelo botão
   **Start**) e vá em **Options → Tools**. Se deu tudo certo, aparece a pasta **Tbip** com o
   **Controller Test** dentro.

## 🖥️ A tela

- **O aparelho desenhado de frente:** o que está **apertado** fica na cor de destaque e o que **já foi
  testado** fica verde. No fim, você vê de relance o que falta testar.
- **Gatilhos (L2/R2):** barra com a porcentagem. Contam como testados ao chegar a 90 %.
- **Analógicos:** a posição ao vivo e pontos verdes mostrando até onde cada direção já chegou. Um
  contorno redondo e completo indica um analógico bom; falhas no contorno indicam zona morta ou
  mecânica torta. O clique dos analógicos é L3/R3.
- **Contador (ex.: `14/26`):** quantos itens já foram testados.
- **Registro de eventos:** a lista de tudo o que foi apertado. Itens em laranja são botões que o
  aparelho enviou, mas que o sistema não sabe o nome.
- **Volume (VOL − / +):** acende se o sistema entregar essas teclas ao app.

🔔 Com o aparelho conectado à internet, o app avisa quando houver uma **versão nova**. Por enquanto a
atualização é manual: baixe a versão nova e substitua os arquivos na pasta `Tbip`, como em
[Como instalar](#-como-instalar).

## 💬 Encontrou um problema ou tem uma sugestão?

Se algo não funcionou no seu aparelho ou você tem uma ideia para melhorar o app,
[abra uma issue](https://github.com/tbipsoft/controller-test/issues) ou mande um e-mail para
[tbipsoft@gmail.com](mailto:tbipsoft@gmail.com). Ao relatar uma falha, diga o
modelo do aparelho, a versão do app e, se possível, o que aparece em `/tmp/controller-test.log`.

Também aceitamos sugestões de **novos apps**: conte o que você gostaria de ter no seu aparelho.

---

Ferramentas open source para consoles portáteis com dArkOS

A **Tbip** (*Turning Bits Into Products*, ou "transformando bits em produtos") desenvolve ferramentas **open source** para o [dArkOS](https://github.com/christianhaitian/dArkOS), sistema usado em consoles portáteis de jogos. Nosso objetivo é substituir telas de terminal e scripts por interfaces gráficas claras, feitas para usar com os botões do próprio aparelho.

Todas as ferramentas são escritas em **Rust** e usam **SDL2**. Elas identificam o aparelho automaticamente, mostram apenas o que ele possui e adaptam o layout à tela.

## 🔓 Open source

Nossos projetos são distribuídos sob a **licença MIT**. Você pode usar, estudar, modificar e redistribuir o código, inclusive em outros projetos, desde que mantenha o aviso de copyright e a licença.

🛠️ Quer compilar, testar ou fazer um fork? O [guia de desenvolvimento](docs/desenvolvimento.md) explica como o app funciona por dentro.

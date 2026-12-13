# FNaF 1 3D — movimento livre

Jogo de terror em 3D que roda direto no navegador, em **um único arquivo** (`fnaf-1-3D.html`). Você é o vigia noturno de uma pizzaria com animatrônicos que se mexem quando ninguém está olhando. Sobreviva até as 6 da manhã.

Funciona no **celular (toque)** e no **PC (teclado e mouse)**, tem **multiplayer cooperativo de até 5 jogadores** e também pode ser instalado como **APK (Android)** ou **EXE (Windows)**.

> Projeto de fã, sem fins lucrativos e sem ligação com os criadores de nenhuma franquia. Todos os personagens, nomes e gráficos são originais.

## Links

| O quê | Endereço |
|---|---|
| 🎮 Jogar no navegador | https://miguelbelardt.github.io/Fnaf-1-3D-movimento-livre/fnaf-1-3D.html |
| 🔄 Só atualizar o jogo (abre a versão mais nova) | https://miguelbelardt.github.io/Fnaf-1-3D-movimento-livre/atualizador.html |
| 📱 Baixar o APK (Android) | https://github.com/miguelbelardt/Fnaf-1-3D-movimento-livre/releases/latest/download/FNaF-1-3D.apk |
| 💻 Baixar o EXE (Windows) | https://github.com/miguelbelardt/Fnaf-1-3D-movimento-livre/releases/latest/download/FNaF-1-3D.exe |
| 📦 Todas as versões (Releases) | https://github.com/miguelbelardt/Fnaf-1-3D-movimento-livre/releases |
| ⚙ Gerar APK/EXE (Actions) | https://github.com/miguelbelardt/Fnaf-1-3D-movimento-livre/actions |
| 💬 Relatar problemas (issues) | https://github.com/miguelbelardt/Fnaf-1-3D-movimento-livre/issues |

## Como jogar

Abra o jogo e toque/clique em **COMEÇAR**.

1. Entre na pizzaria pelas portas de vidro.
2. Vá até o **gerador** e segure **E** para ligar a energia.
3. Chegue ao escritório, vigie as câmeras e controle as portas e as luzes.
4. Aguente até as **6 AM** e saia pela porta do saguão.

### Controles

| Ação | PC (padrão) | Celular |
|---|---|---|
| Andar | WASD | Joystick |
| Olhar | Mouse | Arrastar a tela |
| Correr (gasta fôlego) | Shift | Botão RUN |
| Interagir | E ou clique (segurar: luz e gerador) | Botão E |
| Lanterna | F | Botão F |
| Câmeras | Espaço | Botão CAM |
| Trocar perspectiva | F5 | Botão 👁 |
| Câmera 360° | V | Botão 360° |
| Configurações | Esc | Botão ⚙ |

O jogo **detecta sozinho** se você está usando toque ou teclado e mouse. Para forçar um modo, use `?touch=1` ou `?touch=0` na URL.

### Perspectivas e câmera 360°

- **F5 / 👁** alterna entre primeira pessoa, terceira pessoa (atrás) e terceira pessoa (frente).
- **360° / V** liga uma câmera livre que gira em volta do personagem. Ao desligar, você volta para a perspectiva em que estava.
- No 360° o personagem vira para onde anda; com a lanterna ligada, ele olha para onde a câmera olha.

### Teclas configuráveis

Em **⚙ → ⌨ CONFIGURAR TECLAS** (PC) você troca qualquer tecla. Também dá para ajustar sensibilidade, campo de visão, volume e resolução.

## Os animatrônicos

- **Barão**: só anda quando você não olha para ele (e sempre, se a energia acabar).
- **Zig**: é atraído pela luz; com a lanterna ligada ele fica mais rápido.
- **Pipoca**: fica mais rápida com barulho (correr, ligar o gerador).
- **Rex**: fica furioso no Pirate Cove. Vigie a câmera 1C e, quando ele correr, feche a porta. Apontar a lanterna para ele o deixa mais lento.

Porta fechada faz Barão, Zig e Pipoca desistirem e se afastarem por um tempo.

## Lanterna e pilhas

A lanterna gasta bateria e ilumina um cone à frente do personagem (a luz sai da mão dele em terceira pessoa). Há poucas pilhas espalhadas pelo mapa (cada uma recarrega 45%). Alguns objetos e sinais refletem a luz da lanterna; quase nada brilha sozinho no escuro.

## Perfil

Em **👤 PERFIL**, no menu, você escolhe:

- **Nome** e **imagem** (um dos animatrônicos ou uma foto do seu aparelho).
- **Skin do personagem**: pele, camisa, calça e acessório. Além das cores prontas, cada parte tem **cor livre** (qualquer cor).
- **Conta Google** (opcional, só no site): guarda apenas nome e foto, nunca o e-mail.

O perfil aparece para os outros jogadores da sala.

### Login com Google (opcional)

O login exige um *Client ID* do Google. Criar é **gratuito**:

1. Entre em https://console.cloud.google.com e crie um projeto.
2. Em **APIs e serviços → Tela de permissão OAuth**, escolha "Externo" e preencha nome do app e seu e-mail.
3. Em **Credenciais → Criar credenciais → ID do cliente OAuth → Aplicativo da Web**, adicione `https://miguelbelardt.github.io` em "Origens JavaScript autorizadas".
4. Copie o Client ID e cole em `GOOGLE_CLIENT_ID` no `fnaf-1-3D.html`, ou no campo do perfil dentro do jogo.

Não funciona no APK nem no EXE.

## Salvar e levar o progresso

O progresso (noite, melhor noite, perfil e configurações) fica salvo **no aparelho e no app em que você jogou** — o navegador, o APK e o EXE guardam separado. Para mover de um para outro, use **⚙ → 💾 EXPORTAR / IMPORTAR PROGRESSO**: copie o código gerado (`FN1.…`) e cole no outro lado.

## Multiplayer (até 5 jogadores)

1. No menu, abra **👥 MULTIPLAYER**.
2. Uma pessoa **cria a sala** e define o máximo de jogadores (2 a 5).
3. Ela passa o **código** (4 letras) ou o **link** (`?sala=CODIGO`).
4. Quando todos entrarem, o host fecha a janela e toca em **▶ COMEÇAR**.

Regras da sala:

- A sala joga a **noite do host**. Quem ainda **não chegou nessa noite** não consegue entrar.
- Quem entra no meio de uma noite em andamento espera a próxima.
- O host pode expulsar jogadores e passar o comando para outro; se o host sair, a sala passa para outra pessoa.
- Todos jogam o mesmo mapa; o host controla relógio, energia, portas e robôs. Quem é pego vira espectador.

**Observações**
- A conexão é direta entre os aparelhos (WebRTC via [PeerJS](https://peerjs.com/)); é preciso internet.
- Em algumas redes (dados móveis, Wi-Fi corporativo) a conexão pode falhar.

## Atualizações

O jogo verifica sozinho se há versão nova e mostra um botão no menu:

- **No navegador:** "🔄 NOVA VERSÃO — ATUALIZAR" recarrega o jogo.
- **No APK/EXE:** o mesmo botão faz uma **atualização rápida**: baixa só o arquivo do jogo (uns 250 KB), guarda no app e reinicia — **sem reinstalar nada**. Se a versão nova não iniciar, o app volta sozinho para a versão que veio instalada. Abaixo do botão há o link "ou baixar o app completo", que baixa o APK/EXE inteiro (só é necessário se o próprio app, e não o jogo, mudar).
- Também existe o `atualizador.html`, que só busca a versão mais nova e abre o jogo no navegador.

A versão atual aparece no rodapé do menu e fica na constante `VERSION` do arquivo.

## Gerar o APK e o EXE

O arquivo `.github/workflows/build-apps.yml` faz tudo no GitHub Actions:

1. Roda sozinho sempre que o `fnaf-1-3D.html` é atualizado (ou manualmente em **Actions → Gerar APK e EXE → Run workflow**).
2. Compila o APK (Capacitor) e o EXE portátil (Electron). O app abre pelo `app-loader.html`, que decide entre o jogo que veio no app e a atualização rápida baixada.
3. Publica os dois na Release **jogo-atual**, com nomes fixos (`FNaF-1-3D.apk` e `FNaF-1-3D.exe`), que é de onde o botão de atualizar baixa.

O APK é assinado sempre com a chave `fnaf-chave.keystore` (na raiz do repositório), por isso cada APK novo instala **por cima** do anterior sem perder dados. Se um APK for gerado com outra chave, o Android mostra "conflito com pacote existente": exporte o progresso, desinstale o app uma vez e instale o novo.

> A chave é só de teste/uso pessoal. Se um dia publicar em loja, gere uma chave própria e guarde-a em segredo.

## Estrutura do repositório

```
fnaf-1-3D.html                    o jogo inteiro
atualizador.html                  abre a versão mais nova
app-loader.html                   porta de entrada do APK/EXE (atualização rápida)
assets/                           ícone e tela de abertura do APK/EXE (icon-only, icon-foreground,
                                  icon-background, splash, splash-dark)
fnaf-chave.keystore               chave de assinatura do APK
.github/workflows/build-apps.yml  gera APK e EXE e publica na Release
README.md
```

## Ícone e tela de abertura

Ficam na pasta `assets/`. Para trocar, substitua as imagens mantendo os nomes: `icon-only.png` (1024×1024), `icon-foreground.png` e `icon-background.png` (ícone adaptativo do Android), `splash.png` e `splash-dark.png` (2732×2732, desenho no centro). O workflow gera todos os tamanhos do APK e usa o `icon-only.png` também como ícone do EXE.

## Publicar no GitHub Pages

1. Envie os arquivos para a raiz do repositório.
2. Em **Settings → Pages**, escolha a branch principal e a pasta raiz.
3. Em **Settings → Actions → General → Workflow permissions**, marque "Read and write permissions" (necessário para publicar as Releases).

## Tecnologia

- [three.js](https://threejs.org/) r128 (CDN), iluminação por vértice e lanterna por shader.
- JavaScript puro, sem build para o jogo.
- [PeerJS](https://peerjs.com/) 1.5.4 (CDN) para o multiplayer.
- Capacitor (APK) e Electron (EXE) só no empacotamento.

## Contribuindo

Sugestões e correções são bem-vindas: abra uma issue ou um pull request. Mantenha o jogo em um único arquivo e use apenas personagens e recursos originais.

## Licença

Defina aqui a licença do projeto (por exemplo, MIT).

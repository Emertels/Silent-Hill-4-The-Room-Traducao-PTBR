# 📋 Changelog — Silent Hill 4: The Room (Tradução PT-BR)

Todas as alterações notáveis deste projeto são documentadas neste arquivo.

---

## [1.1.0] — 2026-12-25

### 🔧 Correções e Melhorias
- **Alinhamento da Tela de Configuração de Botões:** Em `message_common_eu.bin` (seção 3, slot `*_g`, entrada 39), o título foi encurtado de `Configuração dos botões` (23 caracteres) para **`Config. Botões`** (14 caracteres), seguindo o padrão do francês (`Config. Boutons`), eliminando a sobreposição com o indicador `1/3` e a seta `►`.
- **Adaptação de Mensagens Xbox → PC:** Em `message_common_eu.bin` (seção 3, slot `*_g`, entradas 252 e 297), `Disco rígido do Xbox` foi ajustado para **`Disco rígido do PC`** e `Não desligue o console Xbox.` para **`Não desligue o PC.`**.
- **Correção Ortográfica / Capitalização:** Em `message_common_eu.bin` (seção 3, slot `*_g`, entrada 28), `Deseja Descer?` foi ajustado para **`Deseja descer?`** (1 byte alterado, `0xBC` → `0x9C`).
- **Controle de Estilo Restaurado:** Em `message_common_eu.bin` (seção 3, slot `*_g`, entrada 293), o código `‹FFFB›` foi restaurado após `‹80›`, alinhando a assinatura de controles com os demais idiomas europeus originais sem afetar quebras de linha.
- **Espaçamento em Tags de Cor:** Em `message_home0_g.bin` (`[25]`, `[74]`, `[75]`), `message_forest0_g.bin` (`[69]`), `message_item_msg_g.bin` (`[56]`, `[127]`, `[150]`, `[249]`, `[333]`, `[364]`, `[365]`) e `message_memo_msg_g.bin` (`[47]`), corrigidos espaços ausentes ou duplicados ao redor das tags `‹FF01›`/`‹FF09›`/`‹FF00›` (ex.: `oPapel` → `o Papel`, `PegouTaco` → `Pegou Taco`, `Sagradasno` → `Sagradas no`) e adicionado ponto final em `Camisa do Prisioneiro.`.
- **Auditoria Completa e Paridade:** Os 11 arquivos editáveis passaram com 100% de paridade de entradas, páginas (`‹FFFF›`), alinhamento de 16 bits e *round-trip* byte a byte em comparação ao `Backup Original (Inglês).zip` (`snap_title.bin` opaco). Zero sobras de `Xbox`/alemão.
- **Pacote Final (`1.1.0`):** `Tradução PT-BR (Emerson Teles).zip` (`350.280` bytes · SHA-256 `782B18CE68352A5295974E9259ACC25F3C41A8CDEB4A26DA969E50D24BAF702C`).
- **Integridade Binária (`message_common_eu.bin`):** `95.146` bytes · SHA-256 `8F47B964C872738CFBC82D00B613B83D7168F329B621DF5D7282C589F975C6F2`.

---

## [1.0.0] — 2026-11-04

### ✨ Lançamento Inicial Canônico
- **Tradução Completa PT-BR:** Localização de 100% dos textos do jogo (menus, diálogos, legendas, inventário, armas, notas, diários e finais).
- **Correção Histórica das Páginas Duplas:** Correção definitiva no memorando da janela do Apartamento 302, mantendo suas duas páginas acessíveis e funcionais no jogo sem quebras.
- **Álbum de Recortes Formatado:** Revisão de quebras de linha e limites de largura em todos os documentos e jornais, eliminando o corte de caracteres nas bordas.
- **Tela de Título em Alta Resolução:** Gráfico inicial `snap_title.bin` adaptado e texturizado em português brasileiro.
- **Compatibilidade GOG v7:** Pacote estruturado e testado para máxima estabilidade na versão oficial digital GOG do PC.

---

# 📖 Mini Manual de Instalação, Configuração & Suporte

Este guia rápido reúne todas as orientações essenciais para instalar a tradução, configurar controles e resolver os problemas mais comuns do jogo no Windows moderno.

---

### 1. 📂 Instalação da Tradução Passo a Passo

1. Baixe o pacote oficial `Silent.Hill.4.The.Room.Traducao.PTBR.v1.1.0.zip` na aba **Releases**.
2. Abra o arquivo ZIP baixado.
3. Localize onde o seu **Silent Hill 4** está instalado no PC:
   * **Padrão GOG:** `C:\GOG Games\Silent Hill 4 The Room\`
   * *(Ou na pasta que contém o arquivo executável `SILENT HILL 4.exe`)*.
4. Arraste ou copie a pasta **`data`** do ZIP para dentro da pasta raiz do jogo.
5. Quando o Windows perguntar se deseja substituir os arquivos existentes, selecione **"Substituir os arquivos no destino"** (Sim para todos).
6. Pronto! A tradução já está ativa.

---

### 2. 🎮 Configuração Correta de Controle / Gamepad (Xbox e PlayStation)

O Silent Hill 4 no PC possui um utilitário de configuração chamado `SH4Config.exe` localizado na pasta raiz do jogo.

#### Para Controles Xbox (Series X|S, One, 360) e DualSense / PS4:
1. Abra o arquivo **`SH4Config.exe`** na pasta do jogo.
2. Na aba de botões, certifique-se de configurar o mapeamento conforme sua preferência ou use os perfis XInput pré-configurados do GOG.
3. **Dica para Analógicos:** Se o controle analógico girar a câmera ou mover o personagem de forma invertida, configure o tipo de controle para *Normal* ou inverta os eixos nas opções internas de controle do menu do jogo.
4. Salve as alterações clicando em **Save** ou **OK**.

---

### 3. ⚠️ Como resolver o erro: *"The game is not properly installed"*

Este é um erro clássico do instalador do GOG quando o jogo é movido de pasta ou executado em uma nova partição do Windows:

1. **Causa:** O executável do jogo procura pela chave de registro do GOG apontando para o caminho correto de instalação.
2. **Solução Rápida:**
   * Abra a pasta do jogo.
   * Execute o aplicativo **`sh4check.exe`** ou o verificador do GOG presente na pasta.
   * Se você usa o **GOG Galaxy**, vá no jogo, clique em **Opções (ao lado de Jogar) > Gerenciar Instalação > Verificar / Reparar**. Isso recria as chaves de registro automaticamente em menos de 10 segundos.
   * Alternativamente, certifique-se de executar o jogo como Administrador caso ele esteja instalado na pasta `Program Files (x86)`.

---

### 4. 📺 Resoluções de Tela & Widescreen

- No arquivo `SH4Config.exe`, você pode escolher a resolução nativa do seu monitor (ex: 1920x1080).
- Caso queira jogar em resoluções Ultra-Wide ou corrigir proporções de aspecto 16:9, você pode utilizar o patch de widescreen compatível (`Silent_Hill_4_PC_Fix.ini` ou ThirteenAG Widescreen Fix) mantendo a pasta `data/` traduzida intacta.

---

### 5. 🔄 Restauração dos Arquivos Originais (Backup)

* Se quiser voltar para o idioma inglês original a qualquer momento:
  1. Antes de colar a tradução, faça uma cópia de segurança dos 12 arquivos `.bin` da sua pasta `data/`.
  2. Para voltar ao original, basta recolocá-los na pasta `data/`, substituindo os arquivos da tradução.
  3. No **GOG Galaxy**, você também pode clicar em **Verificar / Reparar** para restaurar qualquer arquivo padrão do jogo.

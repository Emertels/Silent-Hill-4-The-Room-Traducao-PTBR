# 📋 Changelog — Silent Hill 4: The Room (Tradução PT-BR)

Todas as alterações notáveis deste projeto são documentadas neste arquivo.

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

1. Baixe o pacote oficial `Silent.Hill.4.The.Room.Traducao.PTBR.v1.0.0.zip` na aba **Releases**.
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

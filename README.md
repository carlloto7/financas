# Finanças — App de Gestão Financeira

App de finanças pessoais (você + esposa) e da agência de marketing. Roda direto no navegador, dá pra instalar como app no celular.

## 📦 O que tem nessa pasta

- `index.html` — o app inteiro
- `manifest.json` — config pra virar app instalável (PWA)
- `icon.svg` — ícone que aparece na tela inicial do celular
- `README.md` — este arquivo

## 🚀 Como colocar no ar (passo a passo)

### Parte 1: Subir os arquivos no GitHub

1. **Acesse** [github.com](https://github.com) e faça login.
2. **Crie um repositório novo:**
   - Clique no `+` no canto superior direito → **New repository**
   - Nome do repositório: `financas` (ou outro nome curto que preferir)
   - Marque como **Public** (precisa ser público pro GitHub Pages funcionar de graça)
   - Marque **Add a README file**
   - Clique em **Create repository**
3. **Faça upload dos arquivos:**
   - No repositório recém-criado, clique em **Add file** → **Upload files**
   - Arraste os arquivos `index.html`, `manifest.json` e `icon.svg` pra área de upload
   - Lá embaixo, clique em **Commit changes**

### Parte 2: Ativar o GitHub Pages

1. No seu repositório, vá em **Settings** (no menu do topo).
2. No menu da esquerda, clique em **Pages**.
3. Em **Source**, selecione **Deploy from a branch**.
4. Em **Branch**, escolha `main` e pasta `/ (root)`. Clique em **Save**.
5. Aguarde 1-2 minutos. A página vai recarregar e mostrar uma URL tipo:
   ```
   https://seu-usuario.github.io/financas/
   ```
6. **Pronto!** Acesse essa URL — seu app está no ar.

### Parte 3: Instalar como app no celular

**No Android (Chrome):**
1. Abra a URL no Chrome.
2. Toque no menu (`⋮`) → **Adicionar à tela inicial** (ou **Instalar app**).
3. Confirme. O ícone vai aparecer na tela inicial como qualquer outro app.

**No iPhone (Safari):**
1. Abra a URL no Safari (precisa ser Safari, não Chrome no iOS).
2. Toque no botão de compartilhar (quadrado com seta pra cima).
3. Role e toque em **Adicionar à Tela de Início**.
4. Confirme. Vai aparecer um ícone na tela inicial.

Pronto — você abre o "app" e ele rola em tela cheia, igualzinho um app baixado da loja.

## 💾 Como funcionam os dados

- Os dados ficam salvos **localmente, no navegador do celular** (no `localStorage`).
- **Cada dispositivo tem seus próprios dados** — o que você cadastrar no seu celular não vai automaticamente pro celular da sua esposa.
- Pra **sincronizar entre vocês**, use o **Exportar / Importar** na tela de Ajustes:
  - Você exporta um JSON, manda pra ela (WhatsApp, email…), e ela importa no celular dela.
  - Funciona bem se uma pessoa só cadastra e a outra só consulta. Se os dois forem cadastrar, fica meio chato sincronizar manualmente.

## 🔄 Quero algo mais avançado

Se mais pra frente vocês quiserem:
- **Sincronização automática entre celulares** — precisa adicionar um backend (Firebase é o caminho mais fácil e gratuito até certo limite)
- **App nativo de verdade** (na Play Store/App Store) — dá pra empacotar com Capacitor
- **Notificações de faturas atrasadas** — também precisa de backend ou service worker mais avançado

Me chame no Claude que eu evoluo o app.

## ⚠️ Problemas comuns

**"Tela branca quando abro o app"**
- Aguarde uns segundos na primeira vez (carregando bibliotecas do CDN)
- Se persistir, abra o console do navegador (F12) e veja se aparece algum erro
- Verifique se os 3 arquivos (`index.html`, `manifest.json`, `icon.svg`) estão na raiz do repositório

**"Não aparece a opção de instalar como app"**
- Funciona melhor no Chrome (Android) e Safari (iOS)
- Algumas versões antigas de navegador não suportam PWA
- O GitHub Pages precisa estar usando HTTPS (que é o padrão dele)

**"Perdi meus dados!"**
- O `localStorage` é por navegador. Se você limpou o cache/dados do navegador, perdeu.
- Sempre que cadastrar muita coisa, vai em Ajustes → Exportar e guarde o arquivo num email seguro.

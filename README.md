# Dimensão — lançador de dimensões

App companheiro (celular) dos apps Dimension nas TVs. PWA instalável,
pt-BR, Liquid Glass, mobile-first. De graça.

**Entrada obrigatória com a conta Dimension** (criar conta / entrar /
Google). Depois: hub com Levyra e Violet.Play, perfis únicos que valem
pra todos os apps, autorizar TV por código, Modo festa do Levyra
(pedir música + controle), aparelhos conectados.
Plataformas: **LG webOS** e **Android TV** hoje; **Samsung Tizen**
já está contemplada nas categorias/textos como "em breve".

## Arquivos

- `index.html` — o app inteiro (sem build, sem CDN)
- `manifest.webmanifest` + `sw.js` — instalável + casca offline
  (API nunca é cacheada)
- `icons/` — ícones gerados (192, 512, maskable, apple-touch)

## Publicar no GitHub Pages

1. Criar repo novo (ex.: `DimenShift/dimensao`) e subir **o conteúdo
   desta pasta** na raiz da branch `main`.
2. No repo: **Settings → Pages → Deploy from a branch → main → /(root)**.
3. O endereço fica `https://dimenshift.github.io/dimensao/`.

## Instalar no celular

Abre o endereço no navegador do celular → menu → **Adicionar à tela
inicial** (Chrome/Firefox) ou **Compartilhar → Adicionar à Tela de
Início** (iPhone). Vira app com ícone, tela cheia, sem loja.

## Ativar "Entrar com Google" (uma vez só)

O botão já está no Dimensão e no Dimension Conta. Se o provedor ainda
não estiver ativado, o botão mostra aviso legível e o login por e-mail
segue funcionando. Pra ativar de verdade:

1. **Google Cloud** (console.cloud.google.com) → criar/selecionar um
   projeto → **APIs e serviços → Tela de consentimento OAuth**
   (externo, nome "Dimension", teu e-mail) → **Credenciais → Criar
   credenciais → ID do cliente OAuth → Aplicativo da Web**.
2. Em **URIs de redirecionamento autorizados**, colar exatamente:
   `https://zbfubfxlmjjbdfgxlskn.supabase.co/auth/v1/callback`
3. Copiar o **Client ID** e o **Client secret** gerados.
4. **Supabase** → organização Dimension → projeto **violet-drive** →
   **Authentication → Sign In / Providers → Google** → ativar, colar
   Client ID + secret, salvar.
5. **Authentication → URL Configuration**: em **Site URL** e
   **Redirect URLs**, adicionar os endereços do app e do site, ex.:
   `https://dimenshift.github.io/dimensao/` e
   `https://dimenshift.github.io/dimension-conta/`
   (sem isso o Google volta pra página errada).
6. Pronto: "Entrar com Google" passa a funcionar nos dois. Quem entra
   com Google cai na mesma conta Dimension (mesmo e-mail = mesma conta
   quando o e-mail é confirmado pelo Google).

Nenhuma credencial fica no código: o Client secret mora só no Supabase.

## O que funciona de verdade hoje

- Login/criar conta Dimension (Supabase, mesmo projeto dos apps) —
  obrigatório logo de cara; sessão salva com refresh automático.
- Autorizar TV por código (mesmo fluxo do Dimension Conta, categorias
  Levyra / Violet.Play / Dimension) + aparelhos conectados (listar/tirar).
- Modo festa do Levyra pela ponte: entrar com código da sala (valida
  sala viva), buscar, pedir música, anterior/pausar/próxima.
- Perfis sincronizados: lê o documento `profiles` de `levyra_sync`
  do usuário logado (os mesmos perfis da TV).
- PWA instalável, casca offline.

## Futuro (preparado, não quebrado)

- **Samsung Tizen**: categoria/textos prontos; falta o app na TV pedir
  código igual ao Levyra.
- **Violet.Play**: categoria pronta; falta o app pedir código (hoje é
  casca do xbox.com/play).
- **Google**: botão pronto nos dois lugares; falta ativar o provedor
  (passo a passo acima).
- Criar/editar perfil pelo celular (hoje é na TV; aqui acompanha).

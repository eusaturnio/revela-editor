# Revela

Editor de fotos que roda no navegador, no celular e no computador. Tudo é processado no próprio aparelho: nenhuma foto sai dele, não há servidor, login nem estatísticas de uso, e a foto original nunca é alterada.

## O que ele faz

- **Melhorar:** ruído, nitidez, contraste local (CLAHE), luz, sombras e realces, balanço de branco, cor e ampliação 2x ou 4x (Lanczos). Modo automático, intensidade e liga/desliga por ferramenta, antes e depois, desfazer e refazer, versões.
- **Editar:** filtros de gradação de cor estilo filme (Crux · Pinterest, Lyra · VSCO e Cygnus · Foodie; desde a versão 2.15 só ficam filtros medidos com foto original e editada, além do Pinterest e do VSCO), grão fino, médio ou grosso, ajustes finos, favoritos e filtros próprios.
- **Bordas:** prontas (branca fina e grossa, polaroid, filme preto, filme claro, selo, preta fina, cantos arredondados) e próprias, com cor, espessura por lado, formato reto, arredondado ou selo, texto lateral, número e marcas de filme.
- **Dump do mês:** mosaico de 5 a 13 fotos em 1:1 (1080 × 1080) ou 9:16 (1080 × 1920), com título, legenda, texto lateral e filtro para todas as fotos.
- **Exportar** em JPG ou PNG.

Favoritos, filtros e bordas próprias ficam guardados só no navegador em que foram criados (localStorage). As fotos ficam só na memória da página.

## Rodar no computador

O site é um único arquivo, `index.html`, sem etapa de build. Na pasta do repositório:

```
python3 -m http.server 8080
```

Depois abra `http://localhost:8080`.

O único recurso externo é o OpenCV.js, carregado do jsDelivr com verificação de integridade (SRI). Se ele não carregar, o editor usa versões em JavaScript dos mesmos algoritmos.

## Estrutura

- `index.html`: interface, estilos e lógica.
  - Cores, fonte e espaçamentos ficam em variáveis CSS no `:root`.
  - Todos os textos da interface ficam no objeto `T`, no início do script, prontos para tradução.
- `manifest.webmanifest` e `icons/`: instalação como app (PWA). Não há service worker, então nada fica em cache, nem as fotos.

## Publicar como site

Qualquer hospedagem de arquivos estáticos serve, como GitHub Pages, Netlify, Vercel ou Cloudflare Pages. Envie `index.html`, `manifest.webmanifest` e a pasta `icons/`. É preciso HTTPS para instalar como app pelo navegador ("Adicionar à tela de início").

## Transformar em app iOS e Android

Um caminho simples é o [Capacitor](https://capacitorjs.com), que empacota o site num app nativo:

```
npm init -y
npm install @capacitor/core @capacitor/cli @capacitor/ios @capacitor/android
npx cap init Revela com.seudominio.revela --web-dir www
mkdir www && cp -r index.html manifest.webmanifest icons www/
npx cap add ios
npx cap add android
npx cap open ios       # abre no Xcode (precisa de Mac)
npx cap open android   # abre no Android Studio
```

Pontos a ajustar antes de publicar nas lojas:

- **OpenCV offline:** baixe o `opencv.js` para dentro de `www/` e aponte o script para o arquivo local, para o app funcionar sem internet.
- **Salvar na galeria:** use os plugins `@capacitor/filesystem` e `@capacitor/share` (ou um plugin de galeria) no lugar do download do navegador.
- **Permissões:** no iOS, adicione ao `Info.plist` as descrições de acesso à galeria (`NSPhotoLibraryUsageDescription` e `NSPhotoLibraryAddUsageDescription`).
- **Ícones e tela de abertura:** gere a partir de `icons/icon-512.png` com `@capacitor/assets`.

## Créditos

- Fonte [Inter Tight](https://github.com/rsms/inter-tight), embutida no `index.html`, sob a SIL Open Font License 1.1 (veja `LICENSE-FONT.txt`).
- [OpenCV.js](https://opencv.org), sob a licença Apache 2.0.

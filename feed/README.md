# Feed do IMUNIXX

- `imunixx.json`: destaques da Comunidade e recursos no sorteio mensal da Loja.
  Editado pelo painel de administração do site (`admin.html`); todos os apps
  leem este arquivo ao abrir e a cada 3 horas.
- `catalog.json`: catálogo da Loja que o painel usa. Gerado pelo app com
  `npx tsx scripts/export-catalog.ts <este arquivo>` sempre que o catálogo mudar.

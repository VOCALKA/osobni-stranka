# Osobní stránka

Osobní portfolio vytvořené s důrazem na sémantické HTML, responzivní design a přístupnost podle WCAG 2.2 (úroveň AA).

**Nasazená verze:** https://vocalka.github.io/osobni-stranka/

## Media rules

| Pravidlo | Co se mění a proč |
| --- | --- |
| `min-width` (`40em`, `60em`, `80em`) | Zvětšuje odsazení a skládá karty projektů vedle sebe, aby web fungoval od mobilu po široký monitor bez vodorovného posuvníku. |
| `prefers-color-scheme: dark` | Přepíná barvy a posuvníky do tmavého režimu, aby stránka v šeru neoslňovala. |
| `prefers-contrast: more` | Nastavuje černobílý kontrast úrovně AAA, zesiluje okraje a podtrhává odkazy pro maximální čitelnost. |
| `prefers-reduced-motion: reduce` | Vypíná plynulé rolování a animaci posunu karet, aby pohyb nerušil citlivé uživatele. |
| `prefers-reduced-transparency: reduce` | Nahrazuje průhledné pozadí karet a rozostření plnou barvou, aby byl text lépe čitelný. |
| `forced-colors: active` | Vykresluje výrazné okraje prvků a fokus systémovými barvami (`CanvasText`, `Highlight`), protože stíny v tomto režimu mizí. |

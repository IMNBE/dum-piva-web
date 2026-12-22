# Dům Piva – Astro + Netlify

Web pro https://dumpiva.cz. Frontend: Astro, hosting: Netlify, obsah: JSON, administrace: Decap CMS.

## Co je připraveno
- Responzivní český web: úvodní stránka a jídelní/nápojové menu.
- Vizuální směr: tmavá pivní zeleň, krémová a zlatá.
- Data menu v `src/data/menu.json`, informace o podniku v `src/data/site.json`.
- Decap CMS v `/admin` pro úpravy jídel, piv, cen, dostupnosti a kontaktů.
- Produkční URL nastavena na `https://dumpiva.cz`.

## Lokální spuštění
1. Nainstaluj Node.js 22 nebo novější.
2. V této složce spusť `npm install`.
3. Spusť `npm run dev`.
4. Produkční kontrola: `npm run build`.

## Nasazení – GitHub + Netlify
1. Vytvoř GitHub účet na https://github.com/signup.
2. V GitHubu vytvoř nový **Private** repozitář s názvem `dum-piva-web` (bez README, .gitignore a licence – projekt už soubory obsahuje).
3. Nahraj obsah této složky do kořene repozitáře.
4. V Netlify zvol **Add new project → Import an existing project → GitHub** a vyber `dum-piva-web`.
5. Nastav build command `npm run build`, publish directory `dist`, Node 22.
6. Po prvním úspěšném deployi připoj doménu `dumpiva.cz` a `www.dumpiva.cz` v Netlify → Domain management.
7. V Active24 uprav DNS přesně podle instrukcí, které zobrazí Netlify pro ověření domény a směrování. Nepřepisuj naslepo jiné DNS záznamy, zejména e-mailové MX záznamy.
8. V Netlify dokonči HTTPS certifikát.

## Administrace menu
- `public/admin/config.yml` používá GitHub backend Decap CMS.
- Nahraď `TVE_GITHUB_UZIVATELSKE_JMENO` ve `repo:` skutečným GitHub uživatelským jménem.
- Pro přihlášení do CMS je nutné nastavit OAuth autentizaci pro GitHub podle aktuální dokumentace Decap CMS a Netlify. Každý editor potřebuje účet s právem zápisu do repozitáře.
- Přihlašovací stránka bude `https://dumpiva.cz/admin/`.
- Ukládání v CMS vytvoří commit do GitHubu; Netlify potom automaticky sestaví a publikuje aktualizované menu.

**Poznámka k Git Gateway:** Netlify označuje Git Gateway jako deprecated a nedoporučuje nové konfigurace. Proto projekt používá přímý GitHub backend, ne Git Gateway.

## Před ostrým spuštěním doplnit a ověřit
- skutečné GitHub uživatelské jméno v CMS konfiguraci;
- telefon, Instagram a otevírací dobu;
- potvrzené ceny, alergeny a kompletní seznam piv;
- vlastní fotografie podniku a jídel;
- přihlášení CMS, DNS, HTTPS a mobilní zobrazení.

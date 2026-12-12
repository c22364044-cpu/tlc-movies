# TLC Movies

Urubuga rwa filime na cartoons, mu **Kirundi**, rwubatswe ku rupapuro rumwe (single file).
HTML + CSS + JavaScript gusa — nta framework, nta build step.

## Ibirimwo

- `index.html` — urupapuro rwose
- `.nojekyll` — ibuza GitHub Pages gukoresha Jekyll
- `deploy.sh` — gushinga urubuga kuri GitHub Pages

## Imiterere y'urubuga

| Igice | ID | Ico kirimwo |
|---|---|---|
| Header | — | Logo, menu (Ahabanza / Filime / Series / Abasobanuzi / Ibindi), ugushakisha, buto `Gura VIP` |
| Hero | `#hero` | Ifoto nini y'innyuma, umutwe, incamake, buto `Reba nonaha` / `Amakuru`, slider y'amafoto 3 |
| WhatsApp | — | Umurongo wo gukurikira channel |
| Filime | `#filime` | Amakarita 6 y'ububiko |
| Series | `#series` | Amakarita 4 |
| Cartoons | `#cartoons` | Amakarita 6 |
| Video zawe | `#uploads` | Upload ya video (IndexedDB) + player |
| Abasobanuzi | `#ibisobanuro` | Ibisobanuro + amatapiri 4 |
| Ibindi | `#ibindi` | Ibibazo bikunze kubazwa (FAQ) |

## Ifoto yawe mu nnyuma (hero background)

Ifoto yawe yamaze gushirwamo: `assets/hero.jpg` (1920 × 1280, 281 KB).
Ifoto ya kabiri, `assets/hero-portrait.jpg`, ikoreshwa mu gice ca 2 c'urupapuro ruhinduka.

Guhindura ifoto:

1. Shira ifoto nshasha muri `assets/` (izina iryo ryose, `jpg`, ingano nziza 1600 × 1000 canke nini kurushijeho)
2. Mu `index.html` (umurongo ~315), hindura iyi line:

```html
<div class="hero-slide s1 on" data-slide="0" style="--img:url('assets/hero.jpg')"></div>
```

- `--img` ishobora kwakira URL yuzuye: `url('https://…')`
- Iyo ifoto idahari, aho bayishira haragaragara amarangi (gradient) — nta co gisenyuka
- Aho ifoto yerekeza (guhindura `background-position` muri CSS `.hero-slide`): `76% center`

## Guhindura filime

Mu `index.html`, mu `<script>` yo mu mpera, hari arrays: `movies`, `seriesShows`, `toons`.

```js
{ t:"Midnight Reel", y:2025, g:"Action", r:8.4, tag:"New", g1:"#2b1a3f", g2:"#0b0a14" }
```

| Ikirango | Ico bisobanura |
|---|---|
| `t` | Izina |
| `y` | Umwaka |
| `g` | Ubwoko (Action, Drama, Comedy, Animation, Family…) |
| `r` | Amanota 0–10 |
| `tag` | `New`, `4K`, `Kids`, canke `""` |
| `g1`, `g2` | Amarangi abiri y'ifoto y'agateganyo |

## Ijambo ry'ibanga ry'igice c'umuyobozi

Igice ca "Video zawe" kifise ikibanza c'ijambo ry'ibanga. Ijambo ry'ibanze:

```
telecentre2026
```

Guhindura: mu `index.html`, umurongo **912**:

```js
const ADMIN_PASSWORD = "telecentre2026";
```

Ikimenyetso: iyo winjiye, iba ibitswe muri `sessionStorage` — irafungwa iyo ufunze urupapuro.

> **Ntibirinze nya burinzi.** Iri jambo riraboneka muri code y'urupapuro (umuntu wese ayifunguye arabona).
> Ririnda gusa ko abasura b'abandi babona igice c'ubuyobozi. Uburinzi nyakuri busaba server
> (nka Supabase Auth, Netlify Identity, canke Cloudflare Access).

## Video zawe (upload)

Igice `#uploads` gifasha gushiramwo video bwite (drag & drop canke gukanda).
Zibikwa muri **IndexedDB** y'iyo browser, zikane zikinwa mu *modal player*.

- Nta server ikenewe — nta kintu kijana kuri internet.
- Ziboneka kuri iyo mudasobwa gusa.
- Iyo `file://` ibujije IndexedDB (nk'uko bishika kuri Chrome), video irakina muri iyo session gusa.
- Kugira ziboneke kuri bose: ushaka server (Cloudflare R2, Bunny.net, Vimeo).

## Kubikoresha local

Fungura `index.html` mu mushikirize (Chrome, Firefox, Edge). Nta kintu gikenewe.

## Gutangaza kuri GitHub Pages

```bash
gh auth login
bash deploy.sh tlc-movies
```

Urubuga ruzoboneka kuri: `https://<izina-ryawe>.github.io/tlc-movies/`

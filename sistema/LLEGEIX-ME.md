# Sistema de contingut Bekora (per a Claude)

Instagram i TikTok @bekora.bk, connectats a Metricool (blogId 7563738, zona Europe/Madrid).

## Regles fixes
- Instagram en CATALÀ (sense veu), TikTok en CASTELLÀ (amb veu en off). Publicacions separades.
- Sense emojis. No mencionar Vic, Osona, cap ciutat ni "grau superior".
- Demo gratuïta 10 dies ("Si no et convenç, no pagues"). Preus sempre amb "+IVA".
- Packs: Bàsic 600 € (abans 1.500 €, mant. 60 €/any) · Complet 800 € (abans 2.000 €, mant. 80 €/any, "el més triat") · Prèmium 1.500 € (abans 3.000 €, mant. 150 €/any).
- Plaques NFC: 1 placa 25 € · 2 plaques 44 € · amb web: 1 placa 19 € · 2 plaques 28 €. Gestió de xarxes: Pla 1 29 €/mes · Pla 2 59 €/mes · Pla 3 119 €/mes. Especialitat: connectar xarxes i web amb Google.
- Contacte: bekora.es · WhatsApp 642 268 366 · @bekora.bk.
- Colors de marca #16171B / #F4F4F6 / verd #5EE08F; fons clars i un color d'accent diferent a cada vídeo. Fonts Unbounded, Instrument Sans, JetBrains Mono.

## FORMAT ACTUAL (des del 24-11-2026): HISTÒRIES DE NINOTS ANIMATS
Cada vídeo és una història curta (20-30 s) amb ninots 2D, TOTS DIFERENTS entre ells:
1. GANXO "de dopamina" al primer segon, cada vídeo d'un tipus diferent: POV, "Mira què li passa a...", pregunta impossible, abans/després tallat, compte enrere, fracàs exagerat, gir inesperat (disc ratllat), etc.
2. El problema del negoci explicat amb humor (2-3 escenes curtes amb gags visuals).
3. PUNT CRÍTIC: flaix, fons fosc i la veu diu "Hasta que llegó a Bekora. Aquí puedes..." (CA: "Fins que va arribar a Bekora. Aquí pots...") + el que ofereix Bekora (web, sortir a Google, WhatsApp, reserves/encàrrecs, demo 10 dies gratis). La web es construeix al mòbil.
4. Final feliç + pregunta al client ("I el teu negoci...?") + bekora.es.
- Personatge, negoci, colors i ganxo diferents a cada vídeo. Fets: t1 pastisseria (Marta, "la millor i ningú ho sap"), t2 taller (Pere, POV), t3 perruqueria (Laia, "mira què li passa"), t4 restaurant (Toni, pregunta impossible), t5 floristeria (Núria, abans/després tallat), t6 gimnàs (Marc, fracàs exagerat, 1-12), t7 fruiteria (Jaume, disc ratllat "sí, sóc jo", 3-12), t8 autoescola (Anna, compte enrere, 5-12), t9 ferreteria (Rosa, rànquing TOP 3 "la 1 fa mal", 8-12), t10 botiga d'animals (Clara, narrador inesperat: parla el gos Coco, 11-12), t11 electricista (Sergi, videojoc "Nivell 1" amb vides, 14-12). Idees per fer: forn, fisio, botiga de roba, clínica dental, assessoria, bar de tapes, llibreria, òptica.
- Ajudants nous a toons.js (t9+): H.hairCurly, H.rank (insígnia Nº), H.dog, H.cat (messy/cut/bow), H.pxHeart, H.hud (vides de videojoc; deixa la franja a y 140-290, el zoom inicial talla el que hi ha més amunt).
- Per als rètols nous fes servir H.stk (com H.sticker però amb l'amplada ben calculada per a Unbounded; H.sticker es queda curt i el text en surt). Perquè el fotograma 0 enganxi, el rètol del ganxo comença ja visible: k = .6+.4*H.P(lt,0,.25).
- Les històries són inventades i es veu que són dibuixos: cap xifra inventada. Si es posa una dada, amb font.
- Sistema: build/toon.html (motor + ajudants H.person, H.shop, H.phone, H.search, H.sticker, H.bubble, H.web, H.critical, H.endCard, H.confetti, H.tumble...), build/toons.js (escenes de cada història, TOON.tN = [funcions per segment]), build/cfg.js (tN: seg[] amb cap.es = veu, cap.ca = subtítol, fx = efectes de so [[segons,'tipus']], flash/sfx). Tipus de so: pop, swish, scratch, type, buzz, steps, wind, fail, rise, boom, ding, cheer.
- Veu: python3 src/pvvo.py tN. Render: python3 src/toonmix.py tN music_toon.py <variant 0-4> (variant diferent per a cada vídeo de la setmana: canvia tempo i to). MÚSICA SUAU I DISCRETA (ja està baixa a la mescla; no pujar-la).
- Revisa fotogrames de cada escena (render.py stills) abans de renderitzar: res tallat, ninots no tapats, rètols dins la pantalla.

## FORMAT ANTERIOR: DADA CURIOSA (des del 10-11-2026, ara només de reserva)
La gent passava els vídeos en mig segon perquè semblaven anuncis. Ara:
1. Fotograma 0: una pregunta amb una dada que sorprèn i una animació simple ja visible (graella de 100, persones, comptador). Res de logo ni venda.
2. La dada real, SEMPRE amb font a la pantalla (camp src) i al text. Si la font és d'un altre país, dir-ho (EUA...).
3. El servei només al final, de refiló ("Ets dels 63?" + bekora.es petit).
- Plantilla: build/dc.html (+ build/cfg.js entrades d1-d7 com a exemple). Segments: q (pregunta + graella grisa), grid (n de 100 s'omplen; camp opcional h = pregunta nova a dalt, per a una segona dada), rest (els que queden), half (1 de cada 2), timer (rellotge que compta fins a sec segons, amb label), end.
- Músiques que funcionen amb dcmix: music_curio, music_garage, music_bossa, music_pianohouse, music_amapiano. music_trio falla amb dcmix.
- Veu: `python3 src/pvvo.py <id>` (des de sistema/). Render i música: `python3 src/dcmix.py <id> music_curio.py` (o una altra música de src/). Surt a out/DC/<id>-es.mp4 (veu) i <id>-ca.mp4 (sense veu).
- Requisits: pip install --break-system-packages torch torchaudio "coqui-tts[codec]" (lent, fins a 30-40 min: fer-ho en segon pla); model veu https://github.com/coqui-ai/TTS/releases/download/v0.8.0_models/tts_models--es--css10--vits.zip a sistema/tts/, i al config.json posar speakers_file a la ruta local. Playwright i ffmpeg ja hi són.
- Dades ja fetes: INE 1T2025 (37% micro amb web), Google/Ipsos (50% visita en 24 h), BrightLocal 2023 (62% evita negoci amb info incorrecta), SOCi 2024 (47% busca alternativa si tancat), BrightLocal 2026 (97% llegeix ressenyes; 89% espera que el negoci les contesti; 47% no usaria un negoci amb menys de 20 ressenyes; només 9% n'usaria un amb 5 o menys; 54% mira la web després de llegir bones ressenyes; 74% busca ressenyes dels últims 3 mesos; 18% només es deixa convèncer per les de l'última setmana), Google 2016 (53% de visites abandonades si la web triga més de 3 s, dades globals). Setmana 48 (25-30/11).
- Altres dades verificades disponibles (BrightLocal 2026, EUA, 1.002 enquestats): 68% només usa negocis amb 4 estrelles o més; 31% només amb 4,5 o més; 85% és més propens a usar un negoci després de llegir bones ressenyes i les negatives en fan enrere el 77%; el consumidor mitjà consulta 6 webs de ressenyes. Ull: la quota de Google com a font de ressenyes va baixar del 83% (2025) al 71% (2026). Verificar sempre a la font abans d'usar-les.

## Límit de Metricool (pla gratuït)
20 publicacions al mes EN TOTAL, cada xarxa compta a part; els esborranys no compten.
REPARTIMENT (decidit per en Jordi, 30-11-2026): 10 Instagram + 10 TikTok al mes, TOT per Metricool.
Cada dia de publicació, el MATEIX vídeo surt a les dues xarxes a les 18:00 (IG en català sense veu, TikTok en castellà amb veu).
Dies fixos de cada mes (més seguits al principi, i n'hi ha fins a final de mes): 1, 3, 5, 8, 11, 14, 17, 20, 24, 28.
La tasca de dimarts fa i programa els vídeos dels dies d'aquesta llista que caiguin entre avui (si encara no són les 18:00) i el dilluns vinent (normalment 2 o 3 vídeos).
Abans de programar, compta les publicacions del mes per xarxa (PUBLISHED + PENDING). Mai més de 10 per xarxa. Si no hi caben, el vídeo es dona a en Jordi per pujar a mà (SendUserFile + text i hora).

## Històries d'Instagram (des del 6-12-2026)
Les històries NO van per Metricool (gastarien el límit de 10). Les puja en Jordi a mà des de l'app, que a més permet posar adhesius d'enquesta i pregunta (Metricool no ho pot fer).
Per a cada dia de publicació: 1 història 1080x1920 (JPG, o MP4 de 5-8 s amb el ganxo del vídeo) amb el ganxo en gran i "Nou vídeo al perfil". Sense emojis, català.
1 cop per setmana: 1 història interactiva (fons de color de la marca + pregunta) i el text de l'enquesta o pregunta que hi ha de posar en Jordi.
Noms: "dd-mm historia - Instagram.jpg/.mp4". S'envien amb SendUserFile i a l'informe es diu quin dia i hora pujar-les (el dia del vídeo, a les 18:05, quan ja ha sortit el reel).

## Errors coneguts
- No TRIAL_REEL (el compte no té prou seguidors): type REEL.
- Carrusels de TikTok en JPG (no PNG).
- Portada: videoCoverMilliseconds 300 (el fotograma 0 ja és la portada) o videoThumbnailUrl.

## Publicació
Arxius a la carpeta wNN/ d'aquest repositori → https://raw.githubusercontent.com/1millonpordia-creator/bekora-media/main/wNN/<arxiu> → createScheduledPost → esborrar wNN/ després. TikTok: commercialContentOwnBrand true, isAigc true. Hores: vídeos 18:00.

# IBI File Re-Namer v6.2

v6.2 (14 Dec 2026): Bazaar.in added (first order 13 Dec; not Amazon Bazaar). Its label and invoice are recognised by the order number (L26-PA332623Z-DW0720), the BZR- invoice series and "via Bazaar.in"; names end in Label or Invoice so the two files of one order stay apart. A "Print to PDF" copy of the invoice has no text: keep "Bazaar.in" in its file name or use the AI scan. Website and Drive script are both v6.2.

v6.1 (1 Dec 2026): DeepSeek V4.1 Flash is the default OpenRouter model (Founder 1 Dec 2026: "Use DeepSeek V 4.1 Flash as default model"). It is first in the ⚙ Settings model list; its backup is Qwen 3.8 Flash. Website and Drive script are both v6.1.

v6.0 (1 Dec 2026): the CEO picks the OpenRouter model (Founder: "Better provide option to be selected manually by me as CEO - test it for a week - Qwen 4 Max model, Claude model, GPT Model and others."). ⚙ Settings ▸ OpenRouter ▸ Model lists Qwen 4 Max, Qwen 3.8 Flash, DeepSeek V4.1 Flash, Claude Haiku / Sonnet / Opus 5.5, GPT-6 Luna, GPT-6.2 Sol, Gemini 3.8 Flash, Grok 4.7 and Mistral Large 4, each with its measured cost per 1,000 pages. The choice is kept on the Drive script (AI_OPENROUTER_MODEL, allow-list only) so every device uses it. Each model gets its own request settings; if it fails, Qwen 3.8 Flash reads the page instead. The scan status names the model. Website and Drive script are both v6.0.

v5.99 (1 Dec 2026): OpenRouter engine (Founder: "Let IBI File-ReNamer also use Open Router"). ⚙ Settings has a new engine, OpenRouter (Qwen); its key is kept on the Drive script (AI_KEY_OPENROUTER) like the others. Models come from Script Property AI_OPENROUTER_MODELS (comma list; default qwen/qwen3.8-flash then deepseek/deepseek-v4.1-flash), one request with OpenRouter's own fallback. Gemini choices updated: 1.5 / 2.0 / 2.5 are retired on our keys, so the list is gemini-3.5-flash-lite and gemini-flash-lite-latest. The badge now shows the real version (it still said v5.95). Website and Drive script are both v5.99.

v5.96 (6 Nov 2026): MyStore.in and IndiaMart documents are recognised by name.


v5.95 (6 Nov 2026): JioMart and IBI Website documents are recognised. IBI Website sheets are read on the Amazon model: shipping label + tax invoice, Ship Date from the label.

v5.94 (27 Oct 2026): edge to edge on every screen (Founder: "Yes, make all the apps edge to edge on laptop too, each with its own version bump."). The app card no longer sits in a centred 1280px box on laptops: it spans the whole screen with no side border, radius or shadow and 10px inner sides, the top bar has 10px sides, and the two columns (inputs left, results right) use the full width. `html, body { overflow-x: clip }` at every width. Phones unchanged. Website-only; the Drive script stays v5.5.

v5.93 (27 Oct 2026): WhatsApp link preview now shows the banner (og-banner.jpg, 1200x630 JPEG under 300 KB; the 323 KB PNG was too big) and a round **Share this app** button sits in the top bar. Website-only; the Drive script stays v5.5.

The AI engine the CEO picks in Settings applies to every device, and API keys / the Local AI code live only on the Drive Apps Script, never in a browser. The website and the Drive Apps Script normally carry the same version number; v5.6–v5.94 are website-only changes, so the Drive script stays v5.5 (nothing to paste — Settings shows a grey note only).

v5.92 (13 Oct 2026): sending a batch whose files are ALREADY in Drive now says so as a success ("✓ All done — all 2 files were already saved in Drive earlier") instead of "skipped 2 already-saved", which staff read as a failure. **Download all stays available after sending** (every renamed file except unreadable ones and in-batch copies), so the PDFs can still be printed; before, it greyed out once everything was sent.

v5.91 (11 Oct 2026): long words on phones wrap at word boundaries (overflow-wrap break-word instead of anywhere (anywhere split button/label words mid-word on phones)).

v5.9 (11 Oct 2026): **phones edge to edge** (640 px and narrower) — the card fills the screen width with no outer gutter, no rounded corners or side borders, 10 px inner side padding, and the page can never be wider than the screen. Tablets, laptops and the two-column desktop layout are unchanged. Website-only; the Drive script stays v5.5.

v5.8 (9 Oct 2026): **two columns on laptop and desktop screens (1000 px and wider)** so the work fits one screen without scrolling. Left: pickup date, upload, split option, status. Right: the result — the new filename and Download / Send to GDrive / Clear All on one row at the top, the editable details below; or the review list with its three buttons on one row. A dashed "Your renamed files appear here" box holds the right side until a file is loaded. The top bar and logo band are slimmer on wide screens. Phones and narrow windows keep the single column in the original order.

v5.7 (9 Oct 2026): **the pickup date you pick is the despatch date — always.** Pick a date in Step 1 and every file uses it for the "D" date in its name and for its Drive folder (`Orders <date>`): one page, a multi-order sheet that is split, or many files at once. Changing the date while files are already in the review list re-dates every row on the spot (names you typed yourself keep your text; only their "D" date changes) and re-checks the new day's folder. A date you pick also beats any ship date read from the PDF or by AI. Before: a multi-order sheet (e.g. Meesho `Sub_Order_Labels`) always took today's date, and changing the date after loading did nothing to the list. Clear All (single-file form) returns to today.

v5.6 (7 Oct 2026): the Local AI hint names **Qwen 3.8 27B**, the office laptop's only model since 7 Oct 2026 (the Drive script still sends the old `qwen3.5:9b` name, now an alias of the 27B). It says honestly that a page takes about 4 to 5 minutes, longer than the Drive script and the tunnel wait, so most Local scans will time out — use Gemini.

v5.5 (6 Oct 2026): IBI Local reads pages on `qwen3.5:9b` with a 1280 px page image — the 4B on the laptop's processor took ~2 minutes a page and every Local scan hit the tunnel's 100-second limit (HTTP 524) from 16 Sep 2026.

# FileRe-Namer
FileRe-Namer renames the PDF Files that is uploaded.

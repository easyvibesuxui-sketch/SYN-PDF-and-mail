# SYN PDF and mail: handover
(შეჯამება აწყობილია მხოლოდ repo-ს კოდიდან, README-ებიდან და git ისტორიიდან, 2026-12-18. RAM Handover Report-ის სესიის დეტალური შეჯამება უკვე არსებობს, იხ. ქვემოთ; აქ ის აღარ მეორდება.)

## 0. პროექტის ბარათი
- **Repo:** `easyvibesuxui-sketch/SYN-PDF-and-mail`.
  - `main` (HEAD `5bda441`, 2026-11-09): მხოლოდ საწყისი `README.md` და ერთი commit.
  - `claude/ram-handover-templates` (HEAD `18b534d`, 2026-12-03; კოდის ბოლო commit `87470a1`, 2026-11-12): მთელი სამუშაო. 24 commit (`main`-ის საწყისის ჩათვლით).
- **არსებული ცოდნის ფაილი:** `docs/knowledge/ram-handover-report-pdf.md` ბრენჩზე `claude/ram-handover-templates` (`18b534d`). Handover Report-ის დეტალები (გადაწყვეტილებები, ველების წესები, ღია საკითხები) იქ წაიკითხე. ტექნიკური დოკუმენტაცია: `pdf/ram-handover/README.md`.
- **PR:** არ არის (`git ls-remote`-ში `refs/pull/*` არ ჩანს).
- **Live:** უცნობია. repo-ში Pages workflow, `gh-pages` ან CNAME არ არის (`easyvibesuxui-sketch.github.io/SYN-PDF-and-mail/` აბრუნებს 404-ს). ცოდნის ფაილი ასახელებს პირად claude.ai review artifact-ს (ვერსია 19).
- **Stack:** Node.js ESM, დამოკიდებულებების გარეშე; dev-ში Playwright ^1.49 (მხოლოდ PDF-ის დასაბეჭდად). HTML + print CSS, Chromium-ით PDF. ფონტები ABC Favorit (ლიცენზირებული) და Montserrat (OFL). Review გვერდზე paged.js 0.4.3 CDN-იდან.
- **გაშვება:** `npm install` → `npm run handover` (examples/*.html და *.json) → `npm run handover:pdf` (PDF-ებიც) → `npm run handover:review` (`handover-review.html`). ავტომატური ტესტები repo-ში არ არის.

## 1. მიზანი
README-ს მიხედვით: syniotec-ის ორი SaaS პროდუქტის (SAM და RAM) კომპანიის დოკუმენტები და მეილები Syn დიზაინ სისტემის ფერებით, ფონტებითა და იკონებით. ბექენდი შაბლონებს მონაცემებით ავსებს და PDF-ად ან მეილად აქცევს. ჯერ გაკეთებულია მხოლოდ ერთი: RAM Handover Report-ის PDF.

## 2. რა გაკეთდა
- **`main`:** README პროექტის აღწერით და ფოლდერების გეგმით: `pdf/` (რეპორტების PDF-ები) და `email/` („to come“).
- **`claude/ram-handover-templates`, `pdf/ram-handover/`:** RAM Handover Report, InDesign-ის layout-ებიდან (Hand out, Hand in, Hand in only equipment, Bulk, Without Booking, Last answer) HTML-ად აწყობილი, ინგლისურად და გერმანულად.
  - `render.mjs` → `renderHandover(data, options)` აბრუნებს HTML-ს: გარეკანი, ტაბები და ველები, Last Answer, დასკვნითი გვერდი.
  - `handover.css`, `i18n.mjs`, `samples/variants.mjs`, `build.mjs`, `review.mjs`, `assets/` (ლოგო და სანიმუშო ფოტოები), `fonts/`.
  - `examples/`: 9 ვარიანტი × 2 ენა, თითოეული `.html`, `.json` და `.pdf` ფორმატში (54 ფაილი).
  - ველის 20 ტიპი, მათ შორის `group` (ჩეკლისტი), `yesno`, `gallery`, `ai`, `rating`.
- **`docs/knowledge/ram-handover-report-pdf.md`:** სესიის შეჯამება ქართულად (`18b534d`).
- **ისტორია მოკლედ** (ყველა Claude-ის commit-ია):
  - `5f0f627` შაბლონის პირველი ვერსია, 2026-11-09.
  - `fa0bb93` ტაბები, ველების ტიპები, Last Answer.
  - `da150a3` ABC Favorit-ის ფონტები repo-ში.
  - `32d0a0f` … `2d12eba` დიზაინის review-ს რაუნდები (18 commit, იმავე დღეს, 2026-11-09).
  - `87470a1` stress-შემოწმება: გრძელი შიგთავსი გვერდზე რჩება, უსაფრთხო ბმულები (2026-11-12).
  - `18b534d` ცოდნის ფაილი (2026-12-03).

## 3. გადაწყვეტილებები
დეტალურად იხ. `docs/knowledge/ram-handover-report-pdf.md` §3. მთავარი, რაც repo-დან ჩანს:
- PDF-ს ბექენდი ბეჭდავს Chromium-ით (Puppeteer, Playwright ან Gotenberg). wkhtmltopdf არ გამოდგება (named pages, `@page` margin box-ები, მეორებადი `thead`).
- საბაზო layout არის *Last answer* PDF, pt-ებში გაზომილი, A4, 10 mm გვერდითი მინდვრები.
- Syn-ის ფერები და ფონტები: ABC Favorit Expanded სათაურებისთვის, Montserrat მნიშვნელობებისთვის (PDF-ების Myriad Pro-ს ნაცვლად).
- ყველა რეპორტი ერთნაირადაა აწყობილი: ერთი გარეკანი და ერთი დასკვნითი გვერდი.
- InDesign PDF-ების შეცდომები გასწორდა (ტიპოები, არასწორი თარიღები, გერმანული ლეიბლები ინგლისურ ვერსიაში, Bulk-ის სვეტები).
- ABC Favorit-ის ფაილები მხოლოდ syniotec-ის პროექტებისთვისაა (README).
- მეილები და SAM-ის PDF ჯერ არ დაწყებულა; ცოდნის ფაილის მიხედვით მომხმარებელმა თქვა „ეხლა მხოლოდ pdf“.

## 4. ტექნიკური დეტალები
- ბექენდში გამოყენება: `renderHandover(data, { assetBase })` ან `{ inlineCss }`, მერე `page.setContent(html)` და `page.pdf({ preferCSSPageSize: true, printBackground: true })`. `showFieldTypes: true` მხოლოდ review გვერდისთვისაა.
- მონაცემების ზედა დონე: `lang` (`en`/`de`), `type` (`hand_out`/`hand_in`), `handoverId`, `contractId`, `createdAt`, `compare`, `comparable`, `parties[]`, `constructionSite`, `overview[]`, `equipment`, `inventory[]`, `operatingHours[]`, `tabs[]`, `signatures[]`, `company`, `footer`. სრული სქემა `pdf/ram-handover/README.md`-შია.
- ბმულად მხოლოდ http, https, mailto და შიდა ბმულები იბეჭდება; ყველა მონაცემი escape-დება.
- `.gitignore`: `node_modules/`, `.DS_Store`, `handover-review.html`.
- `package.json`: `"license": "UNLICENSED"`, `private: true`.
- Syn დიზაინ სისტემა ცალკე repo-შია (`easyvibesuxui-sketch/Syn-Design-System`, README-ს ბმული).

## 5. რა დარჩა
- `main`-ში არაფერი შერწყმულა; PR არ გახსნილა. ცოდნის ფაილის მიხედვით PR მხოლოდ მომხმარებლის თხოვნით უნდა გაიხსნას.
- `email/` ფოლდერი არ არსებობს: SAM-ისა და RAM-ის მეილები არ დაწყებულა.
- SAM-ის PDF-ები არ დაწყებულა. მისი მასალა სხვა ჩატშია; სად, უცნობია.
- შემოწმების სკრიპტები (overflow, სათაურის გვერდის ბოლოს დარჩენა, stress) repo-ში არ არის.
- რეალურ ბექენდთან ინტეგრაცია და ნამდვილი ხელმოწერის სურათები არ გატესტილა.
- Group-ის Condition-ის წესი და „ქვედა სივრცეები“ მომხმარებელს ბოლომდე არ დაუდასტურებია (ცოდნის ფაილი §5).

## 6. ტერმინები
SAM — Smart Asset Manager, სამშენებლო კომპანიების პროგრამა (პროექტები, ფლიტი, თანამშრომლები). RAM — ტექნიკისა და სერვისების გაქირავების პროგრამა. Syn — syniotec-ის დიზაინ სისტემა. Handover — ტექნიკის გაცემა (Hand out) ან დაბრუნება (Hand in), მხოლოდ RAM-ში. Template / tab / field — მობილურ აპში შესავსები ფორმა, მისი ტაბები და ველები. Last Answer — წინა რეპორტის პასუხი თითო ველის ქვეშ (compare რეჟიმი). Not comparable — თემფლეითი შეიცვალა, შედარება არ ხდება. Bulk — რამდენიმე ერთეულის ერთად გაცემა. Without booking — გადაცემა ჯავშნის გარეშე.

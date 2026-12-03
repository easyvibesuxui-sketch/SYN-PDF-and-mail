# RAM Handover Report PDF: სესიის შეჯამება

> ეს ფაილი განკუთვნილია აგენტისთვის, რომელიც სამუშაოს ამ ჩატის ნახვის გარეშე გააგრძელებს.
> კოდის დეტალური დოკუმენტაცია: `pdf/ram-handover/README.md`.

## 1. მიზანი

syniotec-ს აქვს ორი SaaS პროდუქტი, SAM და RAM. ამ რეპოში ორივე პროდუქტის რეპორტების PDF-ები და მეილები უნდა აიწყოს Syn დიზაინ სისტემის ფერებითა და ფონტებით.

ამ სესიაში მხოლოდ **RAM Handover Report**-ის PDF გაკეთდა: HTML print-შაბლონი, ბრაუზერით PDF-ად დაბეჭდილი.

- რეფერენსი იყო InDesign-ის PDF-ები, რომლებიც მომხმარებელმა მოგვაწოდა: Hand out, Hand in, Bulk, Without Booking და **Last_answer.pdf**. საბაზო დიზაინად Last_answer.pdf აიღეს.
- **მეილების დიზაინი ჯერ არ დაწყებულა.** მომხმარებელმა პირდაპირ თქვა: „ეხლა მხოლოდ pdf“.
- **SAM-ის რეპორტები ჯერ არ დაწყებულა.**
- დიზაინი მომხმარებელმა review artifact-ზე კომენტარებით დაიწუნა და გაასწორებინა (19 ვერსია). დეტალები §3-შია.

## 2. რა გაკეთდა

ყველაფერი დევს `pdf/ram-handover/`-ში.

| ფაილი | დანიშნულება |
|---|---|
| `render.mjs` | `renderHandover(data, { assetBase, inlineCss, showFieldTypes })`: იღებს JSON-ს და აბრუნებს სრულ HTML-ს. ნაწილები: გარეკანი, body (ტაბები და ველები), დასკვნითი გვერდი (closing ტაბები, ხელმოწერები, კომპანია). |
| `handover.css` | A4 print stylesheet. ყველა სიგრძე pt-შია. ტოკენებია `--syn-*` და `--ho-*`. |
| `i18n.mjs` | ფიქსირებული ლეიბლები EN-სა და DE-ზე: Last Answer, Condition, Okay/Not okay, Complete და სხვ. |
| `samples/variants.mjs` | 9 სანიმუშო ვარიანტი × 2 ენა. |
| `build.mjs` | წერს `examples/*.html|json`-ს. `--pdf` ფლაგით Playwright-ით ბეჭდავს PDF-ებსაც. `--only=a,b` ფილტრავს ვარიანტებს. |
| `review.mjs` | დიზაინის review გვერდი. იყენებს paged.js 0.4.3-ს (CDN), ფონტები და ფოტოები data URI-ითაა ჩასმული, ველს ტიპი ფრჩხილებში ეწერება. გამოიყენება claude.ai artifact-ზე კომენტარებისთვის. |
| `README.md` | ველების ტიპები, მონაცემების ფორმა, build ბრძანებები, დიზაინის წესები. |
| `examples/` | 18 ფაილი HTML, JSON და PDF ფორმატით. ვარიანტები: hand-out, hand-out-direct, hand-in, hand-in-direct, hand-in-compare, hand-in-not-comparable, bulk, without-booking, field-types. თითო EN და DE ენაზე. |
| `fonts/` | ABC Favorit (ლიცენზირებული) და Montserrat (OFL), woff2 ფორმატში. |
| `assets/` | `syniotec-logo.svg` და სანიმუშო ფოტოები. |

გვერდების რაოდენობა ამჟამად:
- 5 გვერდი: hand-out, hand-out-direct, hand-in, hand-in-direct;
- 6 გვერდი: bulk, field-types, not-comparable, without-booking;
- 7 გვერდი: compare.

Review artifact (პირადი, ვერსია 19): https://claude.ai/artifact/2UkZ3Mc3y3zWPTeMs5sWyY

**ბრძანებები:**
- `npm run handover`: მხოლოდ HTML და JSON.
- `npm run handover:pdf`: HTML, JSON და PDF.
- `node pdf/ram-handover/review.mjs <out.html>`: review გვერდი. `handover-review.html` `.gitignore`-შია.

## 3. გადაწყვეტილებები და მიზეზები

- **HTML და Chromium print.** ბექენდი PDF-ს თავად აწყობს. Chromium ბეჭდავს Puppeteer-ით, Playwright-ით ან Gotenberg-ით. შაბლონი Chromium-ის შესაძლებლობებს იყენებს: named pages (`cover`, `body`, `closing`), `@page` margin box-ები footer-ისა და გვერდის ნომრისთვის, header-ი თითო გვერდზე მეორდება table `thead`-ით.
- **ერთეულები pt-შია**, რომ InDesign PDF-ს 1:1 შეედაროს.
- **ABC Favorit-ის baseline.** ფონტი ~0.07em-ით მაღლა ჯდება. ეს `@font-face`-ში გასწორდა `ascent-override:102%; descent-override:32%`-ით, თითო ელემენტის ხელით გადაწევის გარეშე.
- **ერთ ხაზზე მდგომი ტექსტი** ერთ baseline-ზე დგას. იკონები ტექსტის ცენტრზეა: `align-self:center`, ხაზის სიმაღლე იკონის ზომას (10pt) უდრის.
- **იკონები:** ყველა 10pt-ია (`--ho-icon-size`), ტექსტიდან 4px-ითაა დაშორებული (`--ho-icon-gap`), utility იკონები ნაცრისფერია (Silver Chalice). მომრგვალება ყველგან 2px-ია (`--ho-radius`).
- **Last Answer** ყველა ველზე ერთნაირად გამოიყურება:
  - სათაური პასუხის ფონტითაა (Montserrat 500, 7.5pt) და ნაცრისფერია;
  - დამხმარე პასუხი და ტექსტი 7pt-ია;
  - thumbnail 64×64px-ია.
  - ის მხოლოდ მაშინ ჩანს, როცა `compare=true` და `comparable!==false`.
- **„Not comparable“ ბანერი** ჩანს, როცა თემფლეითი შეიცვალა (`comparable:false`). ამ დროს Last Answer-ები არ ჩანს.
- **Yes / No და Group** (მომხმარებლის საბოლოო სიტყვა და Figma-ს Questionnaire კომპონენტი):
  - **Yes / No ველი** ერთი ველია. მას აქვს მხოლოდ Yes და No, ორივეს Additional information-ით და ფოტოებით. **Not relevant და Condition არ აქვს.**
  - **Group** Yes / No / Not relevant კითხვების ჩეკლისტია:
    - Yes-ს მოყვება Condition (Okay/Not okay), ინფორმაცია და ფოტოები;
    - No-ს მოყვება ინფორმაცია და ფოტოები;
    - Not relevant-ს არაფერი მოყვება.
    - Condition სვეტში მხოლოდ Okay (შავი) ან Not okay (ნაცრისფერი) იწერება, მწვანე ფერის გარეშე.
  - ⚠️ ეს წესი ჩატში რამდენჯერმე შეიცვალა. საბოლოო ვერსია ზემოთ წერია. Figma: file `uNTCaDLpRs00HJFMOWXxP6`, node `7282:21648` (Questionnaire).
- **რეიტინგი** სხვა ველების მსგავსადაა: ქულა `3/5 ★`, ქვეშ კომენტარი Additional information-ის სახით.
- **გალერეა** ბენდი არ არის: padding 0-ია, სამი ფოტო კიდიდან კიდემდეა, რიგებად. გვერდი რიგებს შორის იყოფა.
- **გვერდის გაყოფა:** `.ho-tab` `display: flow-root`-ია და არა flex. მიზეზი: Chromium-ში `break-after: avoid` მხოლოდ block flow-ში მუშაობს. სათაური გვერდის ბოლოში მარტო არ რჩება. paged.js-ში (review) ამავე მიზნით სათაურს padding-reserve აქვს.
- **ყველა რეპორტი ერთნაირადაა აწყობილი:** ერთი გარეკანი (მხარეები: სახელი, კომპანია, მისამართი) და ერთი დასკვნითი გვერდი, compare-ითაც და მის გარეშეც.
- **არაფერი უნდა იყოს გვერდზე განიერი**, თორემ Chromium მთელ PDF-ს დააპატარავებს. ამიტომ `overflow-wrap:anywhere`, ფოტოები და ბმულები wrap-ით გადადის, გარეკანი კი მეორე გვერდზე გრძელდება.
- **paged.js `+` სელექტორებს აგდებს**, ამიტომ CSS-ში adjacent-sibling სელექტორი არ გამოიყენება. დაშორებები gap-ით და კლასებითაა.
- **უსაფრთხოება:** ყველა მონაცემი `esc()`-ით გადის. ბმულად მხოლოდ http, https, mailto და შიდა ბმულები იბეჭდება (`safeUrl`). footer-ის CSS string-ში `<` escape-დება.

## 4. ტექნიკური დეტალები

- **რეპო:** `easyvibesuxui-sketch/SYN-PDF-and-mail`. **ბრენჩი:** `claude/ram-handover-templates`, ბოლო კომიტი `87470a1`. `main`-ზე მხოლოდ საწყისი README დევს. **PR არ გახსნილა.**
- **სტეკი:** Node ESM ზედმეტი დამოკიდებულებების გარეშე, dev-ში Playwright ^1.49. Chromium ბეჭდავს `page.pdf({ preferCSSPageSize: true, printBackground: true })`-ით.
- **დიზაინ სისტემა:** Syn (რეპო `easyvibesuxui-sketch/syn-design-system`).
  - ფერები: Candy Apple `#ff1900` (ლეიბლები), Eerie Black `#151515`, Jet `#343434`, Silver Chalice `#a7b0b3`, Cultured `#f1f1f1`, Amber `#fe7d00` (ბმულები), Mantis `#71c562`, Honey `#ffb30f`.
  - ფონტები: ABC Favorit Expanded სათაურებისა და ლეიბლებისთვის, Montserrat მნიშვნელობებისთვის.
  - ABC Favorit ლიცენზირებულია და ამ რეპოში მომხმარებლის თანხმობითაა დამატებული. syniotec-ის გარეთ არ უნდა გავრცელდეს.
- **მონაცემების ფორმა** (სრული სქემა README-შია):
  - ზედა დონე: `lang`, `type` (`hand_out`/`hand_in`), `handoverId`, `contractId`, `createdAt`, `compare`, `comparable`, `parties[]`, `constructionSite`, `equipment`, `overview[]`, `inventory[]`, `operatingHours[]`, `tabs[]`, `signatures[]`, `company`, `footer`.
  - `tabs[]`: `{ title, closing?, fields[] }`.
  - ველების ტიპები: `text, number, count, date, time, dropdown, choice, switch, slider, range, rating, description, checks, yesno, image, file, video, gallery, ai, group`.
  - ველს შეიძლება ჰქონდეს `lastAnswer` (ველის ფორმისვე, ან `null`, როცა წინა პასუხი არ არსებობს), `comment`, `photos[]`.
  - Group-ის ველი: `{ type:'group', label, heading, fields:[{ no, label, answer, condition, comment, photos, lastAnswer }] }`.
- **შემოწმების სკრიპტები** scratchpad-ში იყო და შეიძლება უკვე წაშლილი იყოს. რას ამოწმებდნენ:
  - სათაური გვერდის ბოლოში მარტო ხომ არ რჩება;
  - computed style-ების თანხვედრა 18 ფაილს შორის;
  - ელემენტი გვერდის სიგანეს ხომ არ სცდება;
  - stress მონაცემები (გრძელი ტექსტი, ბევრი ფოტო, HTML injection).
  - თუ ეს შემოწმებები საჭიროა, რეპოში `pdf/ram-handover/test/`-ად გადაიტანე.

## 5. რა დარჩა გასაკეთებელი, ცნობილი პრობლემები

- **SAM PDF.** ბოლო მოთხოვნა იყო „sam pdf წამოიღე log in and mail ჩატიდან“. ის შეწყდა და არ შესრულებულა. როგორც ჩანს, SAM-ის PDF მასალა სხვა ჩატში ან სესიაშია („log in and mail“). ის ჯერ უნდა მოიძებნოს ან მომხმარებელს უნდა ვთხოვოთ.
- **მეილების დიზაინი** SAM-ისა და RAM-ისთვის ჯერ არ დაწყებულა.
- **PR `main`-ში** არ გახსნილა. მხოლოდ მომხმარებლის თხოვნით უნდა გაიხსნას.
- **ღია საკითხები:**
  - გრუპის Condition ერთ ეტაპზე მომხმარებელმა ყველა კითხვაზე მოითხოვა, შემდეგ კი Figma-ს მიხედვით მხოლოდ Yes-ზე დარჩა. მომხმარებელს ეს ცვლილება არ დაუდასტურებია.
  - „ქვედა სივრცეები“ group ველში ბოლომდე არ დაზუსტებულა: დაშორებები იგულისხმება თუ შიგთავსი.
- **review გვერდი** (paged.js) Chromium print-ისგან ოდნავ სხვაგვარად ყოფს გვერდებს. რეფერენსად `examples/*.pdf` ითვლება.
- რეალური ბექენდის ინტეგრაცია და ხელმოწერის სურათები (`signatures[].signature`) რეალური მონაცემებით არ გატესტილა.

## 6. ტერმინები და ბიზნეს-ლოგიკა

- **syniotec**: კომპანია, ორი SaaS პროდუქტით:
  - **SAM**: მშენებლობის კომპანიების პროექტების, ფლიტის და თანამშრომლების მართვა. ლოგოს ასოები RAM-ისგან განსხვავდება, ბრენდინგი საერთოა.
  - **RAM**: ტექნიკისა და სერვისების გაქირავების მართვა.
- **Handover (გადაცემა)**: მხოლოდ RAM-ს ეკუთვნის. ეს არის ტექნიკის გაცემა (**Hand out**) ან მიღება (**Hand in**).
  - შუამავლით 3 ადამიანი აწერს ხელს: Rental Company ან Owner, Transport Provider და Customer.
  - შუამავლის გარეშე 2 ადამიანი აწერს ხელს.
- **Flow:** მობილურ აპში ივსება თემფლეითი (ტაბები და ველები). ხელმოწერის შემდეგ გენერირდება რეპორტი (ეს PDF).
- **Compare / Last Answer:** თუ შევსებისას შედარება ჩართულია, ყოველი ველის ქვეშ ჩანს წინა რეპორტის პასუხი.
- **Not comparable:** თემფლეითი წინა რეპორტის შემდეგ შეიცვალა, ამიტომ შედარება არ ხდება და ჩანს ბანერი.
- **Bulk:** რამდენიმე ერთეულის ერთად გაცემა. გარეკანზეა Overview ცხრილი, ტექნიკის დეტალების ზოლი და inventory (Fences: Total/Delivered ან Returned/Remaining/Lost).
- **Without booking:** ჯავშნის გარეშე. გარეკანზეა ტექნიკის ბარათი.
- **Condition is OKAY**: group კითხვის დამატება Yes პასუხის შემდეგ. რეპორტში იწერება Okay ან Not okay.
- **Charging Rules**: ამ სესიაში არ განხილულა.

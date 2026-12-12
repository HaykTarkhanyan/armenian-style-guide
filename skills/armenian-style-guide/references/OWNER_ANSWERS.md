# Owner answers (native speaker, interviews of 2026-11-10 and 2026-11-13)

> Part of the [armenian-style-guide](https://github.com/HaykTarkhanyan/armenian-style-guide) skill. It was written in the [sample_problems_qysu](https://github.com/HaykTarkhanyan/sample_problems_qysu) repo: paths like `armenian_style/X` mean this skill's `references/` or `scripts/` folder, and other paths (`discrete/`, `site/`, `_sources/`) are evidence in that repo and do not need opening. "The owner" is the skill's maintainer, a native speaker; the owner's decisions are defaults that a project can override (see `SKILL.md`).

These close every question in `QUESTIONS_FOR_NATIVE_SPEAKER.md` that the sources left open
(the source-resolved ones are in `SOURCE_FINDINGS.md`). They override GUIDE.md where the two differ.

| ID | Decision | What it means in practice |
|----|----------|---------------------------|
| A2 | keep ASCII `.` as the mijaket | Old and new text may join clauses with `.`; the lint keeps banning U+2024 only. |
| A5 | «հանդես է գալիս որպես» allowed, prefer the shorter form | «$B$-ն $C$-ի տարր է» where it fits. |
| A6 | «տեղի ունի» fine | Standard math register for "holds". |
| A7 | «ճիշտ մեկ» everywhere | Also in definitions. |
| A9 | «աշխատում է» (math "works") is a calque | Use «բավարարում է պայմանին», «հարմար է», «ճիշտ է». Programs/simulations «աշխատում են» stays. |
| A10 | «հարկադրել» is a calque | Use «հետևում է», «ստիպում է», «երաշխավորում է». |
| A11 | box title «Ընդհանուր հնարք» (superseded by A72) | Replaced «Փոխանցելի տեխնիկա»; since A72 method boxes carry only the title «★ Հիշարժան մեթոդ», without this lead-in. |
| A13 | «Այն» for things is fine, but don't overuse | Prefer repeating the noun or joining sentences when it opens sentence after sentence. |
| A16 | «Հետևաբար,» with a comma at the start of a sentence | «Այսպիսով՝» stays with ՝ (source). |
| A17 | rephrase concessive participle openers | Keep «-ելով ...՝» when the subject is shared; not "Being simple, X is useful". |
| A18 | heading «Ստուգեք ինքներդ ձեզ» | Applied to the lecture-10 page. |
| A19 | avoid «Հեշտ է տեսնել, որ» | Give the reason, or «Պարզ է, որ» if it really is obvious. |
| A20 | «Դիցուք» (definitions, proofs) and «Ենթադրենք» (assumptions); never «Թող» | |
| A22.1 | «$Y_2$-ը», «Քայլ 2-ը» | Read «... երկուսը» / «երկրորդը». |
| A22.2 | j is read «ժի»: «$j$-ն» | |
| A23 | «նմուշ» in statistics, «ընտրանք» in combinatorics | |
| A24 | «ստանդարտ շեղում» | |
| A25 | keep «դիսպերսիա, վարիացիա» (row 1037) | |
| A26 | «բաշխման օրենք» on the site | The glossary row «հավանականային ֆունկցիա» stays as an alternative. |
| A27 | row 545 «ավագ անդամ» is right | |
| A28 | «իրենից ներկայացնում է» may be used | |
| A29 | scare quotes are fine as they are | No restriction. |
| A30 | computability = «հաշվարկելիություն» | Glossary row 172 should change (glossary edits wait for the owner's OK, Q14). |
| A31 | row 407 «գրադիենտային վայրէջք» is right | |
| A32 | row 432 «հեսիան մատրից» is right | |
| A33 | row 336 / 986 «լրիվ դիֆերենցիալ» intended, keep both | |
| A36 | heads = «ղուշ», tails = «գիր» | Prefer «քանի անգամ է ընկել ղուշ» over a plural noun. |

## Interview of 2026-11-13 (asked by Fable 5.2 after reading the guide)

| ID | Decision | What it means in practice |
|----|----------|---------------------------|
| A37 | glued «չ-» is wrong on «-ելի» words | «անլուծելի», «անհաշվելի», or a separate «ոչ»; never «չլուծելի», «չհաշվելի». GUIDE N1 had listed «-ելի» with the participles by mistake. |
| A38 | singular after a numeral, also in definitions | «Երկու բազմություն հավասար են, եթե ...» stays. The model had guessed the plural here; that guess was wrong. |
| A39 | «հզոր» for a method or tool is normal Armenian | «հզոր մեթոդ», «պարզ, բայց շատ հզոր կանոններ» stay; removed from the calque list (GUIDE C1). |
| A40 | no stress mark on plural imperatives; «տե՛ս» keeps it | «Գտեք», «Ստուգեք», «Նկատեք»; never «Նկատե՛ք». «տե՛ս» always with the mark. Lint: `imperative-stress`, `see-without-stress`. |
| A41 | comma after the openers «Վերջապես», «Մյուս կողմից», «Մասնավորապես» | «Վերջապես, ...» like «Հետևաբար,»; «Այսպիսով՝» stays with ՝. Lint hint `opener-punct`. |
| A42 | h is read «հաշ» | «$h$-ը փոքր է», «$h$-ն» only before a vowel sound. No objection to g = «ժե», q = «կու», w = «դուբլվե», r = «էռ», y = «իգրեկ», z = «զետ». |
| A43 | before «ով» / «ովքեր» both articles are fine | «Խնդիրն ո՞վ է լուծել» and «Խնդիրը ո՞վ է լուծել»; the lint flags neither. |
| A44 | «Իր հերթին, ...», «X-ը, դա ... է», «դեր չի խաղում» are fine; «X-ի մոտ» for an author is a calque | The first three are not rewritten (GUIDE C2 had two of them as calques). «հանդիպում է Դը Մուավրի մոտ» -> «... Դը Մուավրի աշխատանքներում». |
| A45 | a long definition keeps its «որը» clause | «Պատահական մեծությունը ֆունկցիա է, որը ...» is better than the long participle version; participles only for short modifiers («3-ի բաժանվող թվեր»). |
| A46 | glossary rows | Fixed: rows 315/316 were swapped (equality = «հավասարություն», equation = «հավասարում»); 509 «գնահատական»; 172 «հաշվարկելիություն»; 288 «բաժանված տարբերություն»; 505 «միջանկյալ արժեքի թեորեմ» (first answer was "keep", corrected minutes later: "միջանկյալ is actually better"); 961 English side -> "symmetric group". Confirmed right as written (asked twice; the second time the owner said so explicitly): 806 «քառակուսեցման բանաձև», 730 «մասնակի ածանցյալով ...». Duplicate row 258 kept on purpose, so row numbers stay stable. |
| A47 | a prime is read «շտրիխ» | A primed symbol always ends in a consonant: «$g'$-ը զրո է դառնում», «$S'$-ը», «$S''$-ն են». The lint follows this. |
| A48 | «Անհրաժեշտ է, որ ...», not «... որպեսզի ...» | «որպեսզի» only for purpose clauses, also after «պետք է», «բավական է». The Committee page names other verbs; for these three the rule is the owner's. |
| A49 | four phrasings on the splines page are fine as written | «$|f''|$-ն աճում է $t$-ից», «$\Phi$-ն ողորկ ֆունկցիա է գործակիցներից», «ուղիղ վերևի բանաձևերով», «ինքնաբերաբար» (= holds automatically). The model had doubted all four. |
| A50 | base-10 number system = «տասական համակարգ» (2026-11-14) | As in the lecturer's problem list. «տասնորդական» stays for decimal fractions and digits. Applied on the errors page. |
| A51 | chopping = «կտրտում» (2026-11-14) | The owner's own word. «կտրտման», «կտրտելիս», «կտրտվում»; not «կտրում», not «հատում». Applied on the errors page and its widgets. |
| A52 | "overflow" and "underflow" stay in English | Each explained once in Armenian; «overflow է տալիս», «overflow-ը». No «գերլցում». |
| A53 | «ավագ անդամի գործակից» is fine | Leading coefficient on the interpolation page stays as written. |
| A54 | «կրկնակի արմատ» is fine | Double root on the nonlinear page stays as written. |
| A55 | «-ը» before a formula | «$x_n$-ը $r$ արմատի», «$S$-ը $f$-ի», «բազմանդամը $x$ կետում»: a following formula counts as a pause, whatever its spoken name starts with. Model's note, not part of the owner's answer: the question was only about words and symbol names that end in a consonant; after a name that ends in a vowel the article stays «-ն» as in rule A1, also before a formula («$k$-ն $f$-ի», «$\ell_k$-ն $x_j$ կետում»; a page builder read A55 as covering these too on 2026-11-14). Lint hints `article-after-symbol`, `article-n-before-formula`. |
| A57 | truncation error = «մեթոդի սխալանք»; important terms also get the English term in brackets | «մեթոդի սխալանք (truncation error)». Applied to the bold defined terms of the four numerical pages. |
| A58 | PSS 1 = «առաջադրանք 1» | Written «Առաջադրանք 1 (PSS 1)»; not «տնային աշխատանք». |
| A59 | pivot = «գլխավոր տարր» (interview of 2026-11-14, linear-systems page) | Partial pivoting = «գլխավոր տարրի ընտրություն». Not «առանցքային տարր». Page unchanged. |
| A60 | forward / back substitution = «ուղիղ / հակադարձ տեղադրում» | Not «ուղիղ / հակադարձ ընթացք». Page unchanged. |
| A61 | induced matrix norm = «մակածված նորմ» | Not «օպերատորային նորմ» (glossary row 699 stays for operator norm in general). Page unchanged. |
| A62 | leading principal minor = «գլխավոր անկյունային մինոր» | The page had «անկյունային մինոր»; changed in all 6 places of `linear-systems.html`. |
| A63 | Sylvester's criterion = «Սիլվեստրի հայտանիշ» | Not «չափանիշ». Page unchanged. |
| A64 | "the method converges / diverges" = the verbs «զուգամիտում է» / «տարամիտում է» | The problem list's adjectives («զուգամետ է») are not used in running text. Page unchanged. |
| A65 | symmetric nodes and formulas = «համաչափ» | «համաչափ հանգույցներ», «Համաչափության հնարք» on the integration page stay; matrices stay «սիմետրիկ մատրից» (glossary row 959). |
| A66 | an upper bound = «վերին եզր» everywhere (glossary row 1033) | First asked about the two places on the integration page (2026-11-14), then about the 11 uses of «վերին գնահատական» as "upper estimate of an error" on the errors, linear-systems and probability pages (2026-11-16): «վերին եզր» everywhere. All 11 changed, and the widget text in `w02.js`. Model's extension, not asked: the paired «ստորին գնահատական» (5 uses on w02, w14, w15 and in `w02.js`) became «ստորին եզր» (glossary row 586) so that the pairs match. |
| A67 | five wordings of the linear-systems page (interview of 2026-11-16) | Fine as written: «ճիշտ ստորին եռանկյունաձև մատրիցները». Changed: the first norm axiom is «դրական որոշյալություն» (was «դրականություն»); «... կարող է $A$-ն «ձգել» վեկտորը» (was «երկարացնել»; the owner: "use ձգել, like to stretch"); the key-idea heading is «Մատրիցի կառուցվածքը հեշտացնում է լուծումը» (was «խնայում է աշխատանք»); the mnemonic «$1$ թվանշանն ուղղաձիգ է, ինչպես սյունը ...» was removed. |
| A68 | eight wordings of the integration page (interview of 2026-11-16) | Fine as written: «սխալանքը փոքրանում է $h$ քայլի աստիճանի պես», «սեղանները չեն հետևում կորին». Changed: «Ստացված $n$-ը երաշխավորում է պահանջված ճշտությունը» (was «... երաշխիք է»); «Գնահատականն այստեղ շատ կոնսերվատիվ է» (was «Գնահատականը երաշխիք է, և այն այստեղ շատ զգույշ է»; the word is the owner's); «Ինչպես խնդիր 4-ում, բավական է ...» (was «Խնդիր 4-ի պես՝»); the folded section title «Ապացույցի գաղափարը» (was «Ավելին՝ որտեղի՞ց են ...»); «... կշիռները միարժեքորեն են որոշվում» (was «որոշվում են միարժեքորեն»); the widget message «Այստեղ n-ը կրկնապատկելիս սխալանքը մեծանում է մոտ 1,6 անգամ, քանի որ n-ը դեռ փոքր է։». Patterns worth remembering: «X-ը երաշխիք է» and «X-ի պես՝» at the start of a sentence were both rejected; the verb goes last («միարժեքորեն են որոշվում»). Not asked and not changed: «Գնահատականը երաշխիք է, ոչ թե ճշգրիտ սխալանք» (integration page) and «Արագ մեթոդները երաշխիք չեն տալիս» (nonlinear page). |
| A71 | the two remaining «երաշխիք» sentences (2026-11-18) | Integration page: «Գնահատականը սխալանքի վերին եզրն է, ոչ թե ճշգրիտ սխալանքը։» (was «Գնահատականը երաշխիք է, ոչ թե ճշգրիտ սխալանք»). Nonlinear page, key-idea heading: «Արագ մեթոդների զուգամիտությունը երաշխավորված չէ։» (was «Արագ մեթոդները երաշխիք չեն տալիս»). So «X-ը երաշխիք է» / «երաշխիք չի տալիս» is avoided everywhere; say what is guaranteed, with «երաշխավորում է» / «երաշխավորված չէ», or name the thing («վերին եզր»). |
| A69 | «դասավորություն» stays on the discrete pages (2026-11-16) | 15 uses on P1, P5, P6, both as the everyday word and for the counting terms («$A_6^2$ դասավորությունն է», «$11!$ դասավորություն»). The glossary's «տեղադրություն» (row 747) is not applied there. |
| A70 | "fix a value" = «ֆիքսել» (2026-11-16) | «ֆիքսված», «ֆիքսենք»; the one «ամրագրենք» on P5 becomes «ֆիքսենք». |
| A72 | style words on the discrete pages (interview of 2026-11-18) | «եզր» for the bounds of a variable too (the «սահման» -> «եզր» change on P7 and P6 stays); method boxes: title «★ Հիշարժան մեթոդ» only, the bold lead-in «Ընդհանուր հնարք՝» is dropped (pages and sheets); «ուստի»: vary about half («հետևաբար», «ուրեմն»), done on P1, P2-3, P4, P5; «հենց» as emphasis stays; «պարզապես» in the sense "nothing more than" stays; «իրականում» for a contrast stays. |
| A74 | terms on the discrete pages (2026-11-18) | preorder = «նախնական կարգ» (not «նախակարգ»); contrapositive = «կոնտրապոզիցիա»; combinations with repetition = «կրկնություններով զուգորդություններ» (as in lecture 6); multinomial coefficient = «պոլինոմիալ գործակից» (as in lecture 6; the course glossary's † row was changed); distinct boxes = «տարբեր արկղեր»; floor of a positive number = «ամբողջ մաս»; a numerical check on a grid = «թվային ստուգում» (not «նմուշ», not «ընտրանք»); «մինիմում / մաքսիմում» and «լոկալ» stay (A79: «մինիմում / մաքսիմում» as nouns; as adjectives «նվազագույն / առավելագույն»); an ordered sum $x_1+\dots+x_k=N$ = «բնական թվի կարգավորված տրոհում»; in the machine picture of composition a machine «գործում է» and «$f\cdot g$-ն նախ կիրառում է $f$-ը» (not «աշխատում», «աշխատեցնում»); «կանոնը գործում է հակառակ ուղղությամբ» is fine. A function is defined as in lecture 4 (definition 29): at most one output for each $x$, «ամենուրեք որոշված» when every element of $A$ has one, otherwise «մասնակի որոշված»; one paragraph says so at the start of P4. |
| A75 | wordings changed on the discrete pages (2026-11-18) | P1: «Դա ամենից հեշտ երևում է աշտարակ կառուցելիս» (was «Սա տեսնելու ամենապարզ ձևն ...»); «տեղեկությունը կարգի մեջ է» and «որից կախված է պատասխանը» (was «կրում է տեղեկությունը»); «կարող է սխալ լինել» / «ճիշտ չլինել» (was «ձախողվել»); «Դատարկ բազմության դեպքը» (was «եզրային դեպքը»); «երկու կողմում էլ» (was «երկու կողմից»); «Դիտեք ... որպես երկու տարբեր «անուն»» (was «Վերաբերվեք ...-ին որպես»). P2-3: «տարբեր գագաթների միջև 2-ցիկլ չկա» (a negative verb after «ոչ մի», also applied on P7: «նրա ոչ մի կողմ զուգահեռ չէ ...»); «$s$-ը յուրաքանչյուր սլաքի կողքին ավելացնում է նրա հակառակը» (was «կրկնապատկում է»); the note heading «Զգուշացում։» (was «Ոչ օրինակ։»). P4: «սյուրյեկտիվ չէ» (was «ոչ սյուրյեկտիվ է»); «Ամեն ինչ հաստատված է ...» (was «Ամենը»). P5: «ծայրերի տղաները»; «... համարների համար $a_i$-ն և $a_j$-ն ունեն նույն մնացորդը»; «... լրացումների ճիշտ $\tfrac{5}{12}$-ում է վերջում տղա մնում»; «վերջանում են $7$-ով»; a predict explanation starts with «Չի կարելի։», not «Ոչ։». P6: one repeated letter takes «կրկնվում է «բ»-ն». P7: «Նախ այդ պայմանից ստացեք կառուցվածք» (was «թողեք, որ այն պարտադրի»); «"Կամ" բառը ցույց է տալիս, որ պետք է կիրառել կցման-արտաքսման սկզբունքը»; «ընդամենը (անդամների գումարը)». P8: «այն բխում է երեք դիտարկումից» (was «երեք դիտարկում պարտադրում է այն»). Patterns: verbs that make a statement or a condition act («հարկադրել», «պարտադրել», «ձախողվել», «կրում է», «թողեք, որ») get replaced by plain ones; «գործում է» is accepted. |
| A76 | wordings confirmed as written (2026-11-18) | «երեք մարդու» (singular also for three named people); «Մեկով սխալ» as a heading; «Արդյունքը դարձնել նոր $\rho$», «Թաքցնել պատասխանները»; «Ահա թե ինչու է ենթադրությունը ճիշտ ընտրված»; the two labels of the recurrence widget («բացարձակ արժեքով մեծ արմատի բաղադրիչը», «$n$ արտադրիչով բաղադրիչը»); the sentence about $t(s(r(\rho)))$ in a self-check answer. |
| A77 | 15 model rewrites on lav-baner, all kept as live (2026-11-23) | Fine as written: «խնամքով ընտրված» (hand-picked); «հայերեն կրկնօրինակմամբ» (dubbed); «լաբորատոր աշխատանքներով»; «Մանրակրկիտ նախապատրաստված»; «Ինտերակտիվ խաղ-բացատրություններ»; «հանդիսատեսին տրված սրամիտ պատասխաններով» (banter); «մեկ տեղում և որոնման հնարավորությամբ»; «շարժում, որի նպատակն է, որ ...»; «ևս 24» on a "show more" button; and the reworded descriptions of Metric Academy, Robert Sahakyants, PyYerevan, LandMark, 3Blue1Brown in Armenian and «Հետաքրքիրը հայերենով». He picked the live version each time but was not asked whether the earlier wording was wrong, so the earlier forms are not banned elsewhere. |

## Decisions of 2026-11-24 (asked while publishing the skill)

| ID | Decision | What it means in practice |
|----|----------|---------------------------|
| A78 | before a word with an unwritten initial «ը» (ստանալ, սկսել, սպասել, զգալ) both articles are fine | Leave «թիվը ստանալ» and «թիվն ստանալ» as written; neither is a correction. |
| A79 | «մինիմում / մաքսիմում» stay as nouns, adjectives take the native words | «ֆունկցիայի մաքսիմումը» is fine; «առավելագույն արժեք», not «մաքսիմում արժեք». «լոկալ» stays (A74). |
| A80 | three house choices are lint hints, not errors | The U+2024 mijaket (A2), a stress mark on a plural imperative (A40) and «-ը» before a vowel sound («Արամը ասաց») are correct Armenian. This guide prefers ASCII `.`, no mark and «-ն»; the lint reports them only with `--style` and they never fail it. |

## Decisions of 2026-11-27 (asked while writing a YouTube description, psychology terms)

| ID | Decision | What it means in practice |
|----|----------|---------------------------|
| A81 | intrusive memory = «ներխուժող (intrusive) հիշողություն» | Trauma memories that keep coming back (as in PTSD); the English term in brackets at the first mention. Used in the correction about «flashbulb memory», which stays in English. |

## Decisions of 2026-11-28 (asked while narrating the limit-of-a-function video)

| ID | Decision | What it means in practice |
|----|----------|---------------------------|
| A82 | "differs by less than ε" = «էպսիլոնից ավելի փոքր չափով» | Say «ֆունկցիայի արժեքը մեկից տարբերվում է էպսիլոնից ավելի փոքր չափով», not «... էպսիլոնից պակաս». Distances likewise: «դելտայից փոքր հեռավորության վրա է», not «դելտայից պակաս է հեռու». |
| A83 | the existence of a limit = «գոյություն ունի / գոյություն չունի» (style choice) | «սահման գոյություն չունի», «այս ֆունկցիայի սահմանը զրո կետում գոյություն չունի», «երկու միակողմանի սահմաններն էլ գոյություն ունեն», not «սահման չկա», «ֆունկցիան սահման չունի», «միակողմանի սահմանները կան». The owner gave it for limits; «կա դրական դելտա» for the quantifier ∃ was not asked about and stays. Answered on 2026-12-04: see A84. |

## Decisions of 2026-12-04 (owner's review of the narrated limit-of-a-function video)

| ID | Decision | What it means in practice |
|----|----------|---------------------------|
| A84 | the quantifiers: ∀ = «ցանկացած», ∃ = «գոյություն ունի» | Read a definition as «Ցանկացած դրական էպսիլոնի համար գոյություն ունի դրական դելտա, այնպիսին, որ ...», not «Ամեն դրական էպսիլոնի համար կա դրական դելտա». The same in prose that states the quantifier («եթե ցանկացած էպսիլոնի համար այդպիսի դելտա միշտ գոյություն ունի», «զրոյին ձգտող ցանկացած այդպիսի հաջորդականության համար»), and in the labels under a formula. Not a quantifier, so unchanged: «ամեն անգամ» (every time), «Կա նաև երկրորդ սահմանում» (there is also). That boundary is Claude's reading, not asked. |

## Decisions of 2026-12-04 (owner's review of the survivorship-bias Short)

| ID | Decision | What it means in practice |
|----|----------|---------------------------|
| A85 | survivorship bias = «փրկվածի մոլորություն» | The name of the bias (statistics, critical thinking): «Սա կոչվում է փրկվածի մոլորություն», title «Փրկվածի մոլորություն». Not «վերապրողի սխալ», a model coinage the owner rejected. Not in the glossary before. |
| A86 | Bulls and Cows (the digit code-breaking game) = «Կովիկներ ու ցուլիկներ» | The game's name, cows first, with the diminutives (owner, 2026-12-04, chosen over «Ցլեր և կովեր», «Ցլեր ու կովեր», «Կովեր ու ցլեր»). One bull = «ցուլիկ» (right digit, right place), one cow = «կովիկ» (right digit, wrong place); after a numeral the noun stays singular: «երկու ցուլիկ ու մեկ կովիկ». |
| A87 | law of diminishing (marginal) utility = «նվազող օգտակարության օրենք» | For popular text (owner, 2026-12-05, a Short about each next cup of water pleasing less): «Տնտեսագիտության մեջ սա կոչվում է նվազող օգտակարության օրենք»; attested in G. Khachatryan, «Տնտեսագիտության տեսություն» (YSU, 2007, p. 197). Chosen over the textbook's full «նվազող սահմանային օգտակարության օրենք» (YSU 2017 manual, p. 63, also called «Գոսենի առաջին օրենք»), which stays right where precision matters; «սահմանային օգտակարություն» = marginal utility. The production idea (diminishing returns) is a different term: «նվազող հատույցի օրենք» is attested in the Armenian Samuelson/Nordhaus (p. 56) though the owner found «նվազող հատույց» doubtful at first; other forms seen: «նվազող արտադրողականության օրենք», «սահմանային արտադրողականության նվազման օրենք». Sources and quotes: ughegh_amprop `_knowledge/short_videos/facts_codex_diminishing_returns_2026-12-05.md`. |
| A88 | reading a binomial coefficient aloud: $\binom{8}{2}$ = «զուգորդություն ութից երկուական» | For narration and spoken text (owner, 2026-12-06, for TTS videos where it comes about 15 times a video): «զուգորդություն ութից երկուական», in general «զուգորդություն էն-ից կա-ական»; the screen shows the formula. Chosen over «ութից երկու» (short, like English "8 choose 2"), «ցե ութից երկու» (the lecture's letter C read aloud) and the full «ութ տարրից երկուական զուգորդությունների թիվը» every time. In written text keep the formula itself. |
| A89 | cuts in a video (a change of shot) = «կադրերի փոփոխություն», not «կադրափոխություն» | For popular text about TV and video (owner, 2026-12-09, reviewing a Short on fast kids' shows): «անընդհատ շարժում և կադրերի շատ հաճախակի փոփոխություն», on screen «կադրերի հաճախակի փոփոխություն». The compound «կադրափոխություն» was a model coinage. «կադր» itself stays («նոր կադր», «արագ կադրեր»). |
| A90 | pitch is «բարձր / ցածր հաճախության ձայն», not «բարձր / ցածր ձայն» | «բարձր ձայն» and «ցածր ձայն» read as loud and quiet. For pitch say the frequency (owner, 2026-12-09, reviewing a Short on noise-cancelling headphones: "its like its about volume not frequency (hachaxutun)"): «Դղրդյունը ցածր հաճախության ձայն է՝ օդը տատանվում է դանդաղ», «բարձր հաճախության ձայների ալիքները», «Ցածր հաճախությունների դեմ՝ էլեկտրոնիկան, բարձրերի դեմ՝ բարձիկը»; screen labels «ցածր հաճախություն» / «բարձր հաճախություն». Explain «հաճախություն» once in plain words where the audience is general. |
| A91 | "now ... now" (alternately) in popular narration: not «մերթ ... մերթ» | The owner did not recognise «մերթ ... մերթ» in narration ("whats even mert u say"; 2026-12-09): it is correct literary Armenian but too bookish for spoken text. He chose «սեղմում է ու նոսրացնում, նորից ու նորից» over «հերթով սեղմում է ու նոսրացնում» and the spoken «մեկ սեղմում է, մեկ նոսրացնում». In written, literary text «մերթ ... մերթ» stays correct. |
| A92 | roller coasters in popular narration = «ամերիկյան ատրակցիոններ» | Owner, 2026-12-10, for a Short on why people like spicy food, chosen over «ամերիկյան բլուրներ» and plain «ատրակցիոններ»: «Նույն կերպ ենք վայելում ամերիկյան ատրակցիոնները և սարսափ ֆիլմերը». |
| A93 | capsaicin = «կապսաիցին», a receptor (biology) = «ընկալիչ», benign masochism = «անվնաս մազոխիզմ» | Owner, 2026-12-10, approved as drafted for the same Short: «Պղպեղը կծու է դարձնում կապսաիցին կոչվող նյութը», «Նրանց ընկալիչները բացվում են», «Ամենահայտնի բացատրությունը կոչվում է «անվնաս մազոխիզմ»» (Rozin's term, also the on-screen title). |
| A94 | before a word with an unwritten initial ը, the owner chose «-ը»: «ուղեղը ստանում է», not «ուղեղն ստանում է» | Owner, 2026-12-10, reviewing narration ("not ուղեղն but ուղեղը"). A78 says both articles are correct there; this records which one the owner picks in narration. One case so far: treat it as the default for spoken text and ask if a case looks different. |
| A95 | «իրականում» for a contrast is fine in popular narration too, not only in math teaching text (A72) | Owner, 2026-12-10, asked to add it: «քրտնում ես, աչքերդ արցունքոտվում են, բայց իրականում ոչինչ չի այրվում». The lint's `filler-actually` hint stays a hint; keep the word where it marks a real contrast (appearance against reality). |
| A96 | a contact lens in popular narration = «լինզա» (first mention «կոնտակտային լինզա»); an optical lens and the eye's own lens stay «ոսպնյակ» | Owner, 2026-12-11, reviewing a Short on glasses and contact lenses ("u can use the word լինզա for the lenses"): «իսկ սովորական կոնտակտային լինզան՝ ոչ», «հեռատեսները լինզա կրել չեն կարող», «Լինզա պատրաստողները»; but «ուռուցիկ ոսպնյակ», «աչքի ներսի ոսպնյակը». Forms: լինզան, լինզայով, լինզայի, լինզաներ. |
| A97 | computer scientist = «ինֆորմատիկայի մասնագետ», not «ինֆորմատիկոս» | Owner, 2026-12-11, reviewing the 100 prisoners video: «այս խնդիրն առաջադրած ինֆորմատիկայի երկու մասնագետներից մեկը». |
| A98 | the pause prompt in videos = «Դադար տվեք և մտածեք», not «Կանգնեցրեք տեսանյութը (և փորձեք)» | Owner, 2026-12-11 (100 prisoners video): in the narration and on the predict cards; «հիմա դադար տվեք և մտածեք». The discrete videos' cards and narration still say «Կանգնեցրեք տեսանյութը և փորձեք» (not voiced yet; to switch when they are next touched). |
| A99 | read ln 2 as «լոգարիթմ երկու», not «երկուսի (բնական) լոգարիթմ» | Owner, 2026-12-11: "say logarithm 2 ... its more natural in armenian that way". Build the sentence so the phrase stays whole: «իսկ այդ մակերեսը բնական լոգարիթմ երկու է», «մակերեսը նույնն է՝ լոգարիթմ երկու», «հավանականությունը մեծ է, քան մեկ հանած լոգարիթմ երկու». |
| A100 | "a loop has no first element" = «ցիկլն առաջին արկղի (տարրի) գաղափար չունի, դիրքը կարևոր չէ», not «առաջին արկղ չունի» | Owner, 2026-12-11 (counting cycles of a permutation as rows written from any starting box). |
| A101 | "leave without saying a word" = «առանց ոչ մի բան ասելու», not «առանց մի բառի» | Owner, 2026-12-11: «և դուրս գալ առանց ոչ մի բան ասելու». The lint's `negative-word-without-negative-verb` hint fires on it; the owner's wording stands. |
| A102 | the closing question of a video = «Մի հարց տանը մտածելու համար, պատասխանը գրեք մեկնաբանություններում։ Իսկ ի՞նչ կլինի, եթե ...» | Owner, 2026-12-11 (100 prisoners video); on screen «Մի հարց տանը մտածելու համար» and «Պատասխանը գրեք մեկնաբանություններում». |
| A103 | the viewer-addressed possessive on screen is capitalised: «Ձեր» | Owner, 2026-12-11: «1. բացեք Ձեր համարով արկղը», «սկսեք Ձեր արկղից», «միշտ վերադառնում է Ձեր համարին». On-screen labels only; the narration is spoken and unaffected. |
| A104 | the name of a well-known problem keeps the plural: «Հարյուր բանտարկյալների խնդիրը», not «Հարյուր բանտարկյալի խնդիրը» | Owner, 2026-12-11: an exception to the numeral + singular rule (G3) for the name of the problem as a set phrase; inside a sentence the singular stays («հարյուր բանտարկյալ, հարյուր արկղ»). |
| A105 | prisoners who win are «ազատ կարձակվեն», not «ազատ են» | Owner, 2026-12-11 (100 prisoners, draft 4): «Եթե բոլոր հարյուրը գտնեն, բոլորն ազատ կարձակվեն». |
| A106 | "a few details" before the rules of a puzzle = «Որոշ մանրամասներ», not «Մի քանի մանրամաս» | Owner, 2026-12-11. |
| A107 | "those on one loop" (all members of the same cycle) = «նույն ցիկլի վրա գտնվողները», not «մեկ ցիկլի վրա գտնվողները» | Owner, 2026-12-11: «մեկ» reads as "on one (some) loop"; «նույն» says it is the same loop for all of them. |
| A108 | a computer simulation = «համակարգչով արել ենք սիմուլյացիա», not «համակարգիչը խաղացել է» | Owner, 2026-12-11: «Համակարգչով արել ենք սիմուլյացիա՝ տասը հազար խաղ, ամեն անգամ հարյուր բանտարկյալով». |
| A109 | a tiny decimal is read digit by digit, with the count of zeros: «զրո ամբողջ, զրո, զրո, զրո, և այդպես քսանութ հատ զրո, հետո յոթանասունինը տոկոս է», not «զրո ամբողջ է, հետո՝ երեսուն զրո» | Owner, 2026-12-11. Count the zeros in the unit that is spoken: 2^-100 is 0.(30 zeros)79 as a probability, 0.(28 zeros)79 as a percent. |
| A110 | a pattern of coin flips (heads, heads, tails) = «հաջորդականություն» | Owner, 2026-12-12 (Penney's game video), chosen over «կոմբինացիա» and «եռյակ»: «ում հաջորդականությունն առաջինը հայտնվի, նա էլ հաղթում է». |
| A111 | a pattern that "overlaps itself" = its end is also a beginning: «վերջը նաև սկիզբ է» | Owner, 2026-12-12 (Penney's game video), chosen over «համընկնում է ինքն իր հետ» and «վերադրվում է ինքն իր վրա»: «Ղուշ, ղուշի վերջը կարող է լինել նաև հաջորդ ղուշ, ղուշի սկիզբը», and for two patterns «որտեղ է մեկի վերջը նաև մյուսի սկիզբը». |
| A112 | "come in clumps" (events bunched in a sequence) = «հայտնվում է խմբերով» | Owner, 2026-12-12 (Penney's game video), chosen over «կույտերով» and «իրար կպած»: «այն հայտնվում է խմբերով, և խմբերի միջև երկար դադարներ են լինում». |
| A113 | a spoken coin pattern takes its case ending on the last word | Owner, 2026-12-12 (Penney's game video): «Գիր, ղուշ, ղուշը հաղթում է ղուշ, ղուշ, գիրին», «ղուշ, գիրի վերջը», without adding a noun («... հաջորդականությունը») each time. |

Rows about the source repo's pages rather than language (A56, A73, and three unnumbered rows on publishing solutions, showing solutions by default and the discrete sweep) were removed on 2026-11-24; they remain in the history of sample_problems_qysu.

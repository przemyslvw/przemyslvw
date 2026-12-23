<p align="center">
  <a href="https://baluarte.pl/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/banner-pl-dark.gif">
      <img alt="Baluarte i majdak.online - automatyzacja AI, która nie wypuszcza Twoich danych z firmy" src="assets/banner-pl-light.gif" width="1000">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://baluarte.pl/">baluarte.pl</a> · <a href="https://majdak.online/">majdak.online</a> · <a href="https://www.majdak.online/o-mnie">o mnie</a>
</p>

### Przemysław Majdak, założyciel [Baluarte](https://baluarte.pl/)

Wdrażam w firmach automatyzację AI, która działa na ich własnym serwerze: RAG na firmowych dokumentach, lokalne modele, chatboty i integracje. Potem sprawdzam, czy da się to zaatakować. Od ponad 18 lat zajmuję się full-stackiem i bezpieczeństwem, jestem członkiem ISSA Polska.

**Czym się zajmuję**

- **Automatyzacja AI on-premise.** Lokalne LLM, RAG, chatboty, integracje MCP. Dane klienta nie trafiają do chmury. Przykład wdrożenia: [AI w kancelarii](https://www.majdak.online/kancelarie/case).
- **Bezpieczeństwo aplikacji i AI.** Testy penetracyjne aplikacji webowych i API, red teaming systemów LLM, prompt injection w języku polskim.
- **Aplikacje web i self-hosting.** Od frontendu przez backend po VPS, Dockera i CI/CD.

### Projekty

| Projekt | Co robi |
|---|---|
| [ReconMasterPro](https://github.com/przemyslvw/ReconMasterPro) | Rozszerzenie Burp Suite (Java, Montoya API) do pasywnego rekonesansu: wykrywa endpointy, technologie z dopasowaniem CVE, problemy z CORS, schematy GraphQL i sekrety. Opcjonalnie dodaje analizę AI na lokalnym modelu. |
| [juice-shop-pentest-framework](https://github.com/przemyslvw/juice-shop-pentest-framework) | Pentest OWASP Juice Shop w podejściu "automation first": każda podatność ma skrypt PoC (Python, Playwright). Metodyka oparta na WSTG i ASVS. |
| [pixel-flotilla](https://github.com/przemyslvw/pixel-flotilla) | Układ pixel-art dla Herdr: równoległe sesje agentów AI latają po ekranie jako statki. |

### Wkład w open source

Scalone pull requesty:

- **Chatwoot**: polskie znaki wpisywane z AltGr wywoływały skróty klawiszowe ([#15271](https://github.com/chatwoot/chatwoot/pull/15271))
- **sigstore/model-transparency** (podpisywanie modeli ML): brakująca zależność pyOpenSSL ([#686](https://github.com/sigstore/model-transparency/pull/686))
- **ESP32Marauder**: cache ustawień w RAM zamiast parsowania całego JSON-a (i alokacji na stercie) przy każdym odczycie ustawienia ([#1205](https://github.com/justcallmekoko/ESP32Marauder/pull/1205))
- **PhotoCraft** (edytor zdjęć w Rust): odczyt i zapis klatek DPX ([#4104](https://github.com/storytold/photocraft/pull/4104)), ostrzeżenie o utracie bitów przy zapisie DPX/Cineon ([#8793](https://github.com/storytold/photocraft/pull/8793)), fonty w imporcie SVG ([#4219](https://github.com/storytold/photocraft/pull/4219))

Zgłoszone błędy w narzędziach do bezpieczeństwa AI:

- **NVIDIA garak**: dla języków innych niż angielski skaner zaniżał liczbę udanych prompt injection ([#2307](https://github.com/NVIDIA/garak/issues/2307), [pomiar na blogu](https://www.majdak.online/blog/garak-po-polsku-zero-procent-ktore-klamie))
- **NVIDIA NeMo Guardrails**: wykrywanie jailbreaków bez LLM nie rozpoznawało ich odpowiedników w języku polskim ([#2570](https://github.com/NVIDIA-NeMo/Guardrails/issues/2570))
- **NVIDIA SkillSpector**: analizatory statyczne przepuszczały prompt injection po polsku ([#1028](https://github.com/NVIDIA/SkillSpector/issues/1028))
- **sigstore/model-transparency**: hashowanie ignorowało ustawienie `allow_symlinks` ([#688](https://github.com/sigstore/model-transparency/issues/688), naprawione w [#704](https://github.com/sigstore/model-transparency/pull/704))
- **OpenSSF model-signing-spec**: brak testu zgodności dla nazw zasobów z `../` ([#19](https://github.com/ossf/model-signing-spec/issues/19), [opis na blogu](https://www.majdak.online/blog/resolve-nie-wystarczyl-path-traversal-podpis-modelu))

### Pomiary z bloga

- [Cztery modele w RAG-u na RTX 5090: najszybszy nie wygrał](https://www.majdak.online/blog/cztery-modele-rag-rtx-5090-szybszy-nie-wygral)
- [Polskie znaki w małym modelu OCR: 20 minut treningu na syntetyku](https://www.majdak.online/blog/polskie-znaki-maly-model-ocr-fine-tuning)
- [Red Teaming AI: plan red teamu AI w kancelarii](https://www.majdak.online/blog/red-teaming-ai-00-recenzja)

Chcesz wdrożyć AI bez wysyłania danych do chmury? [Umów bezpłatny audyt](https://baluarte.pl/).

<details>
<summary>English</summary>
<p align="center">
  <a href="https://baluarte.pl/en/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/banner-en-dark.gif">
      <img alt="Baluarte and majdak.online - AI automation that never lets your data leave the company" src="assets/banner-en-light.gif" width="1000">
    </picture>
  </a>
</p>

**Przemysław Majdak, founder of [Baluarte](https://baluarte.pl/en/).** I build AI automation that runs on the client's own servers (RAG over company documents, local LLMs, chatbots, MCP integrations) and then test whether it can be attacked. 18+ years in full-stack development and security, ISSA Poland member.

- **Projects:** [ReconMasterPro](https://github.com/przemyslvw/ReconMasterPro) (Burp Suite passive recon extension), [juice-shop-pentest-framework](https://github.com/przemyslvw/juice-shop-pentest-framework) (automation-first pentest PoCs), [pixel-flotilla](https://github.com/przemyslvw/pixel-flotilla) (Herdr layout for AI agent sessions).
- **Merged contributions:** Chatwoot ([#15271](https://github.com/chatwoot/chatwoot/pull/15271)), sigstore/model-transparency ([#686](https://github.com/sigstore/model-transparency/pull/686)), ESP32Marauder ([#1205](https://github.com/justcallmekoko/ESP32Marauder/pull/1205)), PhotoCraft ([#4104](https://github.com/storytold/photocraft/pull/4104), [#4219](https://github.com/storytold/photocraft/pull/4219), [#8793](https://github.com/storytold/photocraft/pull/8793)).
- **AI security reports:** non-English prompt injection and jailbreak detection gaps in NVIDIA [garak](https://github.com/NVIDIA/garak/issues/2307), [NeMo Guardrails](https://github.com/NVIDIA-NeMo/Guardrails/issues/2570) and [SkillSpector](https://github.com/NVIDIA/SkillSpector/issues/1028); model signing issues in [sigstore](https://github.com/sigstore/model-transparency/issues/688) and the [OpenSSF spec](https://github.com/ossf/model-signing-spec/issues/19).
</details>

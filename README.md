# JustMyClass

> **Google Classroom için yerel öncelikli, yapay zekâ destekli masaüstü çalışma alanı.**
> Bağımsız, güvenli ve yüksek performanslı bir Electron + React 19 + TypeScript uygulaması.
>
> *A local-first, AI-assisted desktop workspace for Google Classroom — an independent, secure, high-performance Electron + React 19 + TypeScript application.*

[![Release](https://img.shields.io/badge/Release-v0.0.1-brightgreen.svg)](https://github.com/MrSpy00/JustMyClass/releases/tag/v0.0.1)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Geliştirici](https://img.shields.io/badge/Geli%C5%9Ftirici-MrSpy-red.svg)](https://github.com/MrSpy00)
[![Repository](https://img.shields.io/badge/GitHub-MrSpy00%2FJustMyClass-black.svg)](https://github.com/MrSpy00/JustMyClass)
[![Electron](https://img.shields.io/badge/Electron-35-47848F.svg)](https://www.electronjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB.svg)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6.svg)](https://www.typescriptlang.org/)

<p>
  <a href="#turkce"><img src="docs/assets/flag_tr.svg" alt="Türkçe" width="22" height="15" valign="middle" /> <strong>Türkçe</strong></a>
  &nbsp;&nbsp;•&nbsp;&nbsp;
  <a href="#english"><img src="docs/assets/flag_gb.svg" alt="English" width="22" height="15" valign="middle" /> <strong>English</strong></a>
</p>

---

<a id="turkce"></a>
## <img src="docs/assets/flag_tr.svg" alt="Türkçe" width="28" height="19" valign="middle" /> Türkçe

### 🌟 Öne Çıkan Özellikler

- **Yerel Öncelikli Mimari (Local-First):** Verileriniz (sınıflar, duyurular, ödevler, rubrikler, teslimler ve taslaklar) yerel cihazınızda işletim sistemi seviyesinde AES-256-GCM ile şifrelenerek saklanır.
- **22+ Yapay Zekâ Sağlayıcısı & Kesintisiz Araç Yürütme:** Google Gemini, Anthropic Claude, OpenAI, Groq, DeepSeek, xAI, Mistral, Ollama ve yerel modeller. Araç çağrıları (tool calls) artık **her sağlayıcının kendi yerel protokolü** ile yürütülür; model "yapacağım" deyip ham JSON basıp durmaz.
- **Zengin Dosya & Medya Görüntüleyici:**
  - **PDF:** Gerçek akış çözümleme (Flate / LZW-sonrası / ASCII85 / RunLength), CP1252-WinAnsi ve Türkçe karakter kodlamaları, `ToUnicode` CMap desteği. Tırnak/tire yoğun sayfalar dahil **hiçbir metin satırı kaybolmaz**.
  - **DOCX / ODT:** Paragraflar, listeler, tablolar, sekme ve satır kırılmaları, kısa tire ve özel karakterler dönüştürülerek okunur.
  - **PPTX / ODP:** Slaytlar **tek tek** gezinilir (kaydırmalı veya tek tek mod). Sıralama `presentation.xml` + paket ilişkilerinden gelir; yeniden düzenlenmiş sunumlarda dosya adı sırası yanıltmaz. Başlıklar gerçek başlık yer tutucularından okunur, `_rels` klasörleri "slayt" sanmaz.
  - **XLSX / XLSM:** Sayfa adları paket ilişkilerinden çözülür, ortak metinler (`sharedStrings`) hücrelere bağlanır; ekranda `0`, `1` ham indeksleri görünmez.
  - **Kod & Metin:** Prism.js tabanlı, tema uyumlu syntax highlighting, satır numaralandırması, metin içi arama ve yatay kaydırma.
  - **Görseller:** PNG/JPEG/GIF/BMP/WEBP/TIFF/SVG boyutları okunur; indirme, "Varsayılan uygulamada aç", "Klasörde göster" ve yapay zekâya doğrudan görsel/OCR analizi.
  - **Bağlantılar:** Metin içindeki tüm bağlantılar (normal, YouTube dahil) güvenli biçimde tıklanabilir. YouTube bağlantıları uygulama içinde oynatılır; ayrıca "Tarayıcıda İzle", "Bağlantıyı Kopyala" ve "Classroom'da Aç" seçenekleri sunulur.
- **Veri Asla Silinmez:** Şifreli depo veya anahtar kasası okunamaz hale gelirse uygulama dosyayı **silmez**; `.unreadable.<zaman>.bak` olarak yedekler, yazma işlemlerini durdurur ve Ayarlar > Gizlilik > **Depolama sağlığı** panelinde açık bir açıklama gösterir.
- **Akıllı ve Çakışmasız Panel Yerleşimi:** Yan paneller (Dersler ve Yapay Zekâ Asistanı) kapatıldığında üst yardımcı şerit üzerinden tek tıkla geri açılabilir; hiçbir buton veya içerik örtüşmez, altında kaybolmaz.
- **Kusursuz Windows Entegrasyonu:** Başlangıç, protokol, kaldırma ve DMG ekranlarında ad **yalnızca ve tam olarak** `JustMyClass` olarak görünür (sürüm numarası eklenmez).
- **Siyah & Mor Yetkilendirme Sayfaları:** Google Classroom OAuth 2.0 PKCE bağlantısı sırasında hem başarılı hem hata ekranı aynı siyah + mor tasarım dilini kullanır.
- **GitHub Releases Otomatik Güncelleme:** Sürüm bilgisi doğrudan GitHub Releases API'sinden okunur; indirme ve kurma desteklenir. Kullanıcıya **asla iç dosya adı** (`latest.yml` vb.) gösterilmez — hatalar düz Türkçe cümlelere çevrilir.
- **16 Semantik Tema & Çift Dil:** Türkçe ve İngilizce tam dil desteği, yüksek kontrast ve modern çalışma alanı estetiği.

---

### 🔒 Güvenlik Modeli

| Konu | Uygulama & Koruma Düzeyi |
| --- | --- |
| **Ana Anahtar** | Uygulamaya özel rastgele 32 bayt (AES-256). Sabit parola veya depodaki tuzlardan türetilmez. |
| **Anahtar Kasası** | Electron `safeStorage` ile işletim sistemi kasasına sarılır: Windows **DPAPI**, macOS **Keychain**, Linux **libsecret**. |
| **Veri Şifreleme** | Sınıflar, ödevler, rubrikler, teslimler, taslaklar ve ayarlar **AES-256-GCM** ile şifrelenir. |
| **API Anahtarları** | Anahtar karakterleri arayüze hiçbir zaman düz metin aktarılmaz; yalnızca SHA-256 parmak izi gösterilir. |
| **İçerik Yönlendirme (CSP)** | Oturum seviyesinde sıkı CSP: `default-src 'none'`, `object-src 'none'`, `connect-src 'none'`, üretimde satır içi script engeli. |
| **Ağ İzolasyonu** | Web ve API istekleri yalnızca ana süreçte (`electron/main`) kontrollü HTTP istemcisiyle yürütülür; renderer süreci yalıtılmıştır. |
| **Sıfır Sızıntı Politikası** | Açık kaynak deposunda hiçbir gizli anahtar, `.env` dosyası veya kişisel belirteç yer almaz. |

---

### 💾 Veri Güvenliği ve Kurtarma

Uygulama verisi **tek bir çözümlenmiş klasörden** yönetilir (`electron/services/dataDir.ts`). Çözümleme sırası:

1. `app.getPath('userData')` — normal durum
2. `app.getPath('appData')/JustMyClass`
3. `~/.jmc_data`
4. `os.tmpdir()/JustMyClass` — son çare

Kritik noktalar:

- **Kurulum klasörü asla veri deposu olarak kullanılmaz.** `process.cwd()` hiçbir yerde veri yolu olarak geçmez (Program Files gibi yazılamaz klasörlerde veri "kaybolması" sorununun kök nedeniydi).
- **Veri içeren klasör her zaman önceliklidir.** Bir aday yazılabilir ama boşsa, veri barındıran diğer aday seçilir; aksi hâlde uygulama "boş" açılır ve veri kaybolmuş gibi görünür.
- **Kurulum (uninstall) verileri silmez.** Hem NSIS betiği hem de paket yapılandırması, kaldırma sırasında `%APPDATA%\JustMyClass` klasörünü **silmez**. Kaldırmak istemiyorsanız verileriniz durur.
- **Çıkış yapmak verileri silmez.** Oturumu kapatmak yalnızca Google oturumunu sonlandırır; yerel sınıf/ödev verisi korunur.
- **Bozuk depoda veri yok edilmez.** Okunamayan şifreli dosya `.unreadable.<zaman>.<neden>.bak` olarak yedeklenir, yeni anahtar yazılmaz, yazma işlemleri engellenir ve kullanıcı bilgilendirilir.

Tanı bilgisi **Ayarlar → Gizlilik → Depolama sağlığı** bölümünde görülebilir: sürüm, çalışma modu, veri klasörü yolu, anahtar dosyası konumu ve olası sorunlar.

---

### 📦 Kurulum ve İndirme

En güncel sürümleri [GitHub Releases](https://github.com/MrSpy00/JustMyClass/releases) sayfasından indirebilirsiniz:

| Paket | Açıklama |
| --- | --- |
| **`JustMyClass-Setup-0.0.1-x64.exe`** | **Önerilen Kurulum Sihirbazı:** Kurulum dizinini, masaüstü/başlat menüsü kısayollarını ayarlar ve otomatik kaldırıcı ile gelir. Kaldırma verilerinizi **silmez**. |
| **`JustMyClass-Portable-0.0.1.exe`** | **Taşınabilir Sürüm:** Kurulum gerektirmez, USB bellekten veya doğrudan çift tıklanarak çalıştırılabilir. |

---

### 🤖 Desteklenen Yapay Zekâ Sağlayıcıları

JustMyClass, **22 farklı yapay zekâ sağlayıcısını** tam kapsamlı ve kısıtlamasız olarak destekler. Sabit, eski veya yapay model sınırlandırmaları bulunmaz: **Dinamik Model Mimarisi** sayesinde sağlayıcı API anahtarınızı girdiğiniz anda modeller doğrudan ilgili sağlayıcının güncel API'sinden (`/v1/models`, Google AI Studio `v1beta/models` veya yerel sunucu listesi) anlık çekilir. Sağlayıcının kullanıma sunduğu tüm yeni, güncel, akıl yürütme (reasoning) ve önizleme modelleri otomatik olarak listenize yansır; sağlayıcı tarafından kapatılan veya kullanılamayan modeller dinamik olarak listeden düşer.

| Sağlayıcı | Kimlik | Model Tipleri / Destek Kapsamı |
| --- | --- | --- |
| **Google Gemini** | `gemini` | Google AI Studio API'sindeki tüm güncel modeller (Gemini 2.5 Flash, 2.5 Pro, Flash-Lite, 3.x ve 3.1 Pro önizleme sürümleri dâhil tüm API modelleri). |
| **Anthropic** | `anthropic` | Anthropic Console API üzerindeki tüm modeller (Claude 3.7 Sonnet, Claude 3.5 Sonnet / Haiku, Claude 3 Opus ve yayınlanan tüm güncel seriler). |
| **OpenAI** | `openai` | OpenAI API üzerindeki tüm modeller (GPT-4.5, GPT-4o, GPT-4o-mini, o1, o3, o3-mini serileri ve gelecekte yayınlanacak tüm modeller). |
| **Groq** | `groq` | LPU donanım hızlandırmalı ultra hızlı çıkarım; API üzerindeki tüm güncel Llama, DeepSeek R1 Distill, Qwen modelleri (ücretsiz katman destekli). |
| **DeepSeek** | `deepseek` | DeepSeek API üzerindeki tüm modeller (DeepSeek-V3 `deepseek-chat`, DeepSeek-R1 `deepseek-reasoner` ve güncel tüm sürümler). |
| **xAI (Grok)** | `xai` | xAI Console API üzerindeki tüm modeller (Grok-3, Grok-2, Grok-Vision ve güncel seriler). |
| **Mistral AI** | `mistral` | Mistral API üzerindeki tüm modeller (Mistral Large, Codestral, Pixtral, Mistral Small ve tüm güncel seriler). |
| **OpenRouter** | `openrouter` | Tek bir API anahtarı ile 300+'den fazla küresel yapay zekâ modeline doğrudan, anlık ve dinamik erişim. |
| **DeepInfra** | `deepinfra` | Yüksek verimli serverless çıkarım API'si; tüm güncel açık kaynaklı ve optimize modeller. |
| **Cerebras** | `cerebras` | Wafer-Scale Engine (CS-3) LPU mimarisiyle çalışan tüm güncel Llama ve açık ağırlıklı modeller. |
| **Together AI** | `together` | Together Inference API üzerinden sunulan yüzlerce açık kaynaklı, ince ayarlı ve özel çıkarım modeli. |
| **SiliconFlow** | `siliconflow` | Geniş açık ağırlıklı model kütüphanesi (DeepSeek, Qwen, Llama serileri ve özel çıkarımlar). |
| **Novita AI** | `novita` | Serverless yapay zekâ çıkarım modelleri ve OpenAI uyumlu tüm güncel modeller. |
| **Fireworks AI** | `fireworks` | Fireworks GenAI platformu üzerinden optimize edilmiş tüm güncel açık ve özel modeller. |
| **NVIDIA NIM** | `nvidia` | NVIDIA AI Foundation ve NIM mikroservisleri üzerinden sunulan yüksek başarımlı kurumsal modeller. |
| **Alibaba Cloud** | `alibaba` | DashScope API üzerinden sunulan tüm Qwen (Tongyi Qianwen) serisi modeller ve varyantları. |
| **Moonshot AI** | `moonshot` | Kimi serisi ve uzun bağlam pencereli akıllı çıkarım modelleri. |
| **Zhipu AI** | `zhipu` | GLM serisi (ChatGLM / GLM-4) çok dilli ve akıl yürütme modelleri. |
| **Venice AI** | `venice` | Gizlilik ve sansürsüzlük odaklı, sıfır log kayıtlı yapay zekâ çıkarım modelleri. |
| **Ollama** | `ollama` | **Yerel (Local):** API anahtarı gerektirmez; kendi donanımınızda çevrimdışı çalışan tüm modeller. |
| **LM Studio** | `lmstudio` | **Yerel (Local):** Yerel OpenAI uyumlu sunucu üzerinden indirilen tüm GGUF modeller. |
| **llama.cpp** | `llamacpp` | **Yerel (Local):** Hafif C++ yerel çıkarım sunucusu (`/v1` uç noktası) ile yerel modeller. |

#### Araç (Tool) Çağrısı Desteği

| Sağlayıcı | Protokol |
| --- | --- |
| Gemini | `functionCall` + `thoughtSignature` (önceki tur imzasıyla birlikte geri oynatılır) |
| Anthropic | `tool_use` / `tool_result` blokları, doğru `index` eşlemesiyle akış (SSE) |
| OpenAI | `tool_calls` / `role: "tool"` mesajları |

Model metin içinde araç çağrısı JSON'u basmaya çalışırsa ham JSON kullanıcıya gösterilmez; bunun yerine açıklayıcı bir bilgilendirme akışa yazılır. Araç desteklemeyen modeller için çağrı mekanizması kapalıdır.

---

### 🎓 Google Classroom Bağlantısı

Google Classroom entegrasyonu standart OAuth 2.0 PKCE akışıyla, tarayıcı üzerinden güvenli bir şekilde yapılır:

1. Uygulamayı ilk kez açtığınızda veya Ayarlar > Hesaplar sekmesinden "Google ile Bağlan" butonuna tıklayın.
2. Açılan tarayıcı sekmesinde okul/eğitim Workspace hesabınızı seçin.
3. İstenen salt-okunur ders ve ödev erişim izinlerini onaylayın.
4. Başarılı onay sonrası uygulama otomatik olarak sınıflarınızı ve ödevlerinizi yerel diskinize senkronize eder.

Oturum kalıcı olarak saklanır; uygulamayı kapatıp yeniden açtığınızda tekrar giriş yapmanız gerekmez. Senkronizasyon hataları sol üstteki şeritte görünür ve **X** düğmesiyle kapatılabilir; ders/ödev listesi hataları ile senkronizasyon hataları ayrı ayrı yönetilir.

---

### 🛠️ Geliştirici Ortamı (Development)

Projeyi yerel ortamınızda kaynak koddan derlemek veya katkıda bulunmak için:

#### Gereksinimler

- **Node.js**: v20.0.0 veya üzeri
- **pnpm**: v9.0.0 veya üzeri

```bash
# Depoyu klonlayın
git clone https://github.com/MrSpy00/JustMyClass.git
cd JustMyClass

# Bağımlılıkları yükleyin
pnpm install

# Geliştirme modunu başlatın
pnpm dev

# Tip denetimi ve testleri çalıştırın
pnpm typecheck
pnpm test

# Windows Setup ve Portable paketlerini derleyin
pnpm build:win
```

Windows kullanıcıları için kök dizindeki `build.bat` aracı ile tüm adımlar menüden yürütülebilir:

```bat
build.bat dev       # Geliştirme sunucusunu açar
build.bat test      # Typecheck + Vitest testlerini koşturur
build.bat build     # Kurulum ve taşınabilir exe derlemelerini alır
```

#### Test Kapsamı

176 Vitest testi, saf Node.js (harici bağımlılık yok) ayıklayıcılarını ve veri servislerini kapsar:

| Test dosyası | Kapsam |
| --- | --- |
| `tests/documentExtraction.test.ts` | PDF/DOCX/XLSX/PPTX çözümleme, ZIP merkezi dizini, görsel ölçüleri |
| `tests/dataDir.test.ts` | Veri klasörü çözümlemesi, `process.cwd()` yasağı, veri içeren klasör önceliği |
| `tests/storageService.test.ts` | Bozuk depo **korunur** (silinmez) |
| `tests/vaultService.test.ts` | Bozuk kasa **korunur** (silinmez) |
| `tests/authService.test.ts` | Çıkış yapmak veri silmez |
| `tests/updateService.test.ts` | Güncelleme hata mesajlarında iç dosya adı sızmaz |

---

### 🔏 Kod İmzalama (SmartScreen)

Windows, imzasız `.exe` dosyalarında **"Windows korumanızı sağlıyor"** uyarısı gösterir. Bu Microsoft'un zorunlu bir güvenlik kontrolüdür ve **uygulama tarafından kapatılamaz**.

Projede imza altyapısı hazırdır: `npm run build:win` komutu

1. ortamda kod imzalama sertifikası olup olmadığını denetler,
2. varsa paketleri imzalı üretir,
3. üretilen **her** `.exe`'nin imzasını doğrular (SmartScreen'in baktığı Authenticode),
4. imzalama istendiği hâlde bir paket imzasız çıkarsa **derlemeyi başarısız** yapar.

Sertifikayı tanımladığınız andan itibaren imza otomatik uygulanır — kod değişikliği gerekmez:

```powershell
$env:CSC_LINK         = "C:\sertifikalar\justmyclass.pfx"
$env:CSC_KEY_PASSWORD = "<parola>"
npm run build:win
```

Doğrulamak için: `npm run verify:sign`

Ayrıntılı sertifika rehberi (EV/OV farkı, fiyat, CI kurulumu, sık karşılaşılan sorunlar): **[`docs/IMZA.md`](docs/IMZA.md)**

> **Şu anki durum:** Sertifika alınmadığı için yayınlanan paketler **imzasızdır** ve SmartScreen uyarısı gösterecektir. Kullanıcılar uyarıyı **"Daha fazla bilgi" → "Yine de çalıştır"** ile geçebilir.

---

### 📄 Lisans

Bu proje [MIT Lisansı](LICENSE) kapsamında açık kaynak olarak lisanslanmıştır.
Copyright (c) 2026 MrSpy.

---

<a id="english"></a>
## <img src="docs/assets/flag_gb.svg" alt="English" width="28" height="19" valign="middle" /> English

### 🌟 Highlights

- **Local-First Architecture:** Your data (classes, announcements, assignments, rubrics, submissions and drafts) is stored on your device, encrypted at rest with AES-256-GCM at the operating-system level.
- **22+ AI Providers & Native Tool Execution:** Google Gemini, Anthropic Claude, OpenAI, Groq, DeepSeek, xAI, Mistral, Ollama and local models. Tool calls now run through **each provider's own native protocol**; the model no longer says "I'll do it" and dumps raw JSON.
- **Rich File & Media Viewer:**
  - **PDF:** Real stream decoding (Flate / LZW-post / ASCII85 / RunLength), CP1252-WinAnsi and Turkish character encodings, `ToUnicode` CMap support. **No text line is lost**, including pages dense with quotes and dashes.
  - **DOCX / ODT:** Paragraphs, lists, tables, tab and line breaks, en-dashes and special characters are converted and rendered.
  - **PPTX / ODP:** Slides are navigated **one by one** (scroll or single-slide mode). Order comes from `presentation.xml` and package relationships, so filename order never misleads on reordered decks. Titles are read from real title placeholders, and `_rels` folders are not mistaken for slides.
  - **XLSX / XLSM:** Sheet names are resolved from package relationships, shared strings (`sharedStrings`) are bound to cells; raw `0`, `1` indexes never appear on screen.
  - **Code & Text:** Prism.js syntax highlighting that follows the theme, line numbers, in-document search and horizontal scrolling.
  - **Images:** PNG/JPEG/GIF/BMP/WEBP/TIFF/SVG dimensions are read; download, "Open with default app", "Show in folder" and direct visual/OCR analysis by the AI.
  - **Links:** Every link in the text (including YouTube) is safely clickable. YouTube links play inside the app, with "Watch in browser", "Copy link" and "Open in Classroom" options.
- **Data Is Never Deleted:** If the encrypted store or key vault becomes unreadable the app does **not** delete the file; it backs it up as `.unreadable.<time>.bak`, stops writes, and shows a clear explanation in Settings > Privacy > **Storage health**.
- **Smart, Non-Overlapping Panel Layout:** When side panels (Classes and AI Assistant) are closed they can be reopened from the top helper strip with one click; no button or content overlaps or gets hidden underneath.
- **Complete Windows Integration:** Start, protocol, uninstall and DMG screens show the name **only and exactly** as `JustMyClass` (no version number appended).
- **Black & Purple Authorisation Pages:** During Google Classroom OAuth 2.0 PKCE sign-in, both the success and error screens use the same black + purple design language.
- **Automatic Updates via GitHub Releases:** Version info is read straight from the GitHub Releases API; download and install are supported. Users **never** see an internal filename (`latest.yml` etc.) — errors are translated into plain Turkish sentences.
- **16 Semantic Themes & Two Languages:** Full Turkish and English support, high contrast and a modern workspace aesthetic.

---

### 🔒 Security Model

| Topic | Implementation & Level of Protection |
| --- | --- |
| **Master Key** | Random 32 bytes generated per app (AES-256). Not derived from a fixed password or salts stored in the vault. |
| **Key Vault** | Wrapped into the OS vault via Electron `safeStorage`: Windows **DPAPI**, macOS **Keychain**, Linux **libsecret**. |
| **Data Encryption** | Classes, assignments, rubrics, submissions, drafts and settings are encrypted with **AES-256-GCM**. |
| **API Keys** | Key characters are never exposed in the UI in plain text; only a SHA-256 fingerprint is shown. |
| **Content Security Policy (CSP)** | Session-level strict CSP: `default-src 'none'`, `object-src 'none'`, `connect-src 'none'`, inline scripts blocked in production. |
| **Network Isolation** | Web and API requests run only in the main process (`electron/main`) through a controlled HTTP client; the renderer process is isolated. |
| **Zero-Leak Policy** | The open-source repository contains no secret keys, `.env` files or personal tokens. |

---

### 💾 Data Safety and Recovery

App data is managed from **a single resolved folder** (`electron/services/dataDir.ts`). Resolution order:

1. `app.getPath('userData')` — normal case
2. `app.getPath('appData')/JustMyClass`
3. `~/.jmc_data`
4. `os.tmpdir()/JustMyClass` — last resort

Key points:

- **The install folder is never used as a data store.** `process.cwd()` is never used as a data path anywhere (this was the root cause of data "disappearing" in read-only folders such as Program Files).
- **A folder that holds data always wins.** If one candidate is writable but empty, another candidate containing data is selected; otherwise the app would open "empty" and data would look lost.
- **Uninstalling does not delete data.** Neither the NSIS script nor the packaging config removes `%APPDATA%\JustMyClass` during uninstall. If you choose not to delete it, your data stays.
- **Signing out does not delete data.** Closing the session only ends the Google session; local class/assignment data is kept.
- **A corrupt store is never destroyed.** An unreadable encrypted file is backed up as `.unreadable.<time>.<reason>.bak`, no new key is written, writes are blocked and the user is informed.

Diagnostics are visible in **Settings → Privacy → Storage health**: version, run mode, data folder path, key file location and any detected problems.

---

### 📦 Install and Download

Get the latest builds from the [GitHub Releases](https://github.com/MrSpy00/JustMyClass/releases) page:

| Package | Description |
| --- | --- |
| **`JustMyClass-Setup-0.0.1-x64.exe`** | **Recommended installer wizard:** lets you choose the install directory and desktop/Start menu shortcuts, and ships with an uninstaller. Uninstalling does **not** delete your data. |
| **`JustMyClass-Portable-0.0.1.exe`** | **Portable build:** no installation required; runs from a USB drive or by double-clicking directly. |

---

### 🤖 Supported AI Providers

JustMyClass supports **22 different AI providers** fully and without restrictions. There are no hardcoded, stale or artificial model limits: with the **Dynamic Model Architecture**, the moment you enter a provider API key, models are fetched live from that provider's current API (`/v1/models`, Google AI Studio `v1beta/models` or the local server list). Every new, current, reasoning and preview model the provider offers appears in your list automatically; models that are retired or unavailable drop out dynamically.

| Provider | ID | Model Types / Coverage |
| --- | --- | --- |
| **Google Gemini** | `gemini` | All current models on the Google AI Studio API (Gemini 2.5 Flash, 2.5 Pro, Flash-Lite, 3.x and 3.1 Pro previews and every other API model). |
| **Anthropic** | `anthropic` | All Anthropic Console API models (Claude 3.7 Sonnet, Claude 3.5 Sonnet / Haiku, Claude 3 Opus and every current series). |
| **OpenAI** | `openai` | All OpenAI API models (GPT-4.5, GPT-4o, GPT-4o-mini, o1, o3, o3-mini series and future releases). |
| **Groq** | `groq` | LPU hardware-accelerated ultra-fast inference; all current Llama, DeepSeek R1 Distill and Qwen models on the API (free tier supported). |
| **DeepSeek** | `deepseek` | All DeepSeek API models (DeepSeek-V3 `deepseek-chat`, DeepSeek-R1 `deepseek-reasoner` and every current version). |
| **xAI (Grok)** | `xai` | All xAI Console API models (Grok-3, Grok-2, Grok-Vision and current series). |
| **Mistral AI** | `mistral` | All Mistral API models (Mistral Large, Codestral, Pixtral, Mistral Small and every current series). |
| **OpenRouter** | `openrouter` | Direct, live, dynamic access to 300+ global AI models with a single API key. |
| **DeepInfra** | `deepinfra` | High-throughput serverless inference API; all current open-source and optimised models. |
| **Cerebras** | `cerebras` | All current Llama and open-weight models on the Wafer-Scale Engine (CS-3) LPU architecture. |
| **Together AI** | `together` | Hundreds of open-source, fine-tuned and custom inference models on the Together Inference API. |
| **SiliconFlow** | `siliconflow` | Broad open-weight model library (DeepSeek, Qwen, Llama series and custom inference). |
| **Novita AI** | `novita` | Serverless AI inference models and all current OpenAI-compatible models. |
| **Fireworks AI** | `fireworks` | All current optimised open and custom models on the Fireworks GenAI platform. |
| **NVIDIA NIM** | `nvidia` | High-performance enterprise models served through NVIDIA AI Foundation and NIM microservices. |
| **Alibaba Cloud** | `alibaba` | All Qwen (Tongyi Qianwen) series models and variants on the DashScope API. |
| **Moonshot AI** | `moonshot` | Kimi series and long-context reasoning models. |
| **Zhipu AI** | `zhipu` | GLM series (ChatGLM / GLM-4) multilingual and reasoning models. |
| **Venice AI** | `venice` | Privacy-friendly, uncensored, zero-log AI inference models. |
| **Ollama** | `ollama` | **Local:** no API key required; all models running offline on your own hardware. |
| **LM Studio** | `lmstudio` | **Local:** all downloaded GGUF models via a local OpenAI-compatible server. |
| **llama.cpp** | `llamacpp` | **Local:** local models through the lightweight C++ inference server (`/v1` endpoint). |

#### Tool Call Support

| Provider | Protocol |
| --- | --- |
| Gemini | `functionCall` + `thoughtSignature` (replayed with the previous turn signature) |
| Anthropic | `tool_use` / `tool_result` blocks, streamed over SSE with correct `index` mapping |
| OpenAI | `tool_calls` / `role: "tool"` messages |

If a model tries to print tool-call JSON inside plain text, the raw JSON is not shown to the user; an explanatory notice is written to the stream instead. The call mechanism is disabled for models that do not support tools.

---

### 🎓 Google Classroom Connection

Google Classroom integration uses the standard OAuth 2.0 PKCE flow securely through the browser:

1. On first launch, or from Settings > Accounts, click "Connect with Google".
2. Pick your school/education Workspace account in the browser tab that opens.
3. Approve the requested read-only classes and coursework permissions.
4. After approval the app automatically syncs your classes and assignments to your local disk.

The session is stored persistently; you do not need to sign in again after closing and reopening the app. Sync errors appear in the top-left strip and can be dismissed with the **X** button; class/assignment list errors and sync errors are handled separately.

---

### 🛠️ Development

To build from source locally or contribute:

#### Requirements

- **Node.js**: v20.0.0 or newer
- **pnpm**: v9.0.0 or newer

```bash
# Clone the repository
git clone https://github.com/MrSpy00/JustMyClass.git
cd JustMyClass

# Install dependencies
pnpm install

# Start development mode
pnpm dev

# Run type check and tests
pnpm typecheck
pnpm test

# Build Windows Setup and Portable packages
pnpm build:win
```

On Windows, `build.bat` in the repository root runs every step from a menu:

```bat
build.bat dev       # starts the dev server
build.bat test      # runs typecheck + Vitest tests
build.bat build     # builds installer and portable exe
```

#### Test Coverage

176 Vitest tests cover pure Node.js (zero-dependency) parsers and data services:

| Test file | Coverage |
| --- | --- |
| `tests/documentExtraction.test.ts` | PDF/DOCX/XLSX/PPTX extraction, ZIP central directory, image dimensions |
| `tests/dataDir.test.ts` | Data folder resolution, `process.cwd()` ban, preference for folders containing data |
| `tests/storageService.test.ts` | Corrupt store **is preserved** (never deleted) |
| `tests/vaultService.test.ts` | Corrupt vault **is preserved** (never deleted) |
| `tests/authService.test.ts` | Signing out does not delete data |
| `tests/updateService.test.ts` | Update error messages never leak internal filenames |

---

### 🔏 Code Signing (SmartScreen)

Windows shows a **"Windows protected your PC"** warning for unsigned `.exe` files. This is a mandatory Microsoft security check and **cannot be disabled by the app**.

The signing pipeline is ready: `npm run build:win`

1. checks whether a code-signing certificate is present in the environment,
2. builds signed packages when it is,
3. verifies the signature of **every** produced `.exe` (Authenticode, what SmartScreen inspects),
4. **fails the build** if signing was requested but a package came out unsigned.

Once a certificate is configured, signing applies automatically with no code changes:

```powershell
$env:CSC_LINK         = "C:\certs\justmyclass.pfx"
$env:CSC_KEY_PASSWORD = "<password>"
npm run build:win
```

Verify with: `npm run verify:sign`

Detailed certificate guide (EV/OV differences, pricing, CI setup, common issues): **[`docs/IMZA.md`](docs/IMZA.md)** (Turkish)

> **Current status:** Because no certificate has been purchased, released packages are **unsigned** and will show the SmartScreen warning. Users can proceed through **"More info" → "Run anyway"**.

---

### 📄 License

This project is open source under the [MIT License](LICENSE).
Copyright (c) 2026 MrSpy.

# Contoh Pemalam StablEdge

<p align="center">
<a href="../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文（台灣）</a> · <a href="README.zh-HK.md">繁體中文（香港）</a> · <a href="README.ja-JP.md">日本語</a> · <a href="README.ko-KR.md">한국어</a> · <a href="README.de-DE.md">Deutsch</a> · <a href="README.fr-FR.md">Français</a> · <a href="README.es-ES.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.ru-RU.md">Русский</a> · <a href="README.ar-EG.md">العربية</a> · <a href="README.bn-BD.md">বাংলা</a> · <a href="README.th-TH.md">ไทย</a> · <b>Bahasa Melayu</b>
</p>

Contoh awam dan templat permulaan untuk pemalam [StablEdge](https://github.com/StablEdge/StablEdge), serta Skill yang digunakan StablEdge untuk menulis pemalam (plugin-creator). Anda boleh mengubahnya atau menggunakannya sebagai asas untuk pemalam anda sendiri. Lesen: Apache-2.0.

## Kandungan

| Folder | Kandungan |
|---|---|
| `skills/plugin-creator/` | Skill untuk mencipta pemalam: `SKILL.md` serta 14 fail rujukan tentang manifes, tetingkap, Worker, storan, rangkaian, integrasi Agent, pembungkusan dan penyelesaian masalah |
| `templates/` | Tiga templat permulaan: panel ruang kerja, tetingkap berasingan, Worker latar belakang |
| `examples/` | Lapan contoh kecil, setiap satu hanya menunjukkan satu atau dua keupayaan |
| `plugins/` | Tiga pemalam rasmi yang lengkap |
| `sdk/` | Jenis antara muka yang boleh dipanggil oleh halaman pemalam dan Worker (TypeScript) |
| `protocol/` | Skema manifes dan pendaftaran protokol; pemalam baharu ditulis mengikut `protocol/v3/manifest.schema.json` |

**Contoh**

| Contoh | Apa yang ditunjukkan |
|---|---|
| `workspace-example` | Panel ruang kerja paling kecil, dengan Skill yang membolehkan Agent membaca dan menulis panel |
| `idea-board` | Nota idea: panel ruang kerja + Skill Agent |
| `task-board` | Papan tugas: panel ruang kerja + Skill Agent |
| `worker-ocr` | Pemalam dengan Worker sendiri yang memanggil perkhidmatan OCR, dan menggunakan sandaran ringkas dalam pemalam apabila perkhidmatan itu tiada |
| `global-ocr-worker` | Perkhidmatan Worker global (Python) yang dikongsi oleh beberapa pemalam |
| `window-demo` | Tetingkap pemalam, tetingkap terapung, halaman peringkat atas, bar maklumat dan pengisytiharan editor |
| `float-agent-demo` | Memanggil Agent dari tetingkap terapung, menerima peristiwa penstriman, melihat baki dan penggunaan |
| `starter-cards-demo` | Kad contoh pada halaman perbualan baharu dan cip perbualan |

**Pemalam lengkap**

| Pemalam | Apakah ia |
|---|---|
| `perf-monitor` | Widget bar atas yang memaparkan penggunaan CPU, memori dan GPU komputer ini secara langsung |
| `obsidian-notes` | Peti nota Markdown setempat dengan Worker; Agent boleh membaca dan menulis nota |
| `desk-pet` | Teman desktop dalam tetingkap terapung: ia berkelip mata, terlelap, dan boleh bertanya kepada Agent bagi pihak anda |

## Cara menggunakan

- **Biar Agent menulisnya**: plugin-creator sudah terbina dalam StablEdge. Nyatakan sahaja dalam perbualan pemalam yang anda mahu. Selepas siap, Agent membungkusnya menjadi `.seplugin` dengan `plugin_pack`; klik dua kali pada pakej itu dan pilih "Pasang dan dayakan" pada halaman pengesahan.
- **Mulakan daripada contoh**: serahkan folder contoh kepada Agent, minta ia membuat perubahan dan membungkusnya dengan `plugin_pack`. `plugin_pack` mengisi semula cincangan berdasarkan fail sebenar dan menandatangani pakej dengan tandatangan pencipta setempat anda. Sesetengah manifes contoh masih mengandungi medan lama `publisher_key_id` dan `signature`; medan ini ditulis ganti semasa pembungkusan, dan anda tidak perlu menulisnya dalam pemalam baharu.
- **Baca Skill secara berasingan**: `skills/plugin-creator/` ialah salinan yang sama dengan yang terbina dalam StablEdge. Laluan `plugin/sdk/…` dan `plugin/protocol/…` dalam fail rujukan sepadan dengan `sdk/` dan `protocol/` di akar repositori ini; dokumen di bawah `docs/` terdapat dalam [repositori utama StablEdge](https://github.com/StablEdge/StablEdge).
- **Ujian**: `plugins/*/tests/` ditulis dengan vitest dan jsdom.

Kandungan repositori ini diambil daripada kod sumber StablEdge Me 0.4.6 dan dikemas kini bersama keluaran baharu StablEdge.

## Lesen

[Apache-2.0](../LICENSE). Dalam repositori utama StablEdge, fail ini dilesenkan di bawah FSL-1.1-ALv2; salinan dalam repositori ini dilesenkan di bawah Apache-2.0. Fail pihak ketiga tertakluk pada lesen masing-masing; senarainya ada dalam [NOTICE](../NOTICE).

"StablEdge", "StablEdge Me", "稳定岛" dan logo StablEdge ialah tanda dagangan dan tidak termasuk dalam lesen Apache-2.0. Anda boleh menyatakan pemalam anda "untuk StablEdge", tetapi jangan nyatakannya sebagai pemalam rasmi.

## Penyertaan

Issue dan Pull Request dialu-alukan, begitu juga perkongsian pemalam yang anda buat. Sumbangan yang dihantar dilesenkan di bawah Apache-2.0.

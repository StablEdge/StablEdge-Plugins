# Contoh Pemalam StablEdge

<p align="center">
<a href="../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文（台灣）</a> · <a href="README.zh-HK.md">繁體中文（香港）</a> · <a href="README.ja-JP.md">日本語</a> · <a href="README.ko-KR.md">한국어</a> · <a href="README.de-DE.md">Deutsch</a> · <a href="README.fr-FR.md">Français</a> · <a href="README.es-ES.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.ru-RU.md">Русский</a> · <a href="README.ar-EG.md">العربية</a> · <a href="README.bn-BD.md">বাংলা</a> · <a href="README.th-TH.md">ไทย</a> · <b>Bahasa Melayu</b>
</p>

[StablEdge](https://github.com/StablEdge/StablEdge): contoh awam dan templat permulaan untuk pemalam, berserta Skill (plugin-creator) yang digunakan dalam StablEdge untuk menulis pemalam. Anda boleh mengubahnya dan menjadikannya asas untuk pemalam sendiri. Lesen: Apache-2.0.

## Apa yang ada di sini

| Folder | Kandungan |
|---|---|
| `skills/plugin-creator/` | Skill penciptaan pemalam: `SKILL.md` serta 14 jilid yang membincangkan manifest, tetingkap, Worker, storan, rangkaian, integrasi Agent, pembungkusan dan penyelesaian masalah |
| `templates/` | Tiga templat permulaan: panel ruang kerja, tetingkap berasingan, Worker latar belakang |
| `examples/` | Lapan contoh kecil, setiap satu hanya menunjukkan satu atau dua keupayaan |
| `plugins/` | Tiga pemalam rasmi yang lengkap |
| `sdk/` | Jenis antara muka (TypeScript) bagi API yang boleh dipanggil oleh halaman pemalam dan Worker |
| `protocol/` | Skema manifest dan daftar protokol; pemalam baharu ditulis mengikut `protocol/v3/manifest.schema.json` |

**Contoh**

| Contoh | Apa yang ditunjukkan |
|---|---|
| `workspace-example` | Panel ruang kerja terkecil, dengan Skill yang membolehkan Agent membaca dan mengubahnya |
| `idea-board` | Nota idea: panel ruang kerja + Agent Skill |
| `task-board` | Papan tugas: panel ruang kerja + Agent Skill |
| `worker-ocr` | Pemalam mempunyai Worker sendiri yang memanggil perkhidmatan OCR; jika perkhidmatan tiada, guna alternatif ringkas terbina dalam pemalam |
| `global-ocr-worker` | Perkhidmatan Worker global (Python) yang dikongsi beberapa pemalam |
| `window-demo` | Tetingkap pemalam, tetingkap terapung, halaman peringkat atas, bar maklumat dan pengisytiharan penyunting |
| `float-agent-demo` | Memanggil Agent dari tetingkap terapung, menerima peristiwa penstriman, melihat baki dan penggunaan |
| `starter-cards-demo` | Kad contoh pada halaman perbualan baharu dan cip perbualan |

**Pemalam lengkap**

| Pemalam | Apakah ia |
|---|---|
| `perf-monitor` | Widget bar atas yang memaparkan penggunaan CPU, memori dan GPU tempatan secara masa nyata |
| `obsidian-notes` | Peti nota Markdown tempatan dengan Worker; Agent boleh membaca dan menulis nota |
| `desk-pet` | Rakan meja: watak dalam tetingkap terapung yang berkelip mata, terlena dan boleh bertanya kepada Agent untuk anda |

## Cara guna

- **Biarkan Agent menulis**: plugin-creator sudah terbina dalam StablEdge. Cukup sebut dalam perbualan pemalam yang anda mahu. Selepas Agent selesai menulis, ia akan membungkusnya dengan `plugin_pack` menjadi fail `.seplugin`; anda klik dua kali pakej pemasangan dan pilih "Pasang dan dayakan" pada halaman pengesahan.
- **Ubah suai daripada contoh**: serahkan folder contoh kepada Agent, minta ia membuat perubahan dan membungkusnya dengan `plugin_pack`. `plugin_pack` akan mengira semula cincangan berdasarkan fail sebenar dan menandatangani dengan tandatangan pencipta tempatan anda. Sesetengah manifest contoh masih mengandungi medan lama `publisher_key_id` dan `signature`; ia ditimpa semasa pembungkusan dan anda tidak perlu menulis kedua-duanya dalam pemalam baharu.
- **Baca Skill secara berasingan**: `skills/plugin-creator/` adalah salinan yang sama seperti yang terbina dalam StablEdge. Laluan `plugin/sdk/…` dan `plugin/protocol/…` dalam jilid sepadan dengan `sdk/` dan `protocol/` di akar repositori ini; dokumen di bawah `docs/` terdapat dalam [repositori utama StablEdge](https://github.com/StablEdge/StablEdge).
- **Ujian**: `plugins/*/tests/` ditulis dengan vitest dan jsdom.

Kandungan repositori ini diambil daripada kod sumber StablEdge Me 0.4.6 dan dikemas kini bersama versi baharu StablEdge.

## Lesen

[Apache-2.0](../LICENSE). Di repositori utama StablEdge, fail-fail ini dilesenkan di bawah FSL-1.1-ALv2; salinan dalam repositori ini dilesenkan di bawah Apache-2.0. Fail pihak ketiga mengikut lesen masing-masing; lihat senarai dalam [NOTICE](../NOTICE).

"StablEdge", "StablEdge Me", "稳定岛" dan logo StablEdge ialah tanda dagangan dan tidak diliputi oleh lesen Apache-2.0. Anda boleh menulis "untuk StablEdge" pada pemalam anda, tetapi jangan dakwa ia sebagai pemalam rasmi.

## Menyumbang

Issue dan Pull Request dialu-alukan, begitu juga pemalam yang anda bina. Sumbangan yang dihantar dilesenkan di bawah Apache-2.0.

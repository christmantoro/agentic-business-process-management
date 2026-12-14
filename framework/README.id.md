# Framework Agentic BPM

🌐 [English](README.md) · **Bahasa Indonesia**

Metode yang menjadi dasar semua question bank dan playbook di repository ini.

Kalau kita membangun framework **Agentic BPM (Business Process Management)**, kita berpikir dari perspektif *business improvement*, bukan dari perspektif teknologi atau AI agents.

Kita tidak mulai dengan pertanyaan: *"Agent apa yang perlu kita bangun?"*

Kita mulai dengan: *"Masalah bisnis apa yang perlu diselesaikan, dan hasil bisnis apa yang ingin dicapai?"*

## Prinsip Utama

> **Business Outcome → Process Improvement → Agentic Automation**
>
> Bukan sebaliknya.

1. Tentukan hasil bisnis lebih dulu.
2. Perbaiki prosesnya setelah itu.
3. Tambahkan agent paling akhir, dan hanya di bagian yang menutup gap yang sudah diukur.

Dengan begitu, yang kita jual adalah *business improvement*, bukan sekadar implementasi AI agents.

## 12 Tahap

| # | Tahap | Layer | Pertanyaan Utama | Output Tahap |
|---|---|---|---|---|
| 1 | Pain | Discovery | Apa masalah terbesar yang dihadapi bisnis? | Problem statement |
| 2 | Impact | Discovery | Apa dampaknya terhadap revenue, cost, time, atau quality? | Estimasi dampak (dalam uang atau jam) |
| 3 | Outcome | Discovery | Hasil bisnis apa yang ingin dicapai? | Target outcome + KPI |
| 4 | Baseline | Discovery | Bagaimana performa proses saat ini? | Metrik baseline |
| 5 | Gap | Discovery | Apa beda kondisi sekarang dengan target? | Gap yang terukur |
| 6 | Root Cause | Discovery | Mengapa gap tersebut terjadi? | Akar masalah yang sudah divalidasi |
| 7 | Process | Engineering | Bagaimana pekerjaan benar-benar berjalan saat ini? | Peta proses as-is |
| 8 | Output | Engineering | Apa yang harus dihasilkan setiap langkah? | Definisi output per langkah |
| 9 | Improvement | Engineering | Apa yang perlu dihilangkan, disederhanakan, distandarkan, atau diotomatisasi? | Peta proses to-be |
| 10 | Agentic Design | Implementation | Aktivitas mana yang bisa dikerjakan AI agents? | Agent suitability matrix + spesifikasi agent |
| 11 | Governance | Implementation | Keputusan mana yang membutuhkan persetujuan manusia? | Decision-rights matrix |
| 12 | Measurement | Implementation | Apakah improvement-nya berhasil? | Dashboard KPI, dibandingkan dengan baseline |

Setiap tahap menghasilkan output yang dipakai tahap berikutnya. Jangan lompati tahap. Kalau datanya belum ada, catat sebagai asumsi lalu validasi kemudian.

## Tiga Layer

Supaya tidak terlalu kompleks, 12 tahap dikelompokkan menjadi tiga layer.

| Layer | Tahap | End Goal | Gate ke Layer Berikutnya |
|---|---|---|---|
| **1. Business Discovery** | 1–6 | Kita paham masalah bisnis apa yang perlu diselesaikan | Gap sudah terukur dan root cause sudah divalidasi dengan bukti |
| **2. Process Engineering** | 7–9 | Kita punya proses bisnis yang lebih baik | Stakeholder setuju dengan proses to-be, dan proses itu berjalan tanpa agent |
| **3. Agentic Implementation** | 10–12 | Ada peningkatan performa bisnis yang terukur | KPI bergerak dibandingkan baseline |

**Aturan gate:** proses to-be harus masuk akal *di atas kertas tanpa AI* sebelum desain agent dimulai. Kalau proses itu hanya jalan karena ada agent, prosesnya belum benar-benar diperbaiki.

### 1. Business Discovery: apa yang salah, dan apa yang ingin dicapai?

`Pain → Impact → Outcome → Baseline → Gap → Root Cause`

### 2. Process Engineering: bagaimana pekerjaan dilakukan, dan bagaimana seharusnya?

`Process Discovery → Process Mapping → Output Definition → Process Improvement → Workflow Redesign`

### 3. Agentic Implementation: bagaimana teknologi membantu menjalankan proses baru?

`Agentic Design → Agent Assignment → Human-in-the-loop → System Integration → Performance Measurement`

## Definisi Kunci

| Istilah | Arti | Contoh |
|---|---|---|
| **Outcome** | Hasil bisnis yang ingin dicapai | Conversion rate naik |
| **Output** | Hasil kerja dari satu langkah proses | Qualified lead yang siap ditindaklanjuti |
| **Activity** | Pekerjaan yang dilakukan untuk menghasilkan output | Mengumpulkan informasi, memvalidasi kebutuhan, lead scoring |
| **Agent** | Software yang menjalankan aktivitas dengan tingkat otonomi tertentu | Lead Qualification Agent |
| **Human-in-the-loop** | Titik di mana manusia menyetujui, mengoreksi, atau mengambil alih | Sales manager menyetujui diskon |

Agent menjalankan **activity** dan menghasilkan **output**, tetapi bisnis menilainya dari **outcome**.

## Urutan Improvement (Tahap 9)

Untuk setiap aktivitas di proses as-is, coba opsi ini sesuai urutan:

1. **Eliminate**: apakah langkah ini memang perlu ada?
2. **Simplify**: bisakah handoff, field, atau approval-nya dikurangi?
3. **Standardize**: bisakah mengikuti satu aturan atau template yang jelas?
4. **Automate**: bisakah dikerjakan software deterministik (rules, integrasi)?
5. **Agentify**: apakah butuh judgment atas input tidak terstruktur? Kalau ya, pertimbangkan agent.
6. **Keep human**: apakah butuh akuntabilitas, empati, atau keputusan berisiko tinggi?

Agent sengaja diletakkan di urutan akhir.

## Contoh Singkat: B2B Lead Generation

Perusahaan B2B kesulitan menghasilkan qualified leads.

| Tahap | Contoh |
|---|---|
| Pain | Banyak leads tidak pernah ditindaklanjuti |
| Impact | Kehilangan peluang revenue |
| Outcome | Qualified leads dan conversion rate naik |
| Baseline | 500 leads/bulan, hanya 40% ditindaklanjuti |
| Gap | 60% leads tidak mendapat follow-up |
| Root Cause | Tidak ada sistem lead assignment dan follow-up |
| Process | Lead capture → Qualification → Assignment → Follow-up |
| Output | Qualified lead, lead profile, follow-up record |
| Improvement | Standardisasi qualification dan follow-up |
| Agentic Design | Lead Qualification Agent, Follow-up Agent |
| Governance | Sales manager menangani eskalasi dan approval |
| Measurement | Response time, qualification rate, conversion rate |

Perhatikan: kita **tidak** langsung membuat Lead Qualification Agent. Kita cari tahu dulu *mengapa* 60% leads tidak mendapat follow-up. Bisa jadi masalahnya bukan kurangnya AI, tetapi proses assignment yang buruk.

Versi lengkap dengan 12 tahap ada di [playbook lead generation](../playbooks/b2b-services/sales-lead-generation.md).

## Dokumen Pendukung

- [Agent Suitability Matrix](agent-suitability.md): scoring setiap aktivitas, apakah dikerjakan agent, automation, atau manusia (tahap 10)
- [Governance Model](governance.md): level otonomi dan decision rights (tahap 11)

## Hubungan dengan Question Bank

Framework menentukan *apa* yang perlu dicari tahu. Question bank di [`../questions`](../questions) menentukan *cara menanyakannya* dalam konteks tertentu:

```
Core questions (12 tahap, universal)
   + Department questions (Sales, Finance, Customer Service, ...)
   + Industry overlay (regulasi, KPI, sistem, pain point khas)
   = Discovery script untuk satu engagement
```

---
name: davxizmat-ai
description: "Loyiha 5: davlat xizmatlari uslubidagi portal va lokal AI yordamchi, My.gov kabi — loyihani bosqichma-bosqich qurish tartibi. Shu loyihada keyingi bosqichni boshlash, bosqichni yakunlash yoki holatni tekshirish so'ralganda ishlatiladi."
---

# Loyiha 5: davlat xizmatlari uslubidagi portal va lokal AI yordamchi, My.gov kabi — ish tartibi

## Qanday ishlanadi

1. Pastdagi ro'yxatdan birinchi belgilanmagan bosqich topiladi.
2. Boshlashdan oldin bosqich rejasi qisqa aytiladi va unga tegishli TZ bandlari (CLAUDE.md) qayta o'qiladi.
3. Faqat shu bosqich bajariladi — keyingisiga o'tib ketilmaydi.
4. «Tayyor» mezoni amalda tekshiriladi (ishga tushirib, sinab ko'rib), taxmin bilan emas.
5. Natija va qanday tekshirilgani ko'rsatiladi; foydalanuvchi tasdiqlagach bosqich `[x]` qilinadi va commit taklif etiladi.

## Bosqichlar

- [ ] **1. Dizayn va hujjatlar**
  - Ish: Arxitektura, ERD, kamida 15 ta soxta nizom/yo'riqnoma hujjati.
  - Tayyor: Hujjatlar to'plami repoda; arxitektura tasdiqlangan.
- [ ] **2. Portal backend**
  - Ish: Xizmatlar katalogi, ariza topshirish va holati, operator funksiyalari.
  - Tayyor: Fuqaro va operator oqimlari API orqali o'tadi.
- [ ] **3. Portal interfeysi**
  - Ish: Katalog, ariza, operator paneli, AI chat oynasi.
  - Tayyor: Portal brauzerda ishlaydi (AI hali ulanmagan bo'lishi mumkin).
- [ ] **4. RAG**
  - Ish: Ollama, embedding, pgvector, indekslash, manbali javob, «topilmadi».
  - Tayyor: Javobda manba ko'rinadi; javobi yo'q savolga «topilmadi» chiqadi.
- [ ] **5. MCP server**
  - Ish: Kamida 3 ta tool: ariza holati, kerakli hujjatlar, ariza qoralamasi.
  - Tayyor: Tool'lar MCP Inspector'da sinalgan.
- [ ] **6. Agent**
  - Ish: Tool'larni chatga ulash, yozish amallariga tasdiq.
  - Tayyor: Qoralama faqat tasdiqdan keyin yuboriladi.
- [ ] **7. Eval va xavfsizlik**
  - Ish: Kamida 20 savol (5 tasi javobsiz), foizdagi natija, prompt injection sinovi.
  - Tayyor: Eval natijalari fayli repoda; injection sinovi o'tgan.
- [ ] **8. Monitoring va topshirish**
  - Ish: Log, javob vaqti, xatolar soni, bitta alert; README, 3 daqiqalik demo.
  - Tayyor: Monitoring skrinshoti va demo tayyor.

## Yakuniy tekshiruv

Topshirishdan oldin CLAUDE.md'dagi «Topshirish» va «Baholash» bo'limlari band-band solishtiriladi; bajarilmagan band bo'lsa ochiq aytiladi.

## Qarorlar jurnali

Bosqichlar davomida qabul qilingan muhim tanlovlar shu yerga sana bilan yoziladi.

- (hali yo'q)

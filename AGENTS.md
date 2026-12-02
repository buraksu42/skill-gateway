# AGENTS.md — skill-gateway

Proje talimatları (Claude, Codex, Gemini ve kişiler için ortak). Ayrıntılar için README.md.

## Devir ve kaydetme kuralları (tüm ajanlar ve kişiler)
<!-- handoff-rules v5 -->
- `HANDOFF.md` = "nerede kaldık": 10–20 satır (ne bitti, ne yarım, sıradaki adım, bilinen sorunlar). Her oturum sonunda **üzerine yaz**; tarihçe biriktirme, geçmiş git log'da.
- Sık ve küçük commit at (yarım iş de olsa); ana dalda değilsen `wip/<konu>` dalında çalış. Push = checkpoint: alt görev bitince, oturum sonunda veya uzun ara öncesinde.
- Plan ve yapılacaklar issue'lara yazılır. Devir = `HANDOFF.md` (neredeyiz) + git (ne değişti) + issue'lar (sırada ne var).
- Kullanım limitin azaldığında veya oturum biterken önce `HANDOFF.md`'yi güncelle ve commit et; yeni büyük işe girme.
- Bu dosya ve `HANDOFF.md` kısa ve güncel kalır; eski/yanlış bilgi düzeltilir veya silinir. Kişisel makine yolları/araçları repoya girmez.
- Yazışmalarda ve promptlara cevap verirken cevapları kısa tut; açık ve net ol. Detaya ve açıklamaya ancak kullanıcı isterse gir.
- Model/araç rolleri: Claude Opus orkestratör ve son karar; Fable yalnızca planlama. Kodlama, review ve görsel üretimi Codex ve Antigravity (Gemini) ile; review'u kodu yazmayan ajan yapar. OpenCode kullanılmaz. Güncel model adları: dev-playbook `global/AGENTS.md`.
- Geliştirme T3 Code ile: kodlama `delegate_task` ile Codex/Antigravity'ye, her iş ayrı worktree (`wip/<konu>`), kendi portu ve test DB'siyle; script'ler repo kökündeki `t3.json`'da. Akış: yerel test → PR → `dev` (preview) → `main` (prod). Ajanlar merge etmez; merge kararı repo sahibinde.

# TODO

## Söhbətdə tərcümə düyməsini işə salmaq

**Status:** kod hazırdır və deploy olunub, amma açar olmadan işləmir.
**Lazım olan iş:** Vercel-ə bir environment dəyişəni əlavə etmək + redeploy. 5 dəqiqə.

### Hazırda nə olur

Hər söhbət mesajının altında **"Tərcümə et"** düyməsi görünür
(`track.html` — istifadəçi tərəfi, `admin-track.html` — admin tərəfi).

Basanda `/api/translate` çağırılır. `ANTHROPIC_API_KEY` təyin olunmadığı üçün
endpoint ehtiyat variantı (Google) sınayır, o da bloklanır və istifadəçi bunu görür:

> Tərcümə xidməti əlçatan deyil — ANTHROPIC_API_KEY təyin edin

Yəni səssizcə sınmır, sadəcə işləmir.

### İşə salmaq üçün

1. <https://console.anthropic.com> → API key yarat
2. Vercel → **support-panel** → Settings → Environment Variables:

   | Name | Value | Environments |
   |---|---|---|
   | `ANTHROPIC_API_KEY` | `sk-ant-...` | Production, Preview, Development |

3. Deployments → ⋯ → **Redeploy** (env dəyişəni mövcud deploy-a tətbiq olunmur)
4. Yoxla: söhbətdə rusca/ingiliscə mesajın altındaki "Tərcümə et"-ə bas

### Xərc

Model: `claude-haiku-5-5` — $0.10 / 1M input, $0.50 / 1M output.

Qısa söhbət mesajı üçün təxminən **$0.0001**, yəni 1 dollara ~10 000 tərcümə.
Uzun mesajlarda daha çox, amma bu istifadə həcmində nəzərəçarpan deyil.

---

## Niyə pulsuz xidmət deyil — təkrar araşdırmağa dəyməz

Əvvəlcə açar tələb etməyən variantlarla yazılmışdı. Hamısı sınadı (2026-12-10-da test olunub):

| Xidmət | Nəticə |
|---|---|
| `translate.googleapis.com` (qeyri-rəsmi) | JSON yerinə *"your computer or network may be sending automated queries"* HTML bloklama səhifəsi |
| MyMemory | Gündəlik anonim limit bitib (IP paylaşıldığı üçün) |
| Lingva (`lingva.ml`, `translate.plausibility.cloud`) | Hər ikisi xəta — onlar da Google-un proxy-sidir |

Səbəb: bu xidmətlər datacenter IP-lərini bloklayır, Vercel də datacenter IP-dir.
Yəni lokalda işləsə belə, deploy-da işləməyəcək.

**DeepL baxıldı və uyğun deyil** — Azərbaycan dilini ümumiyyətlə dəstəkləmir.

Google yolu `api/translate.js`-də fallback kimi qalıb (açar yoxdursa sınanır),
amma ona güvənmək olmaz.

---

## Qeydlər

- **Hədəf dil:** `track.html` istifadəçinin seçdiyi dilə tərcümə edir (dil seçicisi ilə
  eyni), `admin-track.html` həmişə Azərbaycan dilinə — admin paneli yalnız AZ-dir.
- **Keşləmə:** tərcümələr comment id-si ilə brauzer yaddaşında saxlanılır, ona görə
  hər 3 saniyəlik yenilənmə onları itirmir və "Orijinal"-a keçid ani olur.
  Səhifə yenilənəndə sıfırlanır — hər tərcümə bir dəfə pul tutur.
- **SDK yox, `fetch`:** `@anthropic-ai/sdk` əlavə edilməyib, çünki layihədə bütün
  xarici çağırışlar (Notion, Clerk) `fetch` ilədir və bu, bir sorğuluq funksiyadır.
  İstəsək sonra SDK-ya keçmək olar — daha yaxşı xəta tipləri verir.
- **Prompt injection:** tərcümə olunan mətn `<text>` teqləri arasına qoyulur və
  system prompt-da onu təlimat kimi qəbul etməmək göstərilib.
- **Düşünmə söndürülüb:** `thinking: disabled` + `effort: low` — tərcümə mexaniki
  işdir, düşünmə yalnız gecikmə və xərc əlavə edərdi.

# Limit yoxlaması · Elmir Osmanlı

Qrup 1 · Şəxsi büdcə analizi · Qarabağ Universiteti · Rəqəmsal Texnologiyalar və Proqramlaşdırma · Payız 2026 · Müəllim: Dr Huseyn Mammadov

Bu repo qrup layihəsində mənim hissəmdir: `limit_yoxla` funksiyası və hər kateqoriyanın xərcinin aylıq limitlə müqayisəsi.
Qrupun tam layihəsi: https://github.com/vurgunkhasiev/qrup1-sexsi-budce-analizi

## Fayllar

| Fayl | Nədir |
|---|---|
| `elmir_limit.ipynb` | Notebook: kod, izah və nəticələr |
| `qrup1_xercler_temiz.csv` | Təmizlənmiş verilən (210 sətir, Polad Hacıyevin hissəsindən) |
| `requirements.txt` | Lazım olan kitabxana |

## Funksiya

```python
def limit_yoxla(kateqoriya, cem):
    if cem > limit[kateqoriya]:
        return "Limit aşılıb"
    elif cem > limit[kateqoriya] * 0.9:
        return "Limitə yaxın"
    else:
        return "Normal"
```

## Nəticə (aylıq orta xərc limitlə)

| Kateqoriya | Aylıq orta (AZN) | Limit (AZN) | Limitin faizi | Nəticə |
|---|---|---|---|---|
| Qida | 773,67 | 1 000 | 77,4% | Normal |
| Nəqliyyat | 201,74 | 300 | 67,2% | Normal |
| Kommunal | 103,51 | 700 | 14,8% | Normal |
| Əyləncə | 678,45 | 600 | 113,1% | Limit aşılıb |
| Geyim | 468,34 | 400 | 117,1% | Limit aşılıb |
| Sağlamlıq | 291,80 | 250 | 116,7% | Limit aşılıb |
| Təhsil | 413,76 | 700 | 59,1% | Normal |

Aylıq orta ümumi xərc 2 931,27 AZN-dir, limitlərin cəmi isə 3 950 AZN. Yəni ümumi xərc limitlərin cəmindən aşağıdır, problem kateqoriyalar arasındakı bölgüdədir. Əyləncə və Sağlamlıq hər üç ayda, Geyim oktyabr və noyabrda limiti aşır.

## İşlətmə qaydası (Google Colab)

1. `elmir_limit.ipynb` faylını Colab-da açın (File → Upload notebook).
2. Sol paneldə Files → Upload ilə `qrup1_xercler_temiz.csv` faylını yükləyin.
3. Runtime → Run all.

Kodun ilkin variantı AI köməkçisi (Claude) ilə hazırlanıb, bunu qrupun hesabatında açıq yazmışıq.

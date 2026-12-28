# Nghiên cứu cải tiến Module All-In-One (28/12/2026)

## 1. Spotify — argument/switch từ devchristian1337

| Switch | Mô tả | Module mình đã có? |
|--------|-------|-------------------|
| hide_discovery_feed | Ẩn discovery ở Now Playing | ✅ Có (URL rewrite `discovery-from-seed` reject-dict) |
| hide_membership_info | Ẩn info membership trong Settings | ✅ Có (URL rewrite `pam-view-service` reject-dict) |
| hide_ai_dj | Ẩn AI DJ | ✅ Có (URL rewrite `37i9dQZF1EYkqdzj48dyYq` reject-dict) |
| **hide_podcast_recs** | Ẩn gợi ý podcast ở Home | ❌ **THIẾU** — cần truyền `argument=true` vào script spot-NoHomeAd.js |

**Đáng thêm:** Chỉ cần thêm `argument=true` vào dòng `spot-nohome` → ẩn gợi ý podcast ở Home.

## 2. YouTube — script mới hơn 08/2026

- devchristian1337 có YouTube.lpx (07/11/2026) nhưng dùng `$loon`, `$httpClient`, `$environment` → **KHÔNG tương thích** Shadowrocket.
- Không tìm thấy bản YouTube adblock mới hơn tương thích Shadowrocket trên GitHub.
- Bản youtube.response.js hiện tại (08/2026) block: feed ads, search ads, Shorts ads, player ads, PiP/background play.

**Kết luận:** Giữ nguyên. Chỉ swap khi app YouTube thay đổi API.

## 3. Privacy & Anti-tracking

- **Blackmatrix7/ios_rule_script**: có Advertising rules nhưng format Loon/QuantumultX, không có bản Shadowrocket (.sgmodule) cho adblock tổng.
- **Badoo .lpx (devchristian1337)**: chặn ad SDK phổ biến bằng domain REJECT — **áp dụng cho MỌI app**, không riêng Badoo:
  - Google AdMob: `googleads.g.doubleclick.net`, `googlesyndication.com`, `googleadservices.com`, `imasdk.googleapis.com`
  - Meta: `an.facebook.com`
  - Amazon Ads: `amazon-adsystem.com`
  - AppLovin: `applovin.com`, `applvn.com`
  - Unity Ads, IronSource, InMobi, Mintegral, Vungle, Digital Turbine, Tapjoy, Chartboost, AdColony, Fyber, Smaato, Yahoo ads
- Tương thích Shadowrocket: ✅ (chỉ DOMAIN REJECT, không cần script)

**Đáng thêm:** Rules chặn ad network từ Badoo .lpx → chặn ads cho MỌI app (game, free app).

## 4. Location Spoofer

| | gnuolcud (mình) | mekos2772 |
|---|---|---|
| Dòng | 2364 | 2136 |
| Stars | — | 4617 |
| Cập nhật | 07/2026 | 11/2026 |
| Cách | Protobuf Apple WLOC | Protobuf Apple WLOC |
| $loon | 0 | 3 (check nhưng multi-platform) |
| iOS 12 compat | ? | ✅ Có (tránh BigInt) |

**Kết luận:** Cả hai tương đương. mekos2772 mới hơn + hỗ trợ iOS 12, nhưng không khác biệt lớn. Giữ bản mình, swap nếu gặp lỗi location mới.

## 5. App mới đáng thêm

| App | Tìm thấy | Tương thích SR | Đáng thêm |
|-----|----------|---------------|-----------|
| **CapCut Pro** | ✅ `andanh447/locketgold_tool/capcutHT.js` (200 OK) | ✅ | ✅ Pattern: `api/edit.capcut/jianying.com`, MITM cần |
| **TikTok Unlock** | ✅ Blackmatrix7 có .sgmodule cho US/JP/KR/TW/UK | ✅ (.sgmodule SR) | ⚠️ Chỉ unlock region, không crack premium |
| Canva | ❌ Không tìm thấy script | — | — |
| Telegram Premium | ❌ Không tìm thấy | — | — |
| Reddit Premium | ❌ Không tìm thấy | — | — |
| LinkedIn Premium | ❌ Không tìm thấy | — | — |
| Twitter/X Blue | ❌ devchristian có X.lpx nhưng chỉ adblock web, không unlock | — | — |
| Notion | ❌ Không tìm thấy | — | — |

## 6. Tinder/Badoo

| App | Script | $loon | SR tương thích | Chức năng |
|-----|--------|-------|----------------|-----------|
| **Tinder** | `tinder-adblock.js` (200 OK) | 0 | ✅ | Ẩn ads trong card stack + Gold/Platinum upsells. KHÔNG mở premium (server-side) |
| **Badoo** | Không có script, chỉ domain REJECT rules | — | ✅ | Chặn ad SDK (xem mục 3) |

---

## Tổng kết — Đáng thêm vào module

1. **Spotify hide_podcast_recs**: thêm `argument=true` vào spot-nohome (1 chữ)
2. **CapCut Pro**: thêm script + MITM (từ andanh447)
3. **Tinder adblock**: thêm 2 script hooks + MITM api.gotinder.com (từ devchristian1337)
4. **Ad network REJECT rules**: chặn 15+ ad SDK domain (từ devchristian Badoo .lpx) → giảm ads mọi app
5. *(Tuỳ chọn)* **TikTok region unlock**: thêm module Blackmatrix7 nếu cần xem TikTok US/JP/KR

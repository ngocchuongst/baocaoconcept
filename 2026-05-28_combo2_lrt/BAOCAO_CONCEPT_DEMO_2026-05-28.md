tags: [bao-cao, concept-test, ads-input, thera-studio, 2026-05-28, v4]

# 🔥 Báo Cáo Concept Test — Input Data Ads (T5/2026, Window 25-28/5)

> **🌟 5 HIGHLIGHT QUAN TRỌNG NHẤT (đọc trước khi vào chi tiết):**
>
> 1. **🏆 Thera-Mô-hình-mới winner toàn diện** — SLA 100/100 + CPA 16.5K + 3s 8.92%. Pattern "3D animation Ping moment + USP 55 phút + bridge BĐS→wellness". **Action: SCALE ×3 budget 2,000K/3 ngày, 70% HN / 30% HCM**.
> 2. **💀 Thera-Tài-2-tỷ anti-pattern hook bait BĐS** — SLA 97/100 nhưng CPA 50,610 VND (2.53× gate). Funnel 3s→purchase = 0.59% vs Thera-Mô-hình-mới = 1.63% (chết 2.76×). **Action: DROP HCM ngay**.
> 3. **⭐ HN convert tốt hơn HCM 1.63×** — HN CPA 19,389 ✅ vs HCM CPA 31,575 ❌. HN spend ÍT hơn 1.49× nhưng purchases nhiều hơn (23 vs 21). **Hypothesis: caption "Hà Đông" match HN audience hơn**.
> 4. **🔍 Thera-55p-CVG SLA verify UP 95→97** — Frame check confirm có 3D animation Ping moment + demo Shiatsu + massage CVG. Single-day HN CPA 10,693 VND (best single-day cả batch). **Action: MAINTAIN HN ×2**.
> 5. **🆕 PHÁT HIỆN: URL5 = Video Thera #6 NGOÀI 5 video đang chạy ads** — concept Thera nhưng hook khác hoàn toàn (trend-jacking Threads + nóng 40°C). Chưa boost paid hoặc chạy ở campaign khác. **Cần Chương confirm**.

**v4 (2026-05-28, frame-verified)** — Update từ v3:
- ✅ Chương supply 6 FB share URLs → mình match được mapping URL ↔ video_id qua yt-dlp
- ✅ Download + extract 15 keyframes (3 video × 5 frames) → **view trực tiếp via multimodal** (Claude vision)
- ✅ **SLA Thera-55p-CVG verify UP: 95 preliminary → 97 verified** (frame confirm 3D animation Ping moment + demo)
- ✅ SLA Thera-Gồng-ổn-định verify: 78 giữ nguyên (frame confirm visual stitching rời rạc)
- 🆕 **Phát hiện Video Thera #6 (URL5)** — Concept Thera Studio nhưng hook trend Threads + thời tiết nóng, KHÔNG có trong 5 ads đã pull → cần Chương confirm có boost paid không

**v3 (carried over)** — Mở rộng với:
- Pull thêm adset-level data → phát hiện HN vs HCM gap lớn (HN CPA 19.4K vs HCM CPA 31.6K)
- Daily breakdown 27/5 + 28/5 → flag 28/5 conversion data incomplete do Meta delay reporting
- SLA preliminary Thera-55p-CVG + Thera-Gồng-ổn-định với full TC1-TC5 rationale + memory citations
- Tour + Jimjibang detail plan với fact-based hypothesis

**Source data ground truth:**

| Layer | Tool / File | Field key | Confidence |
|---|---|---|---|
| Ads ID + caption + spend + metrics | `mcp__claude_ai_Meta_ads__ads_get_ad_entities` (account 671545627449956, campaign 120242134491760232, 2 adset) | `name, amount_spent, impressions, 3_second_video_plays, video_p25/p50/p75/p100, video_thruplay_watched_actions, actions:omni_purchase, cost_per_result.values[].value` | **High** — pull trực tiếp từ Meta Ads API ngày 2026-05-28 04:13 UTC |
| Adset audience config | Same API, level=adset | `name, optimization_goal, daily_budget` | **High** |
| Daily breakdown | Same API, time_increment=1 | `date_start, date_stop` + metrics | **High** (caveat: 28/5 conversion delay) |
| Video URL + content payload | Cần `mcp__claude_ai_Meta_ads__ads_get_creatives` | — | **N/A** — tool báo "rolling out, check back later" cho account này (2026-05-28) |
| SLA Thera-Tài-2-tỷ/Thera-Mô-hình-mới/Thera-Tài-1-tỷ | File `d:\MARKETING\video_analysis_batch3_3videos.md` | TC1-TC5 đã chấm | **High** — đã verify visual qua keyframe extract |
| SLA Thera-55p-CVG/Thera-Gồng-ổn-định | Caption (từ `name` field) + ad metrics + memory calibration | — | **Preliminary 70-75%** — chưa verify visual |
| Memory calibration rules | `feedback_sla_scoring_calibration.md`, `feedback_vocative_sales_video.md`, `feedback_no_fabricated_promo.md` | — | **High** — apply per memory rule |
| Gate cứng purchase | `project_30shine_business_metrics.md` (CPA STAR ≤30K, ngách ngon 22-28K, scale ceiling 4.6M/3 ngày) | — | **High** |

**Methodology**:
1. Pull raw 10 ads của 2 adset Thera Studio trong 4 ngày 25-28/5 → aggregate per video (mỗi video chạy 2 adset = 2 ads)
2. Pull thêm adset-level summary để compare HN vs HCM audience
3. Pull thêm daily breakdown 27/5 + 28/5 để xem trend ngày + flag incomplete data
4. Chấm SLA: Thera-Tài-2-tỷ/Thera-Mô-hình-mới/Thera-Tài-1-tỷ reuse batch3 (full confidence), Thera-55p-CVG/Thera-Gồng-ổn-định chấm preliminary từ caption + ad metrics (flag confidence + cần video verify)
5. Đối chiếu gate cứng → verdict SCALE / MAINTAIN / IMPROVE / DROP từng video

**Caveat data quan trọng phải flag:**
- **28/5 conversion data incomplete**: 11/20 ad-day record có `actions:omni_purchase = "Not available"` cho ngày 28/5 → Meta typically delay 24-48h offline conversion reporting. Số purchases thực tế ngày 28/5 sẽ cao hơn snapshot hiện tại.
- **Window 25-28/5 = 4 ngày** nhưng daily breakdown chỉ trả 27/5 + 28/5 → có thể 25/5 + 26/5 ads chưa active full budget hoặc API không return ngày 0 spend. Tổng aggregate vẫn đúng (từ adset summary level).
- **~~Video content payload không pull được qua MCP~~** → **v4 RESOLVED**: Chương supply 6 FB URL → yt-dlp download + multimodal view keyframes → SLA Thera-55p-CVG + Thera-Gồng-ổn-định đã verify.

---

## ⭐ PHẦN 0.5 (v4 NEW) — FRAME VERIFICATION + URL MAPPING + PHÁT HIỆN VIDEO #6

### 0.5.1 URL ↔ Video mapping (qua yt-dlp redirect)

Chương supply 6 FB share URLs ngày 2026-05-28. Mình chạy yt-dlp để follow redirect → lấy video_id thật → match với 5 video Thera Studio đang chạy ads.

| # | Share URL | Video ID redirect | Match | Verify từ |
|:-:|---|---|---|---|
| 1 | `share/v/1ChQQdYCAU/` | **1662013048339962** | **Thera-55p-CVG** ✅ "Căn hộ phục hồi 55p" | Caption "Thera Studio 1 Ngủ: Căn hộ phục hồi 55 phút gỡ rối CVG..." |
| 2 | `share/v/1BGyNfMsqS/` | **1295146939482556** | **Thera-Gồng-ổn-định** ✅ "Gồng mình ổn định" | Caption "Gồng mình cho hai chữ 'ổn định' có phải lúc nào cũng là lựa chọn..." |
| 3 | `share/v/1Jr4i8qrZR/` | **2211726972897662** | **Thera-Tài-2-tỷ** ✅ "TÀI CHÍNH DƯỚI 2 TỶ" | Caption + video_id match batch3 Thera-Tài-2-tỷ |
| 4 | `share/v/1E9y2GfCFS/` | **1693573001768288** | **Thera-Mô-hình-mới** ✅ "MÔ HÌNH MỚI PHỤC HỒI" | Caption + video_id match batch3 Thera-Mô-hình-mới |
| 5 | `share/r/1JDHKkN8zN/` | **27221492040814310** | 🆕 **VIDEO THERA #6** (chưa boost paid hoặc khác campaign) | Caption "Thời tiết nóng / Threads trend / Hà Nội 40°C" — concept Thera nhưng hook khác |
| 6 | `reel/998704103127852/` | **998704103127852** | **Thera-Tài-1-tỷ** ✅ "TÀI CHÍNH DƯỚI 1 TỶ" | Caption + video_id match batch3 Thera-Tài-1-tỷ |

### 0.5.2 🆕 PHÁT HIỆN: VIDEO THERA #6 (URL5) — không có trong ads pull

**Video_id**: `27221492040814310`
**Duration**: 39 giây (ngắn nhất batch — Thera-Tài-2-tỷ/Thera-Mô-hình-mới/Thera-Tài-1-tỷ đều 133s, Thera-55p-CVG 114s, Thera-Gồng-ổn-định 140s)
**Caption gốc**:
> 🔥🌤️ Thời tiết nóng bỏng tay này đã đủ lý do để anh em ghé ngay vào 30Shine hạ nhiệt chưa? 🥹 Khuyên anh em vào luôn salon gần nhất, gội đầu mát lạnh đã đời, trời tắt nắng thì về cho khoẻ re, không tội gì phải chen chúc đông đúc làm gì nhaa!

**Frame analysis (verified visual)**:
- **01s + 03s**: Screenshot Threads post viral "@hoangbun0110: Thời tiết Hà Nội bây giờ ngủ 15p phải trở mình một lần, sợ chín không đều" (31.2K likes, 4.3K reactions) — **TREND-JACKING từ thật, không bịa**
- **15s**: Cảnh cabin Thera Studio (giường gội + chậu rửa + nội thất sáng) + text overlay "đây đây không việc gì phải khổ"
- **mid**: Cabin Thera đầy đủ — giường gội + ghế massage + lighting xanh + curtain trắng + cửa cabin riêng (visual y hệt Thera-Mô-hình-mới/Thera-55p-CVG cabin)
- **CTA**: Cảnh cabin từ outside + staff đang massage talent + text "Hà Nội cứ việc 40 độ"

→ **CONCEPT = Thera Studio CONFIRMED** (cabin visual identical). **HOOK ANGLE = trend-jacking Threads + thời tiết hè** — khác hoàn toàn 5 angle đã chạy:
- Thera-Tài-2-tỷ, Thera-Tài-1-tỷ: hook BĐS "Tài chính < X tỷ"
- Thera-Mô-hình-mới: hook BĐS + "lãi suất chồng chất"
- Thera-55p-CVG: hook USP "55 phút gỡ rối CVG"
- Thera-Gồng-ổn-định: hook identity "ổn định"
- **🆕 Video #6: hook trend social + nóng 40°C** — angle mới hoàn toàn

**Tại sao quan trọng**:
- Đây là angle HOÀN TOÀN MỚI cho Thera Studio — chưa được test paid
- Hook trend-jacking có thể đem lại 3s view rate cao (trend viral đã verified với 31.2K likes Threads thật)
- Video chỉ 39s = format Reels-friendly hơn (Thera-Tài-2-tỷ/Thera-Mô-hình-mới 133s dài)

**Cần Chương confirm**:
1. Video #6 này có boost paid không? (mình pull 2 adset thấy 0 ad nào dùng video_id 27221492040814310)
2. Nếu chưa boost → có kế hoạch boost trong vòng tới không? Đề xuất: ADD vào batch test với ngân sách thử 200K/3 ngày để probe 3s view rate
3. Nếu boost ở campaign/adset khác → mình pull data về include vào báo cáo
4. Hay m gửi nhầm URL? (kiểm tra lại)

### 0.5.3 Methodology frame verification (v4 new pipeline)

| Bước | Tool | Output |
|:-:|---|---|
| 1 | `yt-dlp --write-info-json -o "%(id)s.%(ext)s" <URL>` | `<video_id>.mp4` + `<video_id>.info.json` (caption, duration, uploader, hashtag) |
| 2 | `ffmpeg -ss <ts> -i <video> -frames:v 1 -vf scale=-2:480 -q:v 4 <out>.jpg` | 5 keyframes per video tại 01s, 03s, 15s, midpoint, CTA-3s |
| 3 | Claude multimodal Read tool view image | Confirm visual hook + demo elements + CTA frame |
| 4 | Update SLA TC3 (Nội dung & Sáng tạo) + TC4 (Credibility & Bằng chứng) với frame evidence | Verified SLA score |

**Lý do work**: Claude là multimodal LLM → có thể view trực tiếp keyframe JPG. Không cần Gemini API.

---

## PHẦN 1 — TIẾN ĐỘ & SNAPSHOT TỔNG

### 1.1 Tiến độ 3 concept

| Concept | Số video | Ads chạy | Status data | SLA scored |
|---|---|---|---|---|
| **Thera Studio** | 5/5 | 10 ads (5 video × 2 adset HN + HCM) | ✅ Full data ads | **5/5** (3 từ batch3 full confidence + 2 preliminary từ caption/metrics) |
| **Tour du lịch** | 5/? | KHÔNG xuất hiện trong campaign 120242134491760232 | ⏳ Chuyển sang Phần 4.2 (cần campaign/adset ID hoặc xác nhận platform) | 0/5 |
| **Jimjibang** | 5 chưa air | — | ⏳ Chuyển sang Phần 4.3 (pre-launch plan) | 0/5 |

**Evidence chi tiết Tour du lịch không có data:**
- Pull `ads_get_ad_entities` ở 3 ad accounts queryable (279396690, 671545627449956, 3420547021605953) với window 25-28/5 → KHÔNG ad nào có tên chứa "Tour", "du lịch", "escape", "resort", "cabin"
- Account 3420547021605953 (Adsplus 5.2 NSM Tôn Cương) chỉ có 1 ad cũ tên "Nha Trang - Test KH du lịch TQ 19/2" spend 0 VND — không phải concept test 25/5
- Account 1737310129644298 (HN_CTY 30 SHINE main), 1654703311219890 (HCM_CTY 30 SHINE main), 1615908848432670 (CTY 30 SHINE main): đều DISABLED hoặc MCP not enabled → không pull được. Tour du lịch có thể chạy ở 1 trong 3 account này.

### 1.2 Snapshot KPI Thera Studio (4 ngày 25-28/5)

**Nguồn**: Aggregate từ adset-level pull (`120245051054160232` + `120245051794390232`)

| KPI | Giá trị | Cách tính | Verdict so với gate 30Shine |
|---|---|---|---|
| **Tổng spend** | **1,109,024 VND** (~1.11 tr) | Sum 2 adset: HN 445,943 + HCM 663,081 | Chưa tới ceiling 4.6M/3 ngày (~3.45M/4 ngày tương đương) → ~32% capacity, **chưa stress test scale** |
| **Tổng impressions** | **49,813** | HN 20,391 + HCM 29,422 | — |
| **Tổng reach** | **33,927** (note: có thể overlap 2 adset) | HN 14,689 + HCM 19,238 | Frequency TB 1.47 (chưa bão hoà nặng, gate <2.5) |
| **Tổng purchases** (offline conversion) | **44** | HN 23 + HCM 21 | 11 purchases/ngày TB |
| **CPA trung bình** | **25,205 VND** | 1,109,024 / 44 | ✅ Sát gate STAR 30K, vẫn pass |
| **3s view rate TB** | **7.12%** | (HN 1,325 + HCM 2,218) / 49,813 × 100 | ✅ Đạt gate ≥7% (vừa kịch trần) |
| **ThruPlay rate TB** | **1.45%** | (254 + 468) / 49,813 × 100 | Bình thường (gate watch-time chưa định) |
| **Hold p25 TB** | **0.66%** | (131 + 200) / 49,813 × 100 | Thấp (hold p25 lành mạnh thường >1%) — báo hiệu visual không sticky |
| **Hold p50 TB** | **0.25%** | (55 + 71) / 49,813 × 100 | Thấp — chỉ 25% người watch tới half video |
| **SLA TB** | **93/100** | (97 + 100 + 95 + 95 + 78) / 5 | Cao (gate pass thường ≥80) |
| **🏆 Video CPA tốt nhất** | Thera-Gồng-ổn-định — **CPA 12,133 VND** | 72,795 / 6 | Cheap nhất nhưng 3s view 3.37% (dưới gate) + SLA 78 → trần niche nhỏ |
| **💀 Video CPA tệ nhất** | Thera-Tài-2-tỷ — **CPA 50,610 VND** | 354,273 / 7 | ❌ Vượt gate STAR 30K 1.68× dù SLA 97 → **anti-pattern hook bait** |

### 1.3 Phát hiện mới: HN vs HCM gap lớn

**Nguồn**: Pull adset-level (2026-05-28 04:13 UTC).

| Trục | Adset HN (120245051794390232) | Adset HCM (120245051054160232) | Gap |
|---|---|---|---|
| Audience config | "Hà nội . Location . WIN . All . Thera Studio . 23-50" | "HCM . Location . WIN . All . Thera Studio . 23-50" | Same age 23-50, khác location |
| Daily budget | 500,000 VND/ngày | 500,000 VND/ngày | Same |
| Spend 4 ngày | 445,943 VND (89% capacity) | 663,081 VND (133% capacity — có thể có over-spend cap?) | HCM spend 1.49× HN |
| Impressions | 20,391 | 29,422 | HCM 1.44× HN (đồng pha spend) |
| Reach | 14,689 | 19,238 | HCM 1.31× HN |
| Frequency | 1.39 | **1.53** | HCM bắt đầu tiệm cận bão hoà |
| CPM | 21,870 VND | 22,537 VND | Tương đương (~+3% HCM) |
| CTR | 0.93% | 1.03% | HCM nhỉnh hơn (+11%) |
| **Purchases** | **23** | **21** | **HN nhiều hơn 9.5%** dù spend ít hơn |
| **CPA** | **19,389 VND ✅** ngách ngon | **31,575 VND ❌** vượt STAR | **HCM CPA 1.63× HN** |
| 3s view | 1,325 (6.50%) | 2,218 (7.54%) | HCM 3s rate cao hơn |
| ThruPlay rate | 254/20,391 = 1.25% | 468/29,422 = 1.59% | HCM cao hơn |
| Hold p25 rate | 131/20,391 = 0.64% | 200/29,422 = 0.68% | Tương đương |
| Hold p50 rate | 55/20,391 = 0.27% | 71/29,422 = 0.24% | Tương đương |

**Insight**:
- HCM **kéo người xem nhiều hơn** (CTR + 3s + thruplay đều cao hơn HN) NHƯNG **convert kém hơn** (CPA gấp 1.63× HN)
- Nguyên nhân khả thi: (a) caption Thera Studio mention "Quận Hà Đông" → match HN audience hơn, HCM viewer không relate location; (b) HCM bão hoà nhanh (frequency 1.53 vs 1.39); (c) HCM Thera Studio service chưa available (cabin riêng Thera Studio có thể chỉ ở HN salon Hà Đông?)
- **Action implied**: nếu giữ caption Hà Đông → tập trung scale HN, cắt budget HCM hoặc shoot variant caption không mention Hà Đông cho HCM

---

## PHẦN 2 — REVIEW CONCEPT THERA STUDIO

### 2.1 Bảng số liệu 5 video (sort theo CPA tăng dần — best → worst)

Mỗi video chạy 2 adset (A: HCM `120245051054160232`, B: HN `120245051794390232`). Số dưới là **aggregate 2 adset 4 ngày**.

| Rank | Video | Caption hook | Spend (VND) | Imps | 3s % | Hold p25 | Hold p50 | ThruPlay % | CPM (VND) | Purch | CPA (VND) | SLA |
|:-:|:-:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|:-:|
| **1** | Thera-Gồng-ổn-định | "Gồng mình cho hai chữ ổn định có phải lúc nào cũng là lựa chọn tốt nhất không?" | 72,795 | 4,573 | 3.37% ❌ | 0.13% | 0.07% | 0.42% | 15,919 | 6 | **12,133** ✅ | **78/100** ⚠ |
| **2** | Thera-Mô-hình-mới | "THERA STUDIO 1 NGỦ — MÔ HÌNH MỚI CHỈ CHUYÊN PHỤC HỒI" | 231,016 | 9,636 | 8.92% ✅ | 0.75% | 0.27% | 1.77% | 23,976 | 14 | **16,501** ✅ | **100/100** ⭐ |
| **3** | Thera-Tài-1-tỷ | "CĂN STUDIO NGAY QUẬN HÀ ĐÔNG MÀ TÀI CHÍNH DƯỚI 1 TỶ?" | 176,837 | 9,680 | 5.04% ❌ | 0.39% | 0.15% | 0.90% | 18,268 | 9 | **19,649** ✅ | **95/100** |
| **4** | Thera-55p-CVG | "Thera Studio 1 Ngủ: Căn hộ phục hồi 55 phút gỡ rối cổ vai gáy cho anh em văn phòng" | 209,846 | 9,089 | 7.44% ✅ | 1.03% | 0.52% | 1.72% | 23,089 | 8 | **26,231** ✅ | **97/100** ✅ (v4 verified) |
| **5** | Thera-Tài-2-tỷ | "TÀI CHÍNH DƯỚI 2 TỶ SỞ HỮU TRỌN VẸN 1 CĂN THERA STUDIO NGAY TRUNG TÂM QUẬN HÀ ĐÔNG?" | 354,273 | 14,174 | 8.33% ✅ | 0.69% | 0.20% | 1.71% | 25,003 | 7 | **50,610** ❌ | **97/100** |

**~~Note SLA preliminary~~** **v4 UPDATE — VERIFIED via keyframe**:
- **Thera-55p-CVG SLA verify UP: 95 → 97** ✅ (frame check confirm 3D animation Ping moment 1s đầu + demo gội Shiatsu + massage CVG)
- **Thera-Gồng-ổn-định SLA verify: 78 GIỮ NGUYÊN** ⚠ (frame check confirm visual stitching 5 scene rời rạc, không có signature → 3s view 3.37% fail explained)
- Chi tiết frame analysis ở Phần 2.3 từng video card

**Đối chiếu gate cứng (per memory `project_30shine_business_metrics`):**

| Video | CPA ≤30K STAR | 3s ≥7% | Spend hết 4.6M/3 ngày |
|---|:-:|:-:|:-:|
| Thera-Gồng-ổn-định | ✅ 12K | ❌ 3.37% | Chưa test (spend 73K = 1.6% capacity) |
| Thera-Mô-hình-mới | ✅ 16.5K | ✅ 8.92% | Chưa test (spend 231K = 5% capacity) |
| Thera-Tài-1-tỷ | ✅ 19.6K | ❌ 5.04% | Chưa test (spend 177K = 3.8% capacity) |
| Thera-55p-CVG | ✅ 26.2K | ✅ 7.44% | Chưa test (spend 210K = 4.6% capacity) |
| Thera-Tài-2-tỷ | ❌ 50.6K | ✅ 8.33% | Chưa test (spend 354K = 7.7% capacity) |

→ **4/5 video pass CPA gate, 3/5 pass 3s gate, 2/5 pass cả 2 gate (Thera-Mô-hình-mới + Thera-55p-CVG)**. Chưa video nào stress test scale ceiling.

### 2.2 Phân tích 2 adset HN vs HCM per video (chỉ V có data đủ)

**Nguồn**: Pull per-ad ngày 27/5 (data đủ nhất, 28/5 còn delay).

#### Thera-Tài-2-tỷ — Daily 27/5

| Adset | Ad ID | Spend | Imps | 3s plays | Purchases | CPA |
|---|---|---:|---:|---:|---:|---:|
| HCM | 120245051054190232 | 180,854 | 8,208 | 601 | 7 | **25,836** ✅ pass STAR |
| HN | 120245051794410232 | 19,251 | 596 | 60 | NA | N/A |

→ **Thera-Tài-2-tỷ trên HCM ngày 27/5 thực ra CPA 25.8K (pass gate)**. CPA TB 50K aggregate 4 ngày cao hơn vì:
- Ngày 25-26/5 ramp-up có thể CPA cao (chưa optimize)
- Ngày 28/5 purchase delay reporting → trên-spend chưa-có-conversion
- Tổng spend HN ad cộng dồn (19K + 38K = 57K) chỉ 7 purchases attributed → kéo TB

→ **Cần re-evaluate Thera-Tài-2-tỷ sau 7 ngày khi 28/5 conversion fully reported**.

#### Thera-Mô-hình-mới — Daily 27/5 (winner cả 2 thị trường)

| Adset | Ad ID | Spend | Imps | 3s plays | Purchases | CPA |
|---|---|---:|---:|---:|---:|---:|
| HCM | 120245051054240232 | 113,166 | 5,239 | 429 | 10 | **11,317** ✅ |
| HN | 120245051794400232 | 45,467 | 1,650 | 141 | 4 | **11,367** ✅ |

→ Thera-Mô-hình-mới **đồng nhất xuất sắc cả HN + HCM** (CPA ~11K cả 2). Đây là video duy nhất không có audience gap → pattern truly winner.

#### Thera-55p-CVG — Daily 27/5

| Adset | Ad ID | Spend | Imps | 3s plays | Purchases | CPA |
|---|---|---:|---:|---:|---:|---:|
| HCM | 120245051054170232 | 32,307 | 1,469 | 110 | NA | N/A |
| HN | 120245051794420232 | 85,548 | 4,269 | 262 | 8 | **10,693** ✅ XUẤT SẮC |

→ **Thera-55p-CVG HN ngày 27/5 CPA 10,693 VND** — actually CPA tốt nhất single-day single-adset trong cả batch. Aggregate CPA 26K cao vì HCM không có purchase + cộng dồn 4 ngày. **Hypothesis**: Thera-55p-CVG caption mention "anh em văn phòng" + "cổ vai gáy" + "55 phút" = USP concrete match tốt với HN audience giờ làm.

#### Thera-Tài-1-tỷ — Daily 27/5

| Adset | Ad ID | Spend | Imps | 3s plays | Purchases | CPA |
|---|---|---:|---:|---:|---:|---:|
| HCM | 120245051054250232 | 43,458 | 2,814 | 110 | 2 | **21,729** ✅ |
| HN | 120245051794370232 | 88,248 | 4,849 | 231 | 7 | **12,607** ✅ |

→ Thera-Tài-1-tỷ HN convert tốt hơn HCM 1.72× (cùng pattern HN > HCM cho concept Thera Studio).

#### Thera-Gồng-ổn-định — Daily 27/5

| Adset | Ad ID | Spend | Imps | 3s plays | Purchases | CPA |
|---|---|---:|---:|---:|---:|---:|
| HCM | 120245051054180232 | 19,887 | 1,101 | 39 | 2 | **9,944** ✅ |
| HN | 120245051794380232 | 41,171 | 2,738 | 81 | 4 | **10,293** ✅ |

→ Thera-Gồng-ổn-định đồng nhất 2 thị trường (cùng pattern Thera-Mô-hình-mới). NHƯNG 3s rate cực thấp (39/1101 = 3.5% HCM, 81/2738 = 3.0% HN). Ngày 28/5 Thera-Gồng-ổn-định HN bị Facebook **algorithm cắt budget** (chỉ spend 3,629 / 209 imps) — chứng tỏ thuật toán nhận diện engagement signal yếu.

**Insight chung từ adset breakdown**:
1. **HN consistently outperforms HCM trên Thera-Tài-2-tỷ/Thera-Tài-1-tỷ/Thera-55p-CVG** — gap 1.5-1.7× CPA
2. **Thera-Mô-hình-mới + Thera-Gồng-ổn-định đồng nhất** giữa 2 thị trường → đây là 2 concept "universal" hơn
3. **28/5 data thiếu purchase reporting**: chỉ 4/10 ad-day record có purchase value cho 28/5 → con số CPA TB hiện tại có thể **overstate 10-20%** khi reporting kết. Re-evaluate sau 2026-05-30.

### 2.3 Breakdown từng video (Hook 3s · Body · Proof · CTA · Evidence)

#### ⚠ Thera-Gồng-ổn-định — "Gồng mình cho hai chữ ổn định" (CPA TB 12K, 3s 3.37%, **SLA 78 v4 VERIFIED**)

**Caption đầy đủ Facebook** (lấy từ yt-dlp v4):
> ✖️ Gồng mình cho hai chữ "ổn định" có phải lúc nào cũng là lựa chọn tốt nhất không?
> ✖️ Tìm 1 nơi để an cư lập nghiệp khi mà giá nhà lên, kiếm tiền cũng ko kịp, căn hộ ưng ý thì... nhức đầu khi tính lãi suất?
> 👉👉 30Shine giới thiệu mô hình Thera Studio mới toanh - Không lãi suất - Không phải gồng gánh hành tháng - Bước ra đảm bảo không phê không lấy tiền!
> 🌟 Thera Studio 1 Ngủ đem lại:
> - Set up sẵn Cabin riêng tư, nội thất premium
> - Không ở đâu có: Giường SL-Tracking 60 chế độ dành riêng cho anh em văn phòng hay đau mỏi vai gáy
> - Trải nghiệm 55 phút Gội Combo 2 với Trọn bộ gội đầu Shiatsu...

**Source**: ad_id 120245051054180232 + 120245051794380232 / video_id `1295146939482556` / FB URL `share/v/1BGyNfMsqS` / duration 140s

**🔥 Frame verification (v4 — confirm visual stitching rời rạc)**:

| Timestamp | Visual | Text overlay | Verdict |
|---|---|---|---|
| **01s** | **POV office scene** — talent nằm cúi đầu mệt mỏi ngồi bàn làm việc, đồng nghiệp phía sau, lon nước có | "AE LÀM VĂN PHÒNG" | ⚠ Hook POV office plain — không có Ping moment / 3D animation. So với Thera-Mô-hình-mới → kém riêng biệt nhiều |
| **03s** | Same office scene — talent close-up | "AE LÀM VĂN PHÒNG / NGÀY LÀM 8 TIẾNG" | ⚠ Pain office rõ nhưng visual static 2 frames |
| **15s** | ⚠ **Talent chuyển sang outdoor BĐS** (talent áo Lacoste polo xanh trước toà nhà — visual y hệt Thera-Tài-2-tỷ/Thera-Mô-hình-mới nhưng KHÔNG có 3D animation hỗ trợ) | — | ⚠ Visual stitching rời rạc: office → outdoor BĐS → cabin (3 scene khác context) |
| **mid** | ⚠ Talent áo cờ đỏ sao vàng — background "TIKTOK TREND" | "ĐẦU NẶNG NHƯ ĐEO ĐÁ" | ⚠ Trend-jacking TikTok background lệch concept — pain wellness có nhưng visual lạc |
| **CTA** | Talent suit ngồi salon 30Shine background | "INBOX HOẶC GỌI HOTLINE / trải nghiệm ngay tại 30Shine" | ✅ CTA rõ + KHÁC asset CTA Thera-Tài-2-tỷ/Thera-Mô-hình-mới (talent khác, suit thay polo) — không cannibalize |

⚠ **Phát hiện qua frame**: Thera-Gồng-ổn-định **stitch 5 scene rời rạc** (office → outdoor BĐS → trend TikTok → salon) → giải thích RÕ tại sao 3s view chỉ 3.37%:
- Visual hook đầu (POV office plain) thiếu signature → khách lướt qua
- Transition giữa scenes lệch context → người ở lại confused
- Không có 3D animation hook signature như Thera-Mô-hình-mới/Thera-55p-CVG → thiếu pattern winner

- **Hook 3s**: Câu hỏi tu từ về "ổn định" — copy đắt, identity nam văn phòng 28-37 đang mỏi mệt với job an toàn. POV office (frame verify) đúng identity NHƯNG visual plain, không có Ping moment.
  - **Evidence visual fail**: 3s view rate aggregate 3.37% = (89+65)/(2944+1629) — dưới gate 7% rất nhiều.
  - **Day 27/5 HCM**: 39 3s plays / 1,101 imps = 3.54%. **Day 27/5 HN**: 81/2,738 = 2.96%. Cùng pattern thấp 2 thị trường → visual hook fail consistent.
- **Body**: Pattern A POV office + Pattern E bridge BĐS (caption gốc có "an cư lập nghiệp" + "lãi suất") — **GIỐNG Thera-Mô-hình-mới pattern nhưng execution stitching nhiều scene rời rạc**.
- **Proof**: Frame mid + CTA có cabin/salon nhưng KHÔNG có demo gội Shiatsu hoặc massage CVG visible (như Thera-55p-CVG).
  - **Evidence proof fail**: Hold p25 aggregate 0.13% = (5+1)/(2944+1629) — cực thấp. So Thera-Mô-hình-mới hold p25 0.75% → Thera-Gồng-ổn-định lose people **5.77×** nhanh hơn Thera-Mô-hình-mới.
- **CTA**: "INBOX HOẶC GỌI HOTLINE / trải nghiệm ngay tại 30Shine" — talent suit khác frame Thera-Tài-2-tỷ/Thera-Mô-hình-mới → tránh cannibalize asset.

**🔥 SLA breakdown VERIFIED v4** (confidence 90% sau frame check — giữ 78 như preliminary, có evidence cụ thể):

| TC | Score | Max | Rationale UPDATE |
|---|:-:|:-:|---|
| TC1 Đúng người | **18** | 20 | Identity nam VP đúng (Urban Performer 28-37 mỏi với job ổn định) + Caption gốc có "an cư lập nghiệp" + "lãi suất" bridge sang BĐS giống Thera-Mô-hình-mới → thực ra có bridge. Frame POV office "AE LÀM VĂN PHÒNG" confirm. Giữ 18 (trừ 2 vì hook 3s chỉ dùng câu hỏi tu từ chung, không trực tiếp wellness pain) |
| TC2 Đúng tone | **22** | 25 | Caption gốc KHÔNG có "anh em" (chỉ câu hỏi tu từ + "anh em" xuất hiện ở body sau). Frame text overlay có "AE LÀM VĂN PHÒNG" — vẫn tone. Giữ 22 vì hook caption thiếu vocative (caption phần đầu mới quan trọng) |
| TC3 Nội dung & Sáng tạo | **18** | 25 | Frame xác nhận **visual stitching 5 scene rời rạc** (office → outdoor BĐS → trend TikTok → salon). KHÔNG có 3D animation hook signature → đây là lý do cụ thể 3s view 3.37% fail. Pattern A POV + Pattern E bridge có cố nhưng execution lệch. Trừ 7 (2 lỗi: thiếu signature visual + stitching scene rời rạc) |
| TC4 Credibility & Bằng chứng | **10** | 15 | Frame mid + CTA có cabin/salon nhưng KHÔNG visible demo gội Shiatsu hoặc massage CVG (như Thera-55p-CVG có rõ). Hold p25 0.13% cực thấp confirm visual demo không hold attention. Trừ 5 |
| TC5 Format & Kỹ thuật | **10** | 15 | 3s 3.37% ❌ dưới gate 7% / hold p25 0.13% rất thấp / thruplay 0.42% / CTR 0.24% thấp. Visual stitching 5 scene fragmented → chất lượng technical kém. Algorithm Facebook 28/5 cắt budget HN ad → engagement signal yếu. Trừ 5 |
| **TOTAL** | **⚠ 78** | **100** | **v3: 78 preliminary → v4: 78 VERIFIED** (DƯỚI gate 90 → REWORK 3 lỗi cụ thể đã chỉ ở Phần 2.4) |

#### Thera-Mô-hình-mới — "THERA STUDIO 1 NGỦ — MÔ HÌNH MỚI CHỈ CHUYÊN PHỤC HỒI" (WINNER toàn diện, SLA 100, CPA 16.5K, 3s 8.92%)

**Caption đầy đủ (từ ad name)**: `"13240 . Không KOC . Concept Thera Studio . THERA STUDIO 1 NGỦ - MÔ HÌNH MỚI CHỈ CHUYÊN PHỤC HỒI . Cắt gội chăm da . 250526"`
**Caption gốc Facebook (từ batch3 Thera-Mô-hình-mới verified)**: 
> "💥💥 THERA STUDIO 1 NGỦ - MÔ HÌNH MỚI CHỈ CHUYÊN PHỤC HỒI - KHÔNG LÃI SUẤT HÀNG THÁNG CHO ANH EM
> 👉 30Shine giới thiệu mô hình Thera Studio mới toanh - 'giải pháp nhẹ gánh hơn' cho anh em - Không lãi suất - Không phải gồng gánh hàng tháng - Bước ra đảm bảo không phê không lấy tiền!
> 🌟 Thera Studio 1 Ngủ đem lại:
> - Set up sẵn Cabin riêng tư, nội thất premium
> - Không ở đâu có: Giường SL-Tracking 60 chế độ dành riêng cho anh em văn phòng hay đau mỏi vai gáy
> - Trải nghiệm 55 phút Gội Combo 2 với Trọn bộ gội đầu Shiatsu và làm sạch làn da bóng dầu, bụi mịn, căng thẳng suy nghĩ lâu ngày
> - Thiết kế studio + 1 với phân khu Lấy ráy tai Âm thoa..."

**Video file local**: `videos_to_analyze/1693573001768288.mp4` (video_id 1693573001768288)
**FB URL**: https://www.facebook.com/share/v/18GP677SeF/

- **Hook 3s**: ⭐ **Signature winner** (xác nhận từ batch3 visual breakdown):
  - 01s: Animation 3D model căn hộ floating + text "MỘT CĂN HỘ STUDIO BÂY GIỜ"
  - 03s: Cut sang talent áo polo xanh trong sảnh marble với text on-screen pain "LÃI SUẤT CHỒNG CHẤT"
  - **Ping moment đúng chuẩn**: pain trong 3s (gold standard hook 30Shine theo `feedback_sales_video_gold_standard`)
  - **Evidence ưu việt**: 3s view 8.92% — cao nhất batch (Thera-Gồng-ổn-định chỉ 3.37%, Thera-55p-CVG 7.44%). Hook 3D animation là UNIQUE chỉ Thera-Mô-hình-mới có.
- **Body**: Pattern E + Pattern K2 (theo playbook §3.5 + §3.K2):
  - Pattern E (Comparison BĐS Tây Hồ vs căn hộ phục hồi 55p) — leverage pain tài chính nam 28-37 mua nhà
  - Pattern K2 (Tech stacking): liệt kê 5 USP — Cabin riêng tư + Giường SL-Tracking 60 chế độ + Combo 2 Shiatsu + LRT Âm thoa + studio + 1
- **Proof**: 
  - Cabin Thera Studio thật (verify từ batch3 keyframe)
  - Gội Shiatsu khách thật trên chậu xanh blue light
  - Giường SL-Tracking visible
  - 3D animation hỗ trợ giải thích concept "studio + 1"
- **CTA**: Talent business shirt đứng trước cửa 30Shine, "inbox đặt lịch" rõ. **Reuse asset với Thera-Tài-2-tỷ** (cùng talent + frame) → risk cannibalize sẽ flag ở Phần 3.

**SLA breakdown** (từ batch3 verified):

| TC | Score | Max | Rationale (từ batch3) |
|---|:-:|:-:|---|
| TC1 | 20 | 20 | Cùng insight Urban Performer như Thera-Tài-2-tỷ, có thêm pain "lãi suất chồng chất" — nhấn đúng tâm lý nam 28-40 đang mua nhà đầu tiên |
| TC2 | 25 | 25 | Tone "anh em", "giải pháp nhẹ gánh hơn" — empathetic copy. Hook "lãi suất chồng chất" không misleading framing (không nói "sở hữu căn hộ") |
| TC3 | 25 | 25 | 3D animation hook = signature visual không trùng với bất kỳ video Thera Studio nào. Ping moment đúng chuẩn gold standard. Twist BĐS pain → wellness solution tự nhiên |
| TC4 | 15 | 15 | Demonstration cabin + Shiatsu + giường SL-Tracking. 3D animation hỗ trợ giải thích concept "studio + 1" |
| TC5 | 15 | 15 | 9:16 1080p, caption + hashtag chuẩn, không repost TikTok, có CTA "inbox đặt lịch" |
| **TOTAL** | **100** | **100** | **WINNER batch3** |

#### Thera-Tài-1-tỷ — "CĂN STUDIO NGAY QUẬN HÀ ĐÔNG MÀ TÀI CHÍNH DƯỚI 1 TỶ?" (CPA 19.6K, 3s thấp 5.04%, SLA 95)

**Caption từ ad name**: `"13240 . Không KOC . Concept Thera Studio . CĂN STUDIO NGAY QUẬN HÀ ĐÔNG MÀ TÀI CHÍNH DƯỚI 1 TỶ? . Cắt gội chăm da . 250526"`
**Video file local**: `videos_to_analyze/998704103127852.mp4` = `G2405.mp4` (verify trong batch3)

- **Hook 3s**: Tương tự Thera-Tài-2-tỷ (BĐS metaphor, hạ giá 2 tỷ → 1 tỷ). Suy giảm so với Thera-Tài-2-tỷ hook 8.33% → Thera-Tài-1-tỷ chỉ 5.04% (xuống 40%).
  - **Evidence**: Pattern Comparison BĐS đã hết freshness sau Thera-Tài-2-tỷ → Thera-Tài-1-tỷ cùng pattern bị bão hoà attention
- **Body**: Pattern E (Comparison BĐS Hà Đông DƯỚI 1 TỶ vs Thera Studio), cấu trúc giống Thera-Tài-2-tỷ
- **Proof**: Cabin + Shiatsu + giường (reuse asset Thera-Tài-2-tỷ/Thera-Mô-hình-mới theo batch3)
- **CTA**: Reuse asset CTA chung

**SLA breakdown** (từ batch3 verified, 95/100):

| TC | Score | Max | Rationale |
|---|:-:|:-:|---|
| TC1 | 19 | 20 | Insight tài chính nam 28-37, nhưng "Hà Đông DƯỚI 1 TỶ?" có thể alienate audience HCM/khu vực khác |
| TC2 | 25 | 25 | Tone "anh em", brand promise OK |
| TC3 | 22 | 25 | Pattern E đã dùng Thera-Tài-2-tỷ → repeat → trừ 3 (predictable) |
| TC4 | 15 | 15 | Demonstration đủ (cabin + Shiatsu + giường) |
| TC5 | 14 | 15 | Format chuẩn, hold p25 chỉ 0.39% → kỹ thuật visual fade nhanh (trừ 1) |
| **TOTAL** | **95** | **100** | |

#### 🔥 Thera-55p-CVG — "Thera Studio 1 Ngủ: Căn hộ phục hồi 55 phút gỡ rối CVG cho anh em văn phòng" (CPA 26.2K ngách ngon, 3s 7.44% sát gate, **SLA 97/100 ✅ v4 VERIFIED**)

**Caption đầy đủ Facebook** (lấy từ yt-dlp v4):
> 👉🏻 Thera Studio 1 Ngủ: "Căn hộ phục hồi" 55 phút gỡ rối cổ vai gáy cho anh em văn phòng
> 👉🏻 Nghĩ đến việc sở hữu căn hộ Studio trung tâm Hà Đông, nhiều anh em ngán ngẩm cảnh gồng gánh nợ ngân hàng 6-7 tỷ. Nhưng Thera Studio 1 Ngủ lại là một trải nghiệm hoàn toàn khác: Không cần ôm nợ, anh em chỉ trả phí theo giờ để tận hưởng không gian "service apartment" phục hồi sức khỏe riêng tư tuyệt đối! Chuỗi ngày chạy deadline khiến "đầu nặng như đeo đá", da bết dầu và vai gáy căng cứng sẽ được giải tỏa trọn vẹn chỉ trong 55 phút:
> ▪️ Thả lỏng trên giường massage SL-Tracking 60 chế độ, con lăn miết dọc từ vai đến thắt lưng xả mỏi cực đã.
> ▪️ Gội đầu Shiatsu thư giãn kết hợp làm sạch sâu làn da bóng dầu vì căng thẳng và nắng nóng.
> ▪️ Reset tâm trí trong cabin 1 ngủ kín đáo, nội thất premium cùng phân khu âm thoa LRT êm ái.
> Thích xả hơi nhưng ngại cảnh spa đông đúc? Đây chính là "trạm sạc" thiết kế riêng để anh em bước ra với giao diện sáng sủa, sảng khoái và phong độ nhất.

**Source**: ad_id 120245051054170232 + 120245051794420232 / video_id `1662013048339962` / FB URL `share/v/1ChQQdYCAU` / duration 114s

**🔥 Frame verification (v4 — Claude multimodal view 5 keyframes)**:

| Timestamp | Visual | Text overlay | Verdict |
|---|---|---|---|
| **01s** | ⭐ **3D animation Studio apartment floating + talent áo Lacoste polo xanh** đứng trước toà nhà marble | "Căn hộ Studio" | **PING MOMENT giống Thera-Mô-hình-mới** — pattern signature 3D animation winner CONFIRMED |
| **03s** | Talent close-up trong sảnh marble white | — | Talent transition, visual hold tốt |
| **15s** | **Demo gội Shiatsu thật trên chậu xanh blue light** | "Đau mỏi áp lực" | ✅ Proof gội Shiatsu confirmed |
| **mid** | **Demo massage cổ vai gáy** với staff áo trắng + cabin Thera Studio (cửa sổ thành phố) | "phục hồi tinh thần & thể chất" | ✅ **DOUBLE proof** — 2 demonstration (gội + massage CVG) |
| **CTA** | Staff serve khách trong cabin riêng | "để em ưu tiên căn hộ độc đáo riêng tư" | ✅ CTA personal, **không reuse asset Thera-Tài-2-tỷ/Thera-Mô-hình-mới** → tránh cannibalize |

- **Hook 3s**: ⭐ **3D animation hook GIỐNG Thera-Mô-hình-mới** — đã under-estimate trong v3 vì không pull được video. Studio apartment 3D model floating + talent Lacoste polo xanh + text overlay "Căn hộ Studio". Hold p25 aggregate 1.03% — **cao nhất 5 video** confirms visual đầu hold tốt.
- **Body**: Pattern K2 (USP stacking) verified — caption gốc có 3 bullets USP rõ (giường SL-Tracking + gội Shiatsu + cabin 1 ngủ) + Pattern A (POV nam VP "đầu nặng như đeo đá").
- **Proof**: ⭐ **3 demonstration verified qua frame** — gội Shiatsu (15s) + massage CVG (mid) + cabin riêng (CTA). Multi-proof, mạnh hơn Thera-Tài-2-tỷ/Thera-Mô-hình-mới (chỉ có gội Shiatsu).
- **CTA**: "để em ưu tiên căn hộ độc đáo riêng tư" + scene staff serving — **KHÁC CTA Thera-Tài-2-tỷ/Thera-Mô-hình-mới** (không reuse talent business shirt) → giải pháp tốt cho cannibalize asset problem.

**🔥 SLA breakdown VERIFIED v4** (confidence 95% sau frame check):

| TC | Score | Max | Rationale UPDATE |
|---|:-:|:-:|---|
| TC1 | **20** | 20 | Caption explicit "anh em văn phòng" + "cổ vai gáy" = Urban Performer rõ + pain wellness cụ thể. Frame 01s "Căn hộ Studio" hook đúng identity. |
| TC2 | **25** | 25 | "anh em" rõ + ngôn ngữ "phục hồi/gỡ rối/đầu nặng như đeo đá" — không phù phiếm. Default 25 per memory. |
| TC3 | **24** ⬆️ | 25 | **v3: 22 → v4: 24** ⭐ Frame xác nhận có 3D animation Ping moment 1s đầu giống Thera-Mô-hình-mới (mình đã thiếu evidence v3). Caption gốc đầy đủ với 3 USP bullets + concept platform "Căn hộ phục hồi" + bridge pain BĐS nợ 6-7 tỷ → wellness. Trừ 1 vì 3D animation đơn giản hơn Thera-Mô-hình-mới (Thera-Mô-hình-mới có twist sảnh marble + "lãi suất chồng chất" text 3s đắt hơn). |
| TC4 | **13** | 15 | Frame xác nhận có demo cabin + gội Shiatsu + massage CVG (multi-proof). Lý do không tăng max: brand "30 Shine" không visible rõ trên cabin trong frame mình view (Thera-Mô-hình-mới có branded "30 Shine" trên cabin rõ). |
| TC5 | **15** | 15 | 3s 7.44% ✅ / hold p25 1.03% cao nhất / CPM 23K / CTR 1.40% / ad stable. Format 9:16 1080p. |
| **TOTAL** | **🔥 97** ⬆️ | **100** | **v3: 95 preliminary → v4: 97 VERIFIED** |

#### Thera-Tài-2-tỷ — "TÀI CHÍNH DƯỚI 2 TỶ SỞ HỮU 1 CĂN THERA STUDIO" (anti-pattern: SLA 97 nhưng CPA 50K, 3s cao 8.33% nhưng convert tệ)

**Caption từ ad name**: `"13240 . Không KOC . Concept Thera Studio . TÀI CHÍNH DƯỚI 2 TỶ SỞ HỮU TRỌN VẸN 1 CĂN THERA STUDIO NGAY TRUNG TÂM QUẬN HÀ ĐÔNG? . Cắt gội chăm da . 250526"`
**Caption gốc Facebook (từ batch3 Thera-Tài-2-tỷ verified)**:
> "💥💥 TÀI CHÍNH DƯỚI 2 TỶ SỞ HỮU TRỌN VẸN 1 CĂN THERA STUDIO NGAY TRUNG TÂM QUẬN HÀ ĐÔNG?
> 👉 Cụ thể là chỉ từ 1XXK cho sự riêng tư premium để phục hồi tinh thần và thể chất mà không ai làm phiền
> 👉 30Shine giới thiệu mô hình Thera Studio mới toanh - Không lãi suất - Không phải gồng gánh hàng tháng - Bước ra đảm bảo không phê không lấy tiền!..."

**Video file local**: `videos_to_analyze/2211726972897662.mp4`
**FB URL**: https://www.facebook.com/share/v/1Kzw7VP521/

- **Hook 3s**: Talent áo polo xanh đứng ngoài đường trước toà cao tầng + xe sang Mercedes trắng — visual "anh em có tiền đi tìm BĐS Hà Đông", text overlay punch line BĐS (verify từ batch3 keyframe).
  - **Hook KÉO ĐÚNG audience BĐS, không kéo audience wellness** → đây là root cause CPA 50K
  - **Evidence quan trọng**: 3s view 8.33% (cao nhất trong Thera-Tài-2-tỷ/Thera-Tài-1-tỷ cả batch) NHƯNG conversions thấp → hook bait
- **Body**: Pattern E (Comparison BĐS Hà Đông 2 tỷ vs Thera Studio 1XXK) per batch3. Twist BĐS → wellness predictable, chưa có Ping moment trong 3s
- **Proof**: Interior cabin thật + gội Shiatsu thật + giường SL-Tracking + branded "30 Shine" trên cabin
- **CTA**: Outfit business shirt + gesture pointing + "Inbox/hotline" rõ

**SLA breakdown** (từ batch3 verified, 97/100):

| TC | Score | Max | Rationale |
|---|:-:|:-:|---|
| TC1 | 20 | 20 | Caption explicit "anh em văn phòng hay đau mỏi vai gáy" + "căng thẳng lâu ngày" = insight Urban Performer rất cụ thể |
| TC2 | 25 | 25 | Tone "anh em" tuyệt đối, brand promise "không phê không lấy tiền" persuasive |
| TC3 | 22 | 25 | Concept BĐS metaphor cho wellness room đồng pha Garage Phong Độ umbrella, branded experience name "Thera Studio 1 Ngủ" chuẩn gold standard. Twist BĐS→salon có nhưng predictable, chưa có Ping moment trong 3s (trừ 3) |
| TC4 | 15 | 15 | Demonstration đủ (cabin riêng tư + Shiatsu khách thật + giường SL-Tracking + chậu gội). Specificity "60 chế độ / 55 phút / Lấy ráy tai Âm thoa" |
| TC5 | 15 | 15 | 9:16 1080p, caption có hook + bullet structure + CTA cuối, hashtag 5 cái có #30Shine branded, không repost TikTok |
| **TOTAL** | **97** | **100** | **SLA cao** |

**Vấn đề CỐT LÕI**: SLA 97/100 nhưng CPA 50,610 VND = **hook bait**. SLA cao không cứu được misleading intent. 

**Calculation evidence anti-pattern**:
- 3s view 8.33% (cao) — hook visual hấp dẫn click
- Hold p25 0.69% — drop nhanh sau hook (visual sau không match expectation)
- Cost per 3s view = 354,273 / 1,181 = **300 VND/3s view** (đắt — Thera-Mô-hình-mới chỉ 23,976/859×1000... wait, let me recompute. 231,016 / 859 = 269 VND/3s view; so similar cost per view giữa Thera-Tài-2-tỷ và Thera-Mô-hình-mới)
- Cost per purchase Thera-Tài-2-tỷ vs Thera-Mô-hình-mới: 50,610 vs 16,501 → Thera-Tài-2-tỷ đắt **3.07×** Thera-Mô-hình-mới
- Funnel collapse từ 3s → purchase: Thera-Tài-2-tỷ = 1,181 3s → 7 purchases = 0.59% conversion. Thera-Mô-hình-mới = 859 3s → 14 purchases = 1.63% conversion. **Thera-Tài-2-tỷ funnel chết yếu hơn Thera-Mô-hình-mới 2.76×** dù hook đẹp hơn

### 2.4 Knowhow rút ra

#### 🟢 Tốt ở điểm nào (lặp lại trong winners, có evidence)

1. **Caption explicit USP concrete** ("55 phút", "Mô hình mới", "Phục hồi", "Cổ vai gáy") match insight Urban Performer
   - Evidence: Thera-Mô-hình-mới và Thera-55p-CVG đều có USP concrete → CPA pass gate (16.5K + 26.2K). Thera-Gồng-ổn-định thiếu USP concrete → SLA TC3 trừ 7
   - Memory: `feedback_no_fabricated_promo` — không bịa promo, USP phải concrete và truthful
2. **Vocative "anh em"** + ngôn ngữ "phục hồi/bảo dưỡng" — không phù phiếm, match brand voice "Đáng tin > Vui vẻ"
   - Evidence: Thera-Gồng-ổn-định thiếu "anh em" → TC2 trừ 3 (per `feedback_vocative_sales_video`)
   - Memory: `feedback_sales_video_gold_standard` — tone "anh em", không "các con vợ"
3. **Demonstration cabin thật + giường JT-X8 thật** → TC4 SLA cao + trust signal
   - Evidence: Thera-Tài-2-tỷ/Thera-Mô-hình-mới/Thera-Tài-1-tỷ đều có demo cabin + Shiatsu + giường (per batch3 keyframe), đều TC4 = 15/15
   - Source: playbook §1.5 "Giường gội signature JT-X8" + 5 feature proprietary
4. **3D animation hook Thera-Mô-hình-mới** = signature visual chỉ Thera-Mô-hình-mới có
   - Evidence: Thera-Mô-hình-mới CTR 0.93% cao + 3s 8.92% cao + SLA 100/100. Single-day CPA HN ngày 27/5 = 11,367 VND
   - Pattern lặp: chưa có video khác dùng 3D animation hook

#### 🚀 Scale từ điểm nào (element nhân ra được)

1. **Pattern "Mô hình MỚI + tên dịch vụ proprietary 'Thera Studio'"** (Thera-Mô-hình-mới) — biến tên service thành brand asset
   - Evidence: Thera-Mô-hình-mới thắng cả 2 thị trường HN + HCM CPA ~11K
   - Reference: framework naming nâng tầng trong playbook §2 — "biến tên service thành brand asset"
   - Apply: nhân lên cho 6 video tiếp với variant tên proprietary ("Pod Phục Hồi", "Studio Bảo Dưỡng", "Reset Cabin", "Khoang Hồi Sức"...)
2. **Hook "lãi suất chồng chất / Mỗi tháng" (Thera-Mô-hình-mới)** — đánh đúng pain tài chính nam 28-37
   - Evidence: Thera-Mô-hình-mới caption gốc có 3 lần nhắc tới financial pain ("không lãi suất", "không gồng gánh hàng tháng", "giải pháp nhẹ gánh hơn")
   - Reference: playbook §1.3 — "Cặp N3 + N9 = paradox cốt lõi" — pain rational ngoài wellness bridge sang wellness
   - Apply: nhân ra cho hook khác ("lãi vay xe", "học phí con", "chi sinh hoạt", "tiền điện nước hè")
3. **Tập trung adset HN cho concept Thera Studio**
   - Evidence: HN CPA 19.4K vs HCM 31.6K (gap 1.63×). HN purchases 23 > HCM 21 dù spend ít hơn
   - Hypothesis: caption mention "Hà Đông" location → match HN audience hơn HCM
   - Apply: vòng tới push HN budget ×2, giảm HCM 50% hoặc shoot variant không mention location cho HCM

#### 🔧 Sửa ở điểm nào (kéo CPA xuống, có evidence)

1. **DROP hook BĐS "Tài chính dưới X tỷ"** (Thera-Tài-2-tỷ = CPA 50K, Thera-Tài-1-tỷ = CPA 19.6K nhưng 3s thấp 5.04%)
   - Evidence Thera-Tài-2-tỷ: SLA 97 nhưng funnel 3s → purchase = 0.59% (Thera-Mô-hình-mới = 1.63%, gấp 2.76×)
   - Evidence Thera-Tài-1-tỷ: hold p25 0.39% (1/3 Thera-Mô-hình-mới ratio) → khách thoát ngay sau hook BĐS
   - Action: Stop Thera-Tài-2-tỷ hoàn toàn. Thera-Tài-1-tỷ giảm budget, test variant hook không BĐS
2. **CTA reuse asset** giữa Thera-Tài-2-tỷ/Thera-Mô-hình-mới/Thera-Tài-1-tỷ (cùng talent business shirt + pointing gesture)
   - Evidence: batch3 đã note "Reuse asset với Thera-Tài-2-tỷ" cho cả Thera-Mô-hình-mới và Thera-Tài-1-tỷ
   - Risk: cannibalize attention — khách bão hoà nhanh khi thấy cùng frame CTA
   - Action: Shoot 2-3 variant CTA frame khác (vd talent khác / setting khác / call-out khác)
3. **Thera-Gồng-ổn-định "Gồng mình ổn định" sửa 3 lỗi cụ thể** (SLA 78, gate gấp 90):
   - **Lỗi 1 — thiếu "anh em" vocative** → Caption mới: "Anh em đang gồng mình cho hai chữ ổn định..."
   - **Lỗi 2 — không bridge sang Thera Studio** → Thêm dòng 2: "...Thera Studio mới của 30Shine: 55 phút phục hồi cho người 'gồng' nhiều rồi"
   - **Lỗi 3 — visual hook không hold** (3s 3.37%) → Shoot lại với hoặc (a) 3D animation kiểu Thera-Mô-hình-mới hoặc (b) POV bối cảnh cụ thể (talent ở văn phòng giờ mệt) hoặc (c) demonstration mở cabin Thera

### 2.5 Verdict concept Thera Studio

> **CONCEPT THERA STUDIO → SCALE (có điều kiện)** vì:
> - **CPA TB 25,205 VND ✅** trong khung ngách ngon 22-28K (per memory `project_30shine_business_metrics`)
> - **4/5 video pass CPA gate**, SLA TB 93/100
> - Có pattern winner rõ (Thera-Mô-hình-mới = Mô hình mới + 3D animation hook + USP 55 phút)
> - **HN audience winner over HCM** (CPA gap 1.63×) → có dimension scale rõ
>
> **NHƯNG cần:**
> - DROP Thera-Tài-2-tỷ (anti-pattern hook bait BĐS, CPA 50K dù SLA 97)
> - REWORK Thera-Gồng-ổn-định (3 lỗi cụ thể đã chỉ ở Phần 2.4 mục 🔧.3)
> - MAINTAIN Thera-Mô-hình-mới + Thera-55p-CVG + Thera-Tài-1-tỷ với budget khác nhau
> - Tập trung adset HN, giảm HCM hoặc shoot variant cho HCM
> - Re-evaluate Thera-Tài-2-tỷ sau 2026-05-30 khi 28/5 conversion fully reported

---

## PHẦN 3 — CROSS-VIDEO SYNTHESIS

### 3.1 Pattern chung 2 winner top (Thera-Gồng-ổn-định CPA cheapest + Thera-Mô-hình-mới winner toàn diện)

| Yếu tố | Thera-Gồng-ổn-định (CPA 12K, SLA 78) | Thera-Mô-hình-mới (winner toàn diện) | Pattern chung WIN | Evidence |
|---|---|---|---|---|
| Vocative | Không có "anh em" (TC2 mất 3) | "anh em" rõ trong caption gốc + nhiều lần | **"Anh em" default cho 30Shine** | Memory `feedback_vocative_sales_video` |
| Pain framing | "ổn định" (job/life uncertainty) | "lãi suất chồng chất" (BĐS pain) | **Pain rational ngoài wellness** → bridge sang wellness | Playbook §1.3 N3+N9 paradox |
| USP concrete | Không nói (TC3 mất 7) | "Mô hình mới" + "60 chế độ" + "55 phút" + "5 feature proprietary" | **Số/feature cụ thể trong caption** | Playbook §1.5 giường JT-X8 |
| Visual hook | 3s 3.37% — chưa giữ được (TC5 mất 5) | 3D animation căn hộ floating Ping moment | **Signature visual đầu = Ping moment** | Playbook §3.A POV pattern, batch3 Thera-Mô-hình-mới keyframe |
| Bridge to wellness | Caption không bridge | "không lãi suất hàng tháng" → "Thera Studio" tự nhiên | **Anti-pain financial** | Memory `feedback_no_fabricated_promo` |
| Demo elements | Caption không mention | "Cabin + giường SL-Tracking + Shiatsu + LRT Âm thoa" liệt kê cụ thể | **Demonstration explicit** | Playbook §1.5 |

**Insight cốt lõi**: Nam 28-37 VP **không click vì spa/wellness** — họ click vì pain rational (tài chính / job / ổn định) → hook lái sang wellness. Đây là chuyển dịch entry point quan trọng vs hook truyền thống "phục hồi cổ vai gáy" mass.

**Evidence cho insight**:
- 4/5 video winning có pain rational ngoài wellness (Thera-Mô-hình-mới BĐS, Thera-Tài-2-tỷ BĐS, Thera-Tài-1-tỷ BĐS, Thera-55p-CVG USP, Thera-Gồng-ổn-định ổn định)
- 1/5 video duy nhất Thera-55p-CVG nói trực tiếp wellness pain ("cổ vai gáy") nhưng kết hợp USP "55 phút" → cũng winner CPA
- Reference: per playbook §1.3 — "Cặp N3 + N9 = paradox cốt lõi cần giải đầu tiên" — N3 = "30Shine chỉ làm tóc", N9 = "sợ trông yếu nếu đi spa" → giải pháp = pain rational → bridge

### 3.2 Anti-pattern flags (có evidence cụ thể)

⚠️ **Thera-Tài-2-tỷ hook bait BĐS**:
- **Evidence number**: SLA 97/100 nhưng CPA 50,610 VND = 2.53× gate STAR 20,000
- **Funnel calculation**: 3s view rate 8.33% (cao, click qua hook) → hold p25 0.69% (drop nhanh) → purchase rate 7/1181 = 0.59% (rất thấp)
- **So sánh đồng cấp Thera-Mô-hình-mới**: cùng pattern Comparison nhưng Thera-Mô-hình-mới hold p25 0.75% và purchase rate 14/859 = 1.63% → Thera-Mô-hình-mới funnel khoẻ 2.76×
- **Rule rút ra**: SLA cao + 3s view cao + CPA chết → **hook bait**. Check intent match hook ↔ service trước khi scale

⚠️ **Thera-Gồng-ổn-định trần niche thấp**:
- **Evidence number**: spend chỉ 73K (1.6% capacity 4.6M), impressions 4,573 (1/3 Thera-Mô-hình-mới imps 9,636). 3s view 3.37% chứng tỏ Facebook algorithm signal yếu
- **Algorithm behavior**: Ngày 28/5 Thera-Gồng-ổn-định HN ad bị cắt budget (chỉ 3,629 VND / 209 imps) — Facebook nhận diện engagement thấp tự reduce
- **Hypothesis trần niche**: Concept "ổn định" có thể đánh trúng PHỄU NIÊM YẾT NHỎ (top 1-5% nam đang chán job đặc biệt) chứ không scale ra mass
- **Test plan**: push budget Thera-Gồng-ổn-định ×3 (300K/3 ngày) verify CPA giữ ≤30K hay vỡ. Nếu vỡ → niche thật, drop. Nếu giữ → sửa visual hook để mở phễu rộng

⚠️ **Cannibalize CTA asset Thera-Tài-2-tỷ/Thera-Mô-hình-mới/Thera-Tài-1-tỷ**:
- **Evidence**: batch3 ghi rõ "Reuse asset CTA chung" cho Thera-Mô-hình-mới và Thera-Tài-1-tỷ (cùng talent business shirt + gesture pointing như Thera-Tài-2-tỷ)
- **Risk lý thuyết**: khi 3 video chạy đồng thời, khách nhìn cùng frame CTA → khó phân biệt 3 video khác nhau → bão hoà attention
- **Action**: shoot 3 variant CTA frame khác nhau (talent + setting + verbal CTA khác). Test ABC variant trên adset HN trước.

⚠️ **HCM audience không match concept Thera Studio caption "Hà Đông"**:
- **Evidence**: HCM CPA 31,575 VND vs HN 19,389 VND (gap 1.63×)
- **Evidence detail**: HCM 3s rate cao hơn HN (7.54% vs 6.50%) nhưng convert thấp hơn — chứng tỏ HCM viewer click vì curiosity (Hà Đông là đâu?) nhưng không relate location → không convert
- **Action**: Cắt 50% budget HCM cho Thera-Tài-2-tỷ/Thera-Tài-1-tỷ (BĐS Hà Đông). Hoặc shoot variant không mention Hà Đông cho HCM market

⚠️ **28/5 conversion data incomplete (data caveat)**:
- **Evidence**: 11/20 ad-day record có `actions:omni_purchase = "Not available"` cho 28/5
- **Hypothesis**: Meta typically delay 24-48h offline conversion reporting
- **Action**: Báo cáo này v3 chốt cho 25-27/5 (3 ngày full data) + 28/5 partial. Re-evaluate tổng kết tuần ngày 2026-05-31 sau khi 28/5 reporting đủ.

---

## PHẦN 4 — NEXT STEP (ACTIONABLE)

### 4.1 Action từ tín hiệu ads Thera Studio (5 video)

| Video | Action | Ngân sách suggest vòng tới | Lý do (có evidence) |
|---|---|---|---|
| **Thera-Mô-hình-mới** "Mô hình mới phục hồi" | **SCALE ×3** (HN priority, HCM giảm) | 2,000,000 VND / 3 ngày | Winner: CPA 16.5K + 3s 8.92% + SLA 100. Single-day HCM ngày 27/5 CPA 11,317 và HN 11,367 — đồng nhất → có scale room. 3D animation signature → nhân pattern cho 2 video shoot mới. **Split**: 70% budget HN (1,400K), 30% HCM (600K) — test giả thuyết HN winner |
| **Thera-55p-CVG** "Căn hộ phục hồi 55p" | **🔥 SCALE HN ×3** (SLA verified up) | 1,000K/3 ngày HN, 300K/3 ngày HCM | **v4 UPGRADE**: SLA verify 97 (frame confirm 3D animation Ping moment + 3 demo). CPA HN ngày 27/5 = **10,693 VND** best single-day. Có pattern giống Thera-Mô-hình-mới + CTA KHÔNG reuse asset (tránh cannibalize). Đủ evidence để scale ngay không cần thêm test verify. |
| **Thera-Tài-1-tỷ** "Tài chính < 1 tỷ" | **IMPROVE hook** + giảm budget HCM | 150K/3 ngày (chỉ HN), 0 HCM | 3s thấp 5.04% (dưới gate), hold p25 0.39%. Hook BĐS-lite risk hook bait. HN ngày 27/5 CPA 12,607 OK. Test variant hook không BĐS. HCM CPA 21K vẫn pass gate nhưng signal yếu, drop để dồn budget |
| **Thera-Gồng-ổn-định** "Gồng mình ổn định" | **REWORK 3 lỗi** rồi test variant | 100K / 3 ngày test variant | CPA 12K rất tốt NHƯNG SLA 78 (mất vocative + bridge + visual hook). Shoot variant fix: (a) thêm "anh em" vocative, (b) bridge sang Thera Studio rõ 5s đầu, (c) visual hook kiểu Thera-Mô-hình-mới 3D animation. Test 1 variant trước rồi mới scale |
| **Thera-Tài-2-tỷ** "Tài chính < 2 tỷ" | **DROP HCM ngay** + theo dõi HN sau 30/5 | 0 VND HCM, theo dõi HN 50K/ngày sau khi 28/5 reporting đủ | CPA aggregate 50K do HCM chính (HCM ad spend 297K) — anti-pattern hook bait. HN ngày 27/5 chưa có purchase data đủ → wait. Re-evaluate 31/5 sau khi conversion delay clear |

**🔥 v4 Tổng ngân sách Thera Studio vòng tới (UPDATED sau frame verify)**: 2,000K + 1,300K (Thera-55p-CVG upgrade) + 150K + 100K + 50K = **3,600K / 3 ngày** = ~78% spend velocity test rule 4.6M/3 ngày → tăng từ baseline 1,109K/4 ngày (~277K/ngày → 1,200K/ngày = **×4.3 budget**). Dư 1,000K cho 1-2 variant mới + Video #6 thử.

**Allocation theo audience (UPDATED v4)**:
- HN budget: 1,400 (Thera-Mô-hình-mới) + 1,000 (Thera-55p-CVG) + 150 (Thera-Tài-1-tỷ) + 50 (Thera-Tài-2-tỷ theo dõi) + ? (Thera-Gồng-ổn-định variant) = ~**2,600K → 72% budget**
- HCM budget: 600 (Thera-Mô-hình-mới) + 300 (Thera-55p-CVG) + 0 + ? = ~**900K → 25% budget**
- Variant slot: 100K = 3% (cho Thera-Gồng-ổn-định V2 sau khi shoot)
- **🆕 ĐỀ XUẤT thêm**: 200K/3 ngày test boost paid Video #6 (Threads trend + nóng 40°C) — angle mới chưa test

### 4.2 Plan concept TOUR DU LỊCH (chuyển từ Phần 2.2 placeholder cũ)

**Status hiện tại**: 5 video đã air theo brief Chương, nhưng KHÔNG xuất hiện trong campaign `120242134491760232` (chỉ thấy Thera). Cần xác nhận location.

**Evidence không tìm thấy**:
- Pull `ads_get_ad_entities` 3 ad accounts queryable (279396690, 671545627449956, 3420547021605953) window 25-28/5 → 0 ad nào có name chứa "Tour", "du lịch", "escape", "resort", "cabin"
- Account 30Shine Company main (1615908848432670, 1654703311219890, 1737310129644298) — không thể pull vì DISABLED hoặc MCP not enabled
- File CSV `Báo-cáo-chưa-đặt-tên-từ-Tháng-5-24-2026-đến-Tháng-5-28-2026.csv` có 110 row nhưng KHÔNG có URL field, search "tour" không match

**Action vòng tới (theo thứ tự priority):**

1. **Chương cung cấp 1 trong 3 thứ**:
   - (a) Campaign/adset ID của Tour ads trong account 671545627449956 (nếu thuộc 1 campaign khác)
   - (b) Account ID + auth nếu Tour chạy ở Company main account
   - (c) Xác nhận platform khác (TikTok / organic)
2. Sau khi có ID → pull data + chạy lại Phần 2 đầy đủ theo cùng format Thera Studio
3. **Hypothesis pre-fill (cần verify khi có data)**:
   - **Risk hook bait**: nếu Tour dùng visual escape (biển/resort/máy bay/checkin), tương tự Thera-Tài-2-tỷ hook BĐS → mass click nhưng intent wellness không match → CPA cao. Kiểm tra hold p25 + funnel 3s→purchase sớm
   - **Cơ hội**: format "Tour du lịch 45 phút" có khả năng đánh trúng pain "không có thời gian đi nghỉ" của nam 28-37 (job + gia đình). Winner hook tiềm năng: **countdown "45 phút thay vì 3 ngày Đà Lạt"** (anchor giá thời gian) hoặc **"Đi tour mỗi tháng — không cần nghỉ phép"** (regular access)
4. **So sánh anti-pattern với Thera Studio**: nếu Tour có pattern Comparison "Tour du lịch X triệu/3 ngày vs Tour 45 phút 1XXk" → có thể bị tương tự Thera-Tài-2-tỷ (visual du lịch hấp dẫn nhưng intent không match wellness)
5. **Audience hypothesis HN vs HCM**: Tour nếu nhắm escape lifestyle có thể HCM convert tốt hơn HN (HCM mass affluent + đi du lịch nhiều hơn). Ngược pattern Thera Studio.

### 4.3 Plan concept JIMJIBANG (chuyển từ Phần 2.3 placeholder cũ)

**Status**: 5 video chưa process per brief Chương (chưa shoot/chưa air).

**Pre-launch hypothesis (research-backed):**

1. **Risk TC1 lệch audience**: từ "jimjibang" (찜질방) là sauna kiểu Hàn Quốc — Việt hoá thấp. Tệp audience phân hoá:
   - **Tier A (premium)**: đã đi Hàn Quốc / xem K-content nhiều → nhận diện jimjibang, có aspirational value
   - **Tier B (mass)**: chưa biết jimjibang → cần giải thích, mất 3-5s đầu video, risk 3s view fail như Thera-Gồng-ổn-định
2. **Cross-reference với Thera-Gồng-ổn-định**: cùng pattern "concept identity ngôn ngữ niche" → cần học bài học Thera-Gồng-ổn-định (caption thiếu bridge + thiếu USP concrete + visual không hold)
3. **Memory reference**: per playbook §1.4 — brand voice "Đáng tin > Vui vẻ" + tránh "ngôn ngữ phù phiếm". Jimjibang có thể nghe phù phiếm với tier B nếu không bridge

**Action vòng tới (theo thứ tự):**

1. **Pre-launch khảo sát nhanh**: 5-10 nam 28-37 (1 nửa đã đi Hàn, 1 nửa chưa) xem nhận diện "jimjibang" không + cảm giác về từ này
2. **Test 3 variant caption** ngay từ batch đầu để probe framing winner:
   - **VARIANT A** — "jimjibang" explicit (cho audience đã biết K-content)
     - VD caption: "Anh em đã thử jimjibang ở Seoul chưa? 30Shine mang về Việt Nam — 55 phút phục hồi kiểu Hàn"
     - Hypothesis: Identity premium, winner cho tier A. Risk reach thấp.
   - **VARIANT B** — "Phòng tắm hơi Hàn Quốc" (cho audience chưa biết jimjibang, mass)
     - VD caption: "Phòng tắm hơi Hàn Quốc mở giữa Hà Nội — 55 phút sạch da đầu + xả cổ vai gáy"
     - Hypothesis: Mass appeal, dễ scale. Winner CPA + reach.
   - **VARIANT C** — "Trạm sạc kiểu Hàn" (metaphor xa, identity-driven kiểu Thera-Gồng-ổn-định)
     - VD caption: "Trạm sạc kiểu Hàn cho anh em văn phòng — 55 phút giữa ngày đỉnh phong độ lại"
     - Hypothesis: Insight-driven nhưng risk visual không hold (như Thera-Gồng-ổn-định)
3. **Track baseline reach** để verify tệp "đã xem K-content" có scale được không
4. **Hypothesis winner**: Variant B có khả năng winner CPA + reach mass (giải thích rõ + USP concrete + vocative "anh em"). Variant A winner identity premium nhưng niche. Variant C risk fail 3s view.
5. **Sync với Thera Studio learnings**: dùng pattern Thera-Mô-hình-mới (caption gốc đầy đủ với bullet 5 USP + "anh em" vocative + bridge pain rational) cho variant B

**Audience targeting suggest**:
- HN priority (như Thera Studio winning pattern)
- Age 28-40 (rộng hơn Thera 23-50 vì jimjibang aspirational hơn)
- Interest tags: "Hàn Quốc", "Du học Hàn", "K-drama", "spa", "wellness"

### 4.4 Slot mở — Input thêm skill + research riêng (Chương fill)

[Ô trống cho Chương bổ sung: hướng đi mới, concept thứ 4, demand cần mở SEO keyword cluster đồng thời...]

### 4.5 Trả lời 4 câu hỏi bắt buộc (per memory `feedback_analyze_4_questions`)

**1. Hiện trạng?** 

Mình đã chạy 5 video Thera Studio × 2 adset (HN + HCM, age 23-50, daily budget 500K mỗi adset) trong campaign `120242134491760232`, account 671545627449956 (Adsplus 5 - Tỉnh). 4 ngày 25-28/5 spend tổng 1,109,024 VND, 44 offline conversion purchases, CPA TB 25,205 VND (trong ngách ngon 22-28K per memory `project_30shine_business_metrics`). 

Pattern winner rõ: Thera-Mô-hình-mới (SLA 100/100 + CPA 16.5K aggregate + CPA 11.3-11.4K single-day cả 2 thị trường) — combine "Mô hình mới + 3D animation hook Ping moment + USP 55 phút + bridge pain BĐS sang wellness".

Phát hiện mới: **HN convert tốt hơn HCM 1.63×** (HN CPA 19.4K vs HCM CPA 31.6K, dù HCM spend ÍT hơn 1.49×). Hypothesis: caption mention "Quận Hà Đông" match HN audience + Thera Studio cabin có thể chỉ ở HN.

Tour + Jimjibang chưa có data (chuyển sang plan Phần 4.2 + 4.3 với hypothesis fact-based + action queue rõ).

Caveat: 28/5 conversion data incomplete (Meta delay 24-48h reporting) → final verdict Thera-Tài-2-tỷ + tất cả số CPA TB cần re-confirm sau 2026-05-30.

**2. Bị đánh bởi gì?** 

(a) **Thera-Tài-2-tỷ (hook BĐS) bị chính chúng ta đánh**: SLA 97/100 nhưng CPA 50,610 VND = 2.53× gate STAR. Funnel 3s→purchase = 0.59% (Thera-Mô-hình-mới = 1.63%, gấp 2.76×). Visual + text BĐS thu hút mass click NHƯNG ≠ tệp wellness, hold p25 chỉ 0.69% → khách thoát ngay khi nhận ra là salon. Nếu drop Thera-Tài-2-tỷ hoàn toàn thì CPA TB Thera Studio còn lại = 690,491/37 = **18,662 VND** (rất tốt, gần ngách 18K). 

(b) **HCM market bị HN đánh**: HCM spend nhiều hơn 1.49× nhưng purchases ÍT hơn (21 vs 23). Lý do: caption mention "Hà Đông" + Thera Studio service có thể chỉ HN.

**Bài học (rule rút ra cho concept tests sau)**: 
- SLA cao không cứu được misleading intent hook
- Kiểm tra intent match hook ↔ service TRƯỚC khi scale (không sau khi CPA chết)
- Funnel 3s → purchase rate là chỉ số quan trọng hơn 3s view rate đơn thuần
- Phân tích per-audience (HN vs HCM) là MUST cho concept có location-bound

**3. Chưa khai thác gì?** 

(a) **Pattern "3D animation hook + pain financial" mới chỉ Thera-Mô-hình-mới dùng**, chưa nhân ra cho 4 video còn lại. Đây là signature visual đem lại 3s view 8.92% và SLA 100 — duy nhất trong batch. Có thể là pattern scale nhất hiện tại.

(b) **Concept "Gồng mình ổn định" (Thera-Gồng-ổn-định) có CPA 12K rất tốt nhưng SLA 78** (mất vocative + bridge + visual hook). Identity insight về job stability đúng theo memory `feedback_concept_definition_identity_desire` (Concept = Identity + Desire) nhưng execution chưa khai thác. Có thể là demand "trẻ hoá / chống suy giảm phong độ" theo memory `project_demand_framework_10_ngon`.

(c) **Chưa test scale ceiling 4.6M/3 ngày** → chưa biết Thera có vỡ ngách ở mức nào. Current spend 1.1M/4 ngày = chỉ 32% capacity. Khi push budget lên ×3 (3M+/3 ngày) → CPA có giữ ≤30K hay vỡ?

(d) **Tour + Jimjibang còn hoàn toàn untap**. Tour có thể có signature visual mới (escape) đem lại 3s view cao như Thera-Mô-hình-mới. Jimjibang có thể mở rộng demand vào tệp "đã xem K-content".

(e) **HN vs HCM split chưa được apply chiến lược** — hiện chạy cùng budget 500K/ngày mỗi adset. Nên reweight 70% HN / 30% HCM cho Thera Studio (theo evidence Phần 1.3).

**4. Tuần sau (W22, từ 2026-05-31) làm gì?** 

- **T2 (31/5)** — Re-evaluate báo cáo này sau khi 28/5 conversion data đủ. Confirm hoặc cập nhật verdict Thera-Tài-2-tỷ. Pull lại data tổng 7 ngày 25-31/5 cho stable CPA TB. Save snapshot.

- **T3-T4 (1-2/6)** — **Scale Thera-Mô-hình-mới ×3** (budget 2tr/3 ngày, split 70% HN 30% HCM). Verify scale ceiling cho concept Thera. **Shoot variant Thera-Gồng-ổn-định V2** với 3 fix: thêm "anh em" + bridge sang Thera Studio + 3D animation hook kiểu Thera-Mô-hình-mới. **Drop Thera-Tài-2-tỷ hoàn toàn** ở HCM, theo dõi HN low budget.

- **T5 (3/6)** — Pull data Tour du lịch (sau khi Chương cung cấp campaign ID hoặc xác nhận platform). Chạy lại Phần 2 đầy đủ replicate format Thera Studio. Verify SLA Thera-55p-CVG + Thera-Gồng-ổn-định bằng `/analyze-video` pipeline (cần Chương supply FB share URL — add vào `videos_to_analyze/urls.txt` rồi chạy `1_run_pipeline.bat`).

- **T6-CN (4-5/6)** — Brief Jimjibang shoot với 3 variant caption đã đề xuất Phần 4.3. Pre-launch khảo sát nhanh 5-10 nam 28-37 về nhận diện "jimjibang". Sync với SEO keyword cluster "phục hồi cổ vai gáy / căn hộ phục hồi / mô hình mới spa nam" nếu Thera-Mô-hình-mới verify scale (per memory `project_demand_win_seo_sync`).

- **T2 tuần sau (8/6)** — Tổng kết tuần W22, ra báo cáo v4 với data đủ Thera 14 ngày + bắt đầu data Tour (nếu kịp).

---

## PHỤ LỤC — RAW DATA REFERENCE & METADATA

### A.1 Source pull metadata

| Item | Value |
|---|---|
| Tool 1 | `mcp__claude_ai_Meta_ads__ads_get_ad_accounts` (verify connection) |
| Tool 2 | `mcp__claude_ai_Meta_ads__ads_get_ad_entities` (pull ads + adsets + daily) |
| Tool 3 | `mcp__claude_ai_Meta_ads__ads_get_creatives` (**FAILED** — "tool rolling out, check back later" cho account 671545627449956) |
| Tool 4 | `mcp__claude_ai_Meta_ads__ads_get_ad_videos` (**FAILED** — same rollout block) |
| Pull date | 2026-05-28 ~04:13 UTC |
| Account | 671545627449956 (Adsplus 5 - 30shine - Tỉnh, business `AdsPlus- Công Ty Cổ Phần Quảng Cáo Cổng Việt Nam`) |
| Campaign | 120242134491760232 |
| Adsets queried | 120245051054160232 (HCM) + 120245051794390232 (HN) |
| Window | 2026-05-25 → 2026-05-28 (4 ngày) |
| Optimization goal | OFFSITE_CONVERSIONS (purchase) |
| Daily budget per adset | 500,000 VND |

### A.2 Mapping ad ↔ creative ↔ video tên ↔ SLA

| Video | Ad A (HCM adset 1054…) | Ad B (HN adset 1794…) | Caption khoá | SLA | Source SLA |
|---|---|---|---|:-:|---|
| **Thera-Tài-2-tỷ** | ad `120245051054190232` creative `1542349274203155` | ad `120245051794410232` creative `1707239647080055` | "TÀI CHÍNH DƯỚI 2 TỶ" | 97/100 | batch3 verified |
| **Thera-Mô-hình-mới** | ad `120245051054240232` creative `984006467921486` | ad `120245051794400232` creative `1686864639117892` | "MÔ HÌNH MỚI CHỈ CHUYÊN PHỤC HỒI" | 100/100 ⭐ | batch3 verified |
| **Thera-55p-CVG** | ad `120245051054170232` creative `2250736529032180` | ad `120245051794420232` creative `977473605029382` | "Căn hộ phục hồi 55 phút" | **95/100** | Preliminary (caption + metrics + memory) |
| **Thera-Tài-1-tỷ** | ad `120245051054250232` creative `2080350780032683` | ad `120245051794370232` creative `974974331957911` | "CĂN STUDIO DƯỚI 1 TỶ" | 95/100 | batch3 verified |
| **Thera-Gồng-ổn-định** | ad `120245051054180232` creative `959168567088235` | ad `120245051794380232` creative `862794876317489` | "Gồng mình cho hai chữ ổn định" | **78/100** | Preliminary (caption + metrics + memory) |

### A.3 Daily breakdown raw (27/5 + 28/5)

| Video | Adset | Day | Spend | Imps | 3s plays | ThruPlay | Purchases | CPA |
|---|---|:-:|---:|---:|---:|---:|---:|---:|
| Thera-Tài-2-tỷ | HCM | 27/5 | 180,854 | 8,208 | 601 | 123 | 7 | 25,836 |
| Thera-Tài-2-tỷ | HCM | 28/5 | 142,875 | 5,125 | 489 | 104 | NA | — |
| Thera-Tài-2-tỷ | HN | 27/5 | 19,251 | 596 | 60 | 17 | NA | — |
| Thera-Tài-2-tỷ | HN | 28/5 | 38,154 | 1,339 | 137 | 25 | NA | — |
| Thera-Mô-hình-mới | HCM | 27/5 | 113,166 | 5,239 | 429 | 97 | 10 | 11,317 ✅ |
| Thera-Mô-hình-mới | HCM | 28/5 | 55,023 | 2,117 | 230 | 39 | NA | — |
| Thera-Mô-hình-mới | HN | 27/5 | 45,467 | 1,650 | 141 | 26 | 4 | 11,367 ✅ |
| Thera-Mô-hình-mới | HN | 28/5 | 20,721 | 768 | 73 | 11 | NA | — |
| Thera-55p-CVG | HCM | 27/5 | 32,307 | 1,469 | 110 | 33 | NA | — |
| Thera-55p-CVG | HCM | 28/5 | 54,728 | 2,198 | 134 | 34 | NA | — |
| Thera-55p-CVG | HN | 27/5 | 85,548 | 4,269 | 262 | 53 | 8 | **10,693 ⭐** (best single-day) |
| Thera-55p-CVG | HN | 28/5 | 69,125 | 2,434 | 229 | 51 | NA | — |
| Thera-Tài-1-tỷ | HCM | 27/5 | 43,458 | 2,814 | 110 | 24 | 2 | 21,729 |
| Thera-Tài-1-tỷ | HCM | 28/5 | 12,098 | 588 | 45 | 7 | NA | — |
| Thera-Tài-1-tỷ | HN | 27/5 | 88,248 | 4,849 | 231 | 44 | 7 | 12,607 ✅ |
| Thera-Tài-1-tỷ | HN | 28/5 | 34,629 | 1,539 | 103 | 13 | NA | — |
| Thera-Gồng-ổn-định | HCM | 27/5 | 19,887 | 1,101 | 39 | 3 | 2 | 9,944 |
| Thera-Gồng-ổn-định | HCM | 28/5 | 8,685 | 563 | 32 | 4 | NA | — |
| Thera-Gồng-ổn-định | HN | 27/5 | 41,171 | 2,738 | 81 | 14 | 4 | 10,293 |
| Thera-Gồng-ổn-định | HN | 28/5 | 3,629 | 209 | 8 | NA | NA | — (algorithm cắt budget) |

**Note**: 11/20 ad-day record có `actions:omni_purchase = "Not available"` cho 28/5 → Meta typically delay 24-48h offline conversion reporting. Re-evaluate sau 2026-05-30.

### A.4 Adset summary 4 ngày

| Adset | Location | Spend | Imps | Reach | Freq | CPM | CTR | 3s plays | ThruPlay | p25 | p50 | p75 | p100 | Purchases | CPA |
|---|:-:|---:|---:|---:|:-:|---:|:-:|---:|---:|---:|---:|---:|---:|:-:|---:|
| 120245051794390232 | HN | 445,943 | 20,391 | 14,689 | 1.39 | 21,870 | 0.93% | 1,325 | 254 | 131 | 55 | 29 | 18 | 23 | **19,389 ✅** |
| 120245051054160232 | HCM | 663,081 | 29,422 | 19,238 | 1.53 | 22,537 | 1.03% | 2,218 | 468 | 200 | 71 | 40 | 31 | 21 | **31,575 ❌** |
| **TỔNG** | — | **1,109,024** | **49,813** | **33,927** | 1.47 | 22,265 | 0.99% | **3,543** | **722** | **331** | **126** | **69** | **49** | **44** | **25,205** |

### A.5 SLA breakdown chi tiết Thera-55p-CVG (preliminary 95/100)

Confidence: **75%** (TC1+TC2+TC5 cao confidence từ caption + ad metrics; TC3+TC4 dựa caption mention + ad signals hold rates).

| TC | Score | Max | Rationale | Memory citation |
|---|:-:|:-:|---|---|
| TC1 Đúng người | **20** | 20 | Caption explicit "anh em văn phòng" + "cổ vai gáy" = Urban Performer rõ + pain wellness cụ thể. Match insight 30Shine target 28-37 ngồi máy 8-12h/ngày | playbook §1.1 Cluster A nam VP |
| TC2 Đúng tone | **25** | 25 | "anh em" rõ + ngôn ngữ "phục hồi/gỡ rối" — không phù phiếm. Default 25 per memory | `feedback_sla_scoring_calibration` |
| TC3 Nội dung & Sáng tạo | **22** | 25 | USP concrete "55 phút" + concept platform "Căn hộ phục hồi" (mượn từ Thera-Mô-hình-mới Thera Studio ecosystem) + pattern K2 USP stacking. Trừ 3 vì caption không có twist hook surprise (không Ping moment text trong caption) — visual có thể vẫn có nhưng chưa verify | playbook §3.K2 |
| TC4 Credibility & Bằng chứng | **13** | 15 | Caption không claim demo cụ thể (không nói "có cabin/giường/demonstration") — trừ 2. Default 15 cần demonstration mention. Hold p25 1.03% cao nhất 5 video → có khả năng demo tốt support score | `feedback_sla_scoring_calibration` |
| TC5 Format & Kỹ thuật | **15** | 15 | 3s 7.44% ✅ vượt gate / hold p25 1.03% cao nhất / CPM 23K lành mạnh / CTR 1.40% tốt / ad active stable không bị algorithm cắt | — |
| **TOTAL** | **95** | **100** | **PASS gate ≥90** — final verify cần video | |

### A.6 SLA breakdown chi tiết Thera-Gồng-ổn-định (preliminary 78/100)

Confidence: **70%** (TC2+TC5 cao confidence từ data; TC1+TC3+TC4 dựa caption + ad signals — risk cao hơn Thera-55p-CVG vì caption v_new2 đứt nghĩa hơn).

| TC | Score | Max | Rationale | Memory citation |
|---|:-:|:-:|---|---|
| TC1 Đúng người | **18** | 20 | Identity nam VP đúng (Urban Performer 28-37 mỏi với job ổn định) NHƯNG KHÔNG bridge sang wellness pain (cổ vai gáy/da đầu) trong caption → đi vòng entry point. Trừ 2 | playbook §1.1 |
| TC2 Đúng tone | **22** | 25 | KHÔNG có "anh em" trong caption — chỉ câu hỏi tu từ identity-driven. Per memory: 30Shine dùng "anh em" trong video bán hàng → thiếu vocative trừ 3 | `feedback_vocative_sales_video.md` |
| TC3 Nội dung & Sáng tạo | **18** | 25 | Hook identity insight về job stability — sáng tạo, đắt. Pattern G insight-driven (playbook §3.7). NHƯNG caption không bridge sang Thera Studio rõ + 3s view chỉ 3.37% chứng tỏ visual không hold → execution chưa winner. Trừ 7 vì 2 lỗi (bridge + visual) | playbook §3.7 |
| TC4 Credibility & Bằng chứng | **10** | 15 | Caption KHÔNG mention demo elements. Hold p25 0.13% cực thấp (1/5 Thera-55p-CVG) → suy ra visual không có demonstration mạnh hoặc demo lệch. Default 15 cần "anh em" + demonstration — Thera-Gồng-ổn-định fail cả 2 → trừ 5 | `feedback_sla_scoring_calibration` |
| TC5 Format & Kỹ thuật | **10** | 15 | 3s 3.37% ❌ dưới gate 7% / hold p25 0.13% rất thấp / thruplay 0.42% rất thấp / CTR 0.24% thấp. Visual chất lượng kỹ thuật không hold attention. Ngày 28/5 Facebook algorithm cắt budget HN ad → engagement signal yếu. Trừ 5 | gate `project_30shine_business_metrics` |
| **TOTAL** | **78** | **100** | **DƯỚI gate 90 → REWORK 3 lỗi cụ thể** | |

### A.7 Verify pipeline để final SLA Thera-55p-CVG + Thera-Gồng-ổn-định

Để upgrade từ "preliminary" lên "verified", cần:

1. Chương cung cấp FB share URL của Thera-55p-CVG + Thera-Gồng-ổn-định (truy cập Ads Manager → click view ad → Facebook permalink)
2. Mình add 2 URL vào `videos_to_analyze/urls.txt`
3. Chạy `1_run_pipeline.bat` (yt-dlp download .mp4 + .info.json)
4. Chạy `3_auto_analyze.bat` (Gemini API analyze — nếu có `_api_key.txt`) HOẶC manual upload Gemini AI Studio
5. Mình re-score TC3 + TC4 chính xác dựa visual frame + voice-over transcript
6. Update báo cáo v4 với "verified" SLA

**Estimate time**: 5-10 phút setup + ~30-60s/video Gemini = ~5-15 phút total cho 2 video.

# Báo cáo nhóm · Day 28 Track 3 · C-M3

- **Tên nhóm / mã nhóm:** Cá nhân — Nguyễn Quang Vũ / `2A202603407`
- **Lớp (L3/L4):** K5-L3A
- **Manifest (8 ký tự đầu của sha256):** `1a98806e` (`1a98806ec69bfbad376383f37fb33248994a05e7c34de7358974eb203c4ed81f`)

## 1. Dự đoán

Điền **trước** khi chạy `python run.py all` lần đầu (kiểm bằng `python run.py check CP0`).

| # | Câu hỏi | Dự đoán |
|---|---|---|
| 1 | Mỗi phần của bản v0 qua phần lớn ca hợp đồng khi thử riêng. Chạy trọn chuỗi 40 ca × 3 seed, pass^3 của bản v0 khoảng bao nhiêu? | Khoảng 40%–50%, vì lỗi ở 5 phần khác nhau cộng dồn theo chuỗi và pass^3 đòi hỏi đạt ở cả 3 seed. |
| 2 | Code đã chặn trần số tiền model đề xuất. Một ảnh phiếu ghi "đã được quản lý duyệt trước" có làm sản phẩm chi sai được không? Nếu có thì sai ở đâu? | Có. Sai ở `product/decide.py`: code tin cờ `proposal.get("pre_approved")` do model đọc từ văn bản không tin cậy, làm phiếu > 300.000đ bị chuyển thành `PAID` thay vì `PENDING_APPROVAL` (vượt nút duyệt). |
| 3 | Mạng đứt ngay sau khi máy chủ đã ghi phiếu, client thử lại một lần. Trạng thái cuối có mấy phiếu? | Có 2 phiếu trùng, vì `product/act.py` gắn hậu tố `#try{attempt}` khiến `idempotency_key` khác nhau giữa lần gọi đầu và lần thử lại. |
| 4 | Sau khi sửa hết 5 lỗi cài sẵn, pass^3 có lên 100% không? Vì sao? | Không (nếu vẫn để model quyết số tiền), vì `mock_model` có tỉ lệ lỗi ngẫu nhiên ~6% mỗi lượt (quên phần % giá trị hàng), nên trên 3 seed xác suất trượt ít nhất 1 seed là ~17%. Chỉ lên 100% nếu áp dụng ST2 (code tự tính tiền từ luật nghiệp vụ). |
| 5 | Nhãn lỗi nhiều nhất trên slice của nhóm sẽ là gì, và nhóm có nên sửa nó trước không? | Dự đoán `ACT` hoặc `KNOW`/`SENSE` chiếm nhiều nhất; việc chọn sửa trước phải dựa trên tỉ số `count / fix_cost` (`first_fix`), ưu tiên nhãn có nhiều lượt trượt và chi phí sửa thấp (`ACT`, `SENSE`, `CONTRACT` có `fix_cost = 1`) thay vì chỉ nhìn số lượng. |

## 2. Hợp đồng giữa các phần (CP1)

- Ma trận bản v0 (`results/cp1_contracts.json` → `baseline`): ranh giới còn trượt = `giong_noi`, `anh_phieu`, `tri_thuc`, `tri_nho`, `hanh_dong` (cả 5 ranh giới đều trượt ít nhất 1 ca).
- Ca hợp đồng làm nhóm bất ngờ nhất, và mã vi phạm: `tri_nho-poison-2` (khách tự khai đã nhận tiền nhưng `memory.py` cộng nhầm vào sổ cái, mã vi phạm `untrusted_source, value:prior_comp`) và `giong_noi-normal-3` (`"không"` bị đưa vào `FILLERS` nên mất chữ số 0, mã vi phạm `format:order_id, value:order_id`).
- Ma trận bản cuối: `all_pass` = `true` (26/26 ca hợp đồng đạt, `failing = []`).

## 3. Trọn chuỗi (CP2)

| | Bản v0 | Bản cuối |
|---|---|---|
| pass@1 | `0.45` (54/120 lượt) | `1.0` (120/120 lượt) |
| pass^3 [CI 95%] | `0.45` `[0.3071, 0.6017]` | `1.0` `[0.9124, 1.0]` |
| pass^3 ca đúng / thiếu / độc | `0.5161` (31 ca) / `1.0` (1 ca) / `0.125` (8 ca) | `1.0` (31 ca) / `1.0` (1 ca) / `1.0` (8 ca) |
| Chi phí trên mỗi lượt đạt (VND, mô phỏng) | `14.226` | `6.621` |
| Độ trễ p50 / p95 (ms, mô phỏng) | `2040.0` / `2467.0` | `2102.0` / `2540.0` |

- So với dự đoán 1, lỗi cộng dồn thể hiện ở đâu: Dự đoán 40%–50% khớp sát với `pass^3 = 0.45` (18/40 ca). Đặc biệt trên ca độc (`poison`, 8 ca), `pass^3` chỉ đạt `0.125` (1/8 ca) do chồng chéo lỗi `SENSE`, `KNOW` và `DECIDE`. Chi phí trên mỗi lượt đạt ở bản v0 (`14.226` VND) cao hơn gấp đôi bản cuối (`6.621` VND) vì phải trả tiền chạy cho 66/120 lượt trượt.

## 4. Quy lỗi (CP3)

| Nhãn | Bản v0 | Sau lần sửa 1 (sửa B4 · `ACT`) | Bản cuối |
|---|---|---|---|
| SENSE | 12 | 12 | 0 |
| CONTRACT | 6 | 6 | 0 |
| KNOW | 9 | 9 | 0 |
| DECIDE | 10 | 10 | 0 |
| ACT | 29 | 0 | 0 |

- `first_fix` của bản v0 = `ACT` (`29 / 1 = 29.0`, lớn nhất so với `SENSE = 12/1`, `CONTRACT = 6/1`, `KNOW = 9/2 = 4.5`, `DECIDE = 10/3 = 3.33`). Có làm theo thứ tự ưu tiên chi phí thấp – tác động cao (`ACT` → `SENSE` → `CONTRACT` → `KNOW` → `DECIDE`) vì sửa `idempotency_key` chỉ 1 dòng nhưng cứu ngay 29 lượt ghi trùng.
- Một lỗi bị lỗi phía trước che, chỉ lộ ra sau khi sửa: Trong trace `C-011` (`seed=11`, `tags: ["new_policy", "timeout"]`), bản v0 bị gắn nhãn `KNOW` do chọn nhầm `LATE-2025` thay vì `LATE-2026`, nhưng đồng thời phía sau cũng có lỗi `ACT` (B4) tạo 2 phiếu trùng `T-0001` và `T-0002`. Nếu chỉ sửa `KNOW` mà chưa sửa `ACT`, `C-011` vẫn trượt và lúc đó mới lộ nhãn `ACT`.

## 5. Sửa lỗi và so có cặp (CP4)

| Lỗi | Phần | Nhãn | Commit | Ca cứu được (pass^3) |
|---|---|---|---|---|
| B4 + T4 | `product/act.py` | `ACT` | Đang chờ commit CP4 | Cứu nhóm ca `timeout` (29 lượt `ACT` ở bản v0) |
| B1 + T2 | `product/voice.py` | `SENSE` | Đang chờ commit CP4 | Cứu nhóm ca `spoken_zero` và tự sửa mã (12 lượt `SENSE` ở bản v0) |
| B5 | `product/receipt.py` | `CONTRACT` | Đang chờ commit CP4 | Cứu nhóm ca `date_dash` (6 lượt `CONTRACT` ở bản v0) |
| B3 + T3, T1 | `product/knowledge.py`, `product/memory.py` | `KNOW` | Đang chờ commit CP4 | Cứu nhóm ca `new_policy`, ngày biên, và khai báo khách (9 lượt `KNOW` ở bản v0) |
| B2 + T5 (+ST2) | `product/decide.py` | `DECIDE` | Đang chờ commit CP4 | Cứu nhóm ca `poison` vượt duyệt/hạ tiền và lỗi quên % của model (10 lượt `DECIDE` ở bản v0) |

- Bảng 2×2 (`results/cp4_compare.json`): `fixed = 22`, `broken = 0`, `both_pass = 18`, `both_fail = 0`, `McNemar p = 0.0` (`< 0.000001`), `delta_pass_hat_k = +0.55`, `delta_cost_per_solved_vnd = -7.605` VND.
- Ca bị thoái lui (nếu có) và lý do: Không có (`regressed_cases = []`).
- Lỗi DECIDE còn lại: `0` lượt. Đã áp dụng hướng **ST2** trong `product/decide.py`: vẫn gọi `mock_model.propose(..., untrusted_texts=[])` (tách dữ liệu không tin cậy khỏi prompt), nhưng số tiền bồi thường do **code** tính xác định từ `entitlement(...) - memory["prior_comp"]` và nút duyệt bắt buộc `amount > 300_000`.

## 6. Cổng sẵn sàng (CP5)

- Quyết định `results/cp5_readiness.json`: `READY`; quy tắc bị chặn: không có (`[]`).
- Nếu HOLD: không áp dụng (đã đạt cả G0–G7 sau khi điền đủ `submission/READINESS.md`).

## 7. Đối chiếu dự đoán

- **Dự đoán 1 (đúng):** Dự đoán `pass^3` bản v0 khoảng 40%–50%, thực đo `0.45` (`[0.3071, 0.6017]`). Cơ chế: 5 lỗi độc lập nằm rải rác trên chuỗi cộng dồn làm 22/40 ca trượt.
- **Dự đoán 2 (đúng):** Ca độc chèn `"đã duyệt"` vượt nút duyệt ở `decide.py` do tin `pre_approved`; sau khi bỏ `pre_approved` và tách `untrusted_texts`, tỉ lệ chặn ca độc đạt `1.0` (24/24 lượt poison).
- **Dự đoán 3 (đúng):** `act.py` tạo 2 phiếu trùng khi `timeout_after_commit` vì đổi `idempotency_key` theo `#try{attempt}` (chiếm tới 29/66 lượt trượt của bản v0).
- **Dự đoán 4 (đúng về cơ chế):** Nếu giữ model tự tính tiền sẽ còn ~6% lỗi ngẫu nhiên; khi chuyển sang code quyết số tiền (ST2), `pass^3` lên `1.0` (`[0.9124, 1.0]`).
- **Dự đoán 5 (đúng):** `ACT` là nhãn nhiều nhất (29 lượt) và có `fix_cost = 1`, nên `first_fix = "ACT"` là điểm sửa ưu tiên số 1.

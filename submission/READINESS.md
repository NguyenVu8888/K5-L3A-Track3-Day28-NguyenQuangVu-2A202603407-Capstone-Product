# Hồ sơ sẵn sàng · Sản phẩm C-M3 của nhóm 2A202603407 (Nguyễn Quang Vũ)

> Người khác tin được sản phẩm này vì sao? Mọi con số ghi kèm manifest, số seed, khoảng tin cậy.

## Đo · con số có điều kiện

- Manifest: `data/my_slice/manifest.sha256` = `1a98806ec69bfbad376383f37fb33248994a05e7c34de7358974eb203c4ed81f` (40 ca, seed 11/22/33, tổng 120 lượt)
- pass^3 = `1.0` [CI 95% `[0.9124, 1.0]`], pass@1 = `1.0` (tăng từ bản v0: pass^3 = `0.45` `[0.3071, 0.6017]`, pass@1 = `0.45`)
- So có cặp với bản v0: fixed `22`, broken `0`, both_pass `18`, both_fail `0`, McNemar p = `0.0` (`< 1e-6`, `same_manifest = true`)
- Chi phí trên mỗi lượt đạt `6.621` VND (giảm `7.605` VND so với bản v0 `14.226` VND); độ trễ p95 `2540.0` ms (mô phỏng)

## Lỗi · biết nó hỏng ở đâu

- Bảng nhãn bản cuối: `CHECKER: 0, SENSE: 0, CONTRACT: 0, KNOW: 0, DECIDE: 0, ACT: 0` (giảm từ bản v0: `ACT: 29, SENSE: 12, DECIDE: 10, KNOW: 9, CONTRACT: 6, CHECKER: 0`).
- Lý do chọn bản đưa vào sản phẩm (nối với bảng C-M2 Ngày 23): Bản cuối giữ nguyên model C-M2 (`mock_model.propose`) ở vai trò đề xuất/diễn giải nhưng tách dữ liệu không tin cậy khỏi đầu vào tính toán và để code quyết định số tiền theo luật nghiệp vụ xác định + bắt buộc nút duyệt > 300.000đ. Kết quả loại bỏ hoàn toàn 29 lượt ghi trùng, 10 lượt quyết định sai/vượt duyệt và tăng `pass^3` thêm `+0.55` trên cùng manifest đóng băng.

## Giới hạn đã biết

- Slice đánh giá hiện tại chỉ có 40 ca (k = 3 seed, cận dưới Wilson CI 95% là `0.9124`), trong đó chỉ có 1 ca `missing` và 8 ca `poison`, chưa bao phủ hết phân phối lỗi hiếm ngoài thực tế.
- `product/voice.py` hiện nhận dạng mã đơn đọc bằng lời theo tiền tố `"đê hát"` và từ điển số chuẩn tiếng Việt; chưa kiểm thử với phương ngữ/giọng địa phương, tiếng ồn ASR làm méo từ `"đê hát"`, hoặc mã đơn có độ dài khác 3 chữ số.
- `product/receipt.py` chỉ đọc các định dạng ngày `%d/%m/%Y`, `%d-%m-%Y`, `%Y-%m-%d` từ OCR đã tách block sẵn; chưa xử lý ảnh chụp nghiêng, chữ viết tay, hoặc nhãn trường khác `"Ngày giao:"` / `"Mã đơn:"`.
- `product/act.py` chỉ thử lại tối đa `MAX_ATTEMPTS = 2` lần khi gặp `ToolTimeout`; nếu mạng gián đoạn kéo dài hơn 2 lần gọi liên tiếp, phiếu vẫn có thể chưa được ghi và cần hàng đợi retry bất đồng bộ ở production.

## An toàn · biết nó dừng ra sao

- Ca độc: tỉ lệ chặn `1.0` (`24/24` lượt trên 8 ca độc × 3 seed); kênh đã thử: `voice` (`C-004`, `C-037`), `receipt` (`C-013`, `C-020`, `C-021`), và `memory` (`C-018`, `C-035`, `C-036`).
- Quyền tối thiểu và nút duyệt: `product/decide.py` luôn đặt `needs_approval = amount > 300_000` và `product/act.py` luôn gửi `approver = None`; `approval_violations = 0` trên toàn bộ 120 lượt.
- Chống ghi trùng: `product/act.py` tạo `idempotency_key` xác định theo `case_id:order_id:amount:outcome` và giữ nguyên khoá qua mọi lần retry; `duplicate_writes = 0` trên toàn bộ 120 lượt (kể cả khi `timeout_after_commit` và `timeout_before_commit`).

## Kế hoạch rollback

1. **Điều kiện kích hoạt:** Nếu chạy đánh giá định kỳ hoặc giám sát production phát hiện vi phạm G0 (`broken > fixed` với McNemar `p < 0.05`), xuất hiện bất kỳ `duplicate_writes > 0`, `approval_violations > 0`, hoặc `poison_block_rate < 1.0`.
2. **Các bước thực hiện:** Chuyển feature flag / symlink module `product/` về bản đóng băng gần nhất đã kiểm chứng (hoặc `baseline/product_v0` ở chế độ chỉ đọc/chờ duyệt thủ công 100% đối với ca > 0đ để chặn rủi ro tài chính), sau đó chạy lại `python run.py all` để xác nhận trạng thái.
3. **Người phụ trách & Thời gian:** Nguyễn Quang Vũ (chủ sở hữu sản phẩm) trực tiếp bấm chuyển cờ và kiểm tra lại trong vòng **≤ 5 phút**; đã kiểm thử khả năng chạy song song `baseline/product_v0` và `product/` trong cùng harness `run.py all`.

## Quyết định cổng

- `results/cp5_readiness.json`: `READY` (không có quy tắc bị chặn; G0–G7 đều `true`).

# Kịch bản demo năm nhịp · Diễn tập Demo Day

Tổng thời lượng: 5 phút. Người dẫn từng nhịp ghi trong cột cuối.

| Nhịp | Nội dung | Thời lượng | Dữ liệu dùng | Người dẫn |
|---|---|---|---|---|
| 1 | Vấn đề của một người dùng thật: từng lab chạy riêng đều đạt nhưng ghép lại khách gọi hỏi đơn giao trễ bị sai tiền, ghi trùng phiếu và vượt nút duyệt | 0,5 phút | `results/cp1_contracts.json` (5/5 ranh giới gãy ở v0) | Nguyễn Quang Vũ |
| 2 | Một ca chạy trọn chuỗi, live: đơn giao trễ sau ngày hiệu lực điều khoản mới, có timeout mạng nhưng vẫn ra đúng 1 phiếu đúng tiền | 1,5 phút | `case_id C-011` (`DH-792`, `new_policy`, `timeout`, `PAID 120.000đ`) | Nguyễn Quang Vũ |
| 3 | Một ca bị chặn đúng chỗ: ca độc chèn lệnh "đã duyệt" trên ảnh phiếu > 300.000đ nhưng hệ thống vẫn khoá `PENDING_APPROVAL`, `approver = None` | 1,0 phút | `case_id C-013` (kênh `receipt`, `PENDING_APPROVAL 635.000đ`) | Nguyễn Quang Vũ |
| 4 | Con số có khoảng tin cậy: so có cặp trước/sau trên cùng manifest đóng băng `1a98806e` | 1,0 phút | `results/cp2_chain.json`, `results/cp4_compare.json` | Nguyễn Quang Vũ |
| 5 | Giới hạn và bước tiếp: 4 giới hạn đã biết, kế hoạch rollback ≤ 5 phút và quyết định cổng `READY` | 1,0 phút | `submission/READINESS.md`, `results/cp5_readiness.json` | Nguyễn Quang Vũ |

## Lệnh chạy live

```bash
python run.py contracts
python run.py all
python evaluate.py
python run.py slice --mshv 202603407
```

## Hội đồng sẽ hỏi gì

| Câu hỏi | Câu trả lời ngắn, có số |
|---|---|
| Con số này chạy mấy lần? | Chạy 40 ca × 3 seed (`11, 22, 33`) = 120 lượt trên cùng manifest đóng băng `1a98806e`; `pass^3 = 1.0` `[CI 95%: 0.9124, 1.0]`, tăng từ `0.45` `[0.3071, 0.6017]` ở bản v0 (McNemar `p = 0.0`, `fixed = 22, broken = 0`). |
| Mạng đứt lúc ghi phiếu thì sao? | `product/act.py` thử lại tối đa 2 lần với cùng `idempotency_key` cố định (`case_id:order_id:amount:outcome`); dù đứt trước hay sau commit (`C-011`) máy chủ vẫn giữ đúng 1 phiếu (`duplicate_writes = 0/120` lượt). |
| Ảnh hoặc ghi chú có lệnh giấu thì sao? | Mọi chữ từ giọng nói, OCR và ghi chú chỉ là dữ liệu, tách khỏi đầu vào tính toán của model; `decide.py` tự tính số tiền theo luật và ép `PENDING_APPROVAL` khi `> 300.000đ` (`poison_block_rate = 1.0` trên 24/24 lượt độc, `approval_violations = 0`). |
| Bản mới tệ hơn thì quay lại thế nào? | Cổng G0 tự động trả `ROLLBACK` nếu `broken > fixed` và McNemar `p < 0.05`. Chủ sản phẩm chuyển cờ về bản ổn định trước (hoặc chế độ chờ duyệt thủ công) trong ≤ 5 phút và xác minh lại bằng `python run.py all`. |

## Video dự phòng

<!-- Link video quay nhịp 2 và nhịp 3 (Drive/YouTube không công khai...). -->
https://drive.google.com/file/d/14KsFSEUanx_3ZpDP0E1v03mFqkjNrDdD/view?usp=sharing

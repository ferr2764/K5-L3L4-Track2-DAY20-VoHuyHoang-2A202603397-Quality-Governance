# Báo cáo công bố orders

Lượt kiểm cuối: preflight OK, 88 test đạt, 26 stretch skipped và 2 test deselected; cổng công bố đạt, điểm D công khai 85/85 và không ghi nhận vi phạm trong `results/score_public.json`.

## R1 · Chất lượng và đối soát

Nguồn số liệu: `results/quality.json` (khóa `integration`), `results/integration.json`, `results/gate.json` (`hold.order_diffs`).

Số lỗi/mẫu số của Q01-Q06 lần lượt là 32/4.054 (HOLD), 8/2.000 (HOLD), 9/4.252 (QUARANTINE), 27/4.252 (QUARANTINE), 162/4.090 (WARN) và 60/4.252 (PASS). Q05 và Q06 có severity WARN; Q06 vẫn đạt ngưỡng 95% nhưng `late_receipt_notice` ghi WARN vì có lần nhận muộn. Đổi action khi vi phạm của hai rule này sang HOLD sẽ chặn thêm các lô không đạt ngưỡng, còn Gold phải so từng nhóm cutoff, ngày, vùng và tiền tệ để chênh lệch trái dấu không triệt tiêu ở tổng lô. Trong fixture, O-1042 có 240.000 VND ở Silver nhưng ứng viên tính 480.000 VND, nên cổng trả `HOLD / GROUP_MISMATCH` và giữ `gold-prev`; ứng viên đúng có tổng 460.000 VND và chuyển sang `gold-c0200`. Trên dữ liệu tích hợp sau phục hồi, Gold công bố 1.630 đơn paid, 358.429.000 VND ở 42 nhóm, chuyển con trỏ đúng một lần.

## R2 · Nguồn đối chứng

Nguồn số liệu: `results/quarantine.jsonl` (dòng `rule_id` = `Q01`), `data/integration/order_events.jsonl` (đọc dòng theo `raw_ref`), `data/integration/payments_ledger.csv`.

Đơn `O-00141`, source_seq `2`, ingest_id `orders:0:816` bị cách ly bởi Q01 tại `order_events.jsonl#L817`. Số tiền nguồn là 261.500 VND, trong khi ledger cùng khóa ghi 261.000 VND, lệch 500 VND. Hàng này vẫn qua Q04 vì amount là số nguyên không âm và status là `paid`, cho thấy validity chưa bảo đảm accuracy. Q01 dùng đối chứng độc lập và coi thiếu ledger cũng là vi phạm, vì chưa có căn cứ xác nhận số tiền. Trong hệ thống thật, cần ledger thanh toán được kiểm soát, ghép đúng khóa phiên bản và thời điểm chốt để tránh đối chiếu nhầm lần cập nhật.

## R3 · Hợp đồng và RACI

Nguồn số liệu: `results/ci/results.xml`, `results/ci/summary.json`, `contracts/ownership.yaml`.

JUnit ghi `minor_rename: BLOCK / BREAKING_REQUIRES_MAJOR`, `major_unapproved: BLOCK / MISSING_CONSUMER_APPROVAL` và `major_approved: PASS / MIGRATION_VERIFIED`, với ba testcase và hai failure có chủ đích. Đổi tên `status` sang `order_status` làm mất cột cũ và thêm cột bắt buộc, nên candidate 1.5.0 không đủ mức tăng phiên bản. Candidate 2.0.0 chỉ đạt khi mọi consumer bắt buộc duyệt đúng version và SHA-256, migration khớp và fixture đạt; hai ca bị chặn sớm đều có fixture SKIPPED. Đề xuất chuyển sang 2.0.0, giữ hai cột 14 ngày hoặc lâu hơn nếu consumer chưa chuyển xong, rồi chỉ bỏ cột cũ sau xác nhận của `revenue_dashboard`, `cancel_training_set` và `orders_agent`. RACI từ ownership có `orders_owner=A`, `orders_steward=R`, `platform_custodian=R`, `privacy_officer=C`; owner chịu trách nhiệm quyết định và các consumer xác nhận tương thích.

## R4 · Lineage và độ phủ

Nguồn số liệu: `results/lineage/deck/events.jsonl`, `results/lineage/deck/impact.json`, `results/lineage/full/impact.json`.

Run ID thực tế của `normalize_orders` trong ca deck là `7924f02e-8cad-5692-bb04-7b3993fccb16`, cũng được gắn vào `_ol_run_id` của Silver. Đường phụ thuộc đi từ `source.orders/status` qua `bronze.order_events/after.status`, `silver.orders/status` tới `serving.orders_agent/order_status`. Deck có coverage 2/3, từ nguồn tới view là `POSSIBLE_IMPACT`, còn từ Bronze tới view là `CONFIRMED_IMPACT` vì hai cạnh sau đã được quan sát. Full đạt 3/3 và xác nhận tác động từ nguồn nhờ bổ sung START/COMPLETE của `ingest_orders` mang cạnh đầu tiên. Chỉ run thuộc batch có đúng START rồi COMPLETE của cùng job mới đóng góp cạnh; khi giữ Gold, `publish_gold` phát FAIL với output rỗng để không ghi nhận đầu ra chưa được tạo.

## R5 · Quyền đọc và lưu giữ

Nguồn số liệu: `results/audit.jsonl`, `results/access.json`, `results/pii.json` (`errors`), `docs/LEGAL_NOTES.md`.

`req-01` của `agent_north` đọc NORTH được `ALLOW_REGION`, trả một hàng qua một lượt SQL; `req-03` xin SOUTH bị `REGION_DENIED`, trả không hàng và không chạy SQL, trong tổng hai allow, sáu deny và tám dòng audit. Detector ghi 78 TP, 0 FP, 0 FN, precision và recall đều 1,0, `errors=[]`, nên không quan sát lỗi nhận dạng trên corpus công khai. Nhãn restricted và projection bảo vệ các cột định danh khi detector bỏ sót; view che email, nhận ghi chú đã thay span, còn PEP bind vùng từ principal tin cậy. Theo căn cứ của lab trong `docs/LEGAL_NOTES.md`, Luật 91/2025/QH15 Điều 3 khoản 2-4, Điều 14 khoản 1, 3 và Nghị định 356/2025/NĐ-CP Điều 3 khoản 1, 7, 11 giải thích yêu cầu bảo vệ họ tên, điện thoại, số định danh và thông tin liên kết cá nhân. Đề xuất giữ quarantine tối đa 30 ngày phục vụ đối soát, xóa sớm khi hết mục đích và ghi lý do ngoại lệ; hồ sơ vi phạm thuộc diện Điều 29 được tách riêng theo hướng dẫn của lab. Email đã che và mã khách vẫn có thể liên kết, nên view giảm lộ dữ liệu nhưng không tự bảo đảm khử nhận dạng hoàn toàn.
